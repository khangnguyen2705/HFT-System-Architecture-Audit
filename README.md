<div align="center">

# ⚡ HFT System Architecture — Week 8 Audit

### A Jane Street-grade systematic equities trading architecture
### Tick → Signal → Risk → Execute → Venue, in ~12 µs

<br/>

[![Status](https://img.shields.io/badge/status-submission--ready-brightgreen?style=flat-square)](#)
[![Version](https://img.shields.io/badge/version-v2-blue?style=flat-square)](#-v2-changelog)
[![Asset Class](https://img.shields.io/badge/asset%20class-US%20Equities%20(NMS)-orange?style=flat-square)](#)
[![Latency](https://img.shields.io/badge/tick→trade-12%20µs%20median-yellow?style=flat-square)](#-latency-budget)
[![Regulation](https://img.shields.io/badge/risk-15c3--5%20compliant-red?style=flat-square)](#-risk-engine)
[![Lens](https://img.shields.io/badge/role%20lens-Jane%20Street%20Senior%20Quant-9c27b0?style=flat-square)](#)

<br/>

**[📐 Diagram](architecture_diagram.svg)** ·
**[📜 Write-up](writeup.md)** ·
**[💥 Failure Modes](failure_modes.md)** ·
**[⏱ Latency Budget](latency_budget.csv)** ·
**[🎓 Beginner's Guide](BEGINNER_GUIDE.md)** ·
**[🧪 Self-Test Quiz](QUIZ.md)**

---

<sub>**Khang** · Week 8 — *The Engine, Project 2 Review* · System Audit Deliverable · 2026-05-18</sub>

</div>

<br/>

> *"If you can't replay it, you can't trade it."*

This repository is the **technical architecture submission** for a colocated US-equities microstructure trading system. It is written from the perspective of a senior quant at Jane Street, and structured to survive a top-tier HFT system-design panel. The system spans five hot-path stages — **Data Feed → Signal Engine → Risk Engine → Execution Engine → Brokerage API** — with sub-µs latency annotations, fail-closed risk semantics, and a deterministic replay plane that gates every deploy.

<br/>

---

## 📑 Table of Contents

- [🎯 At a Glance](#-at-a-glance)
- [🖼 Architecture](#-architecture)
- [🚀 Three Pillars](#-three-pillars)
- [⏱ Latency Budget](#-latency-budget)
- [🛡 Risk Engine](#-risk-engine)
- [💥 Failure Modes](#-failure-modes)
- [📂 Repository Structure](#-repository-structure)
- [🔧 Tech Stack](#-tech-stack)
- [📈 Roadmap](#-roadmap)
- [🎓 New to HFT?](#-new-to-hft)
- [📜 v2 Changelog](#-v2-changelog)
- [📋 How to Submit / Review](#-how-to-submit--review)
- [🙏 Acknowledgements](#-acknowledgements)

<br/>

---

## 🎯 At a Glance

<table>
<tr>
<td width="50%" valign="top">

### What this is
A **system-design artifact** — diagrams, latency budgets, failure-mode tables, and a defended write-up — for a US-equities trading platform that operates at the microstructure frequency (µs–ms regime). No production code; this is the *blueprint* an interviewer or risk committee would see before any code is written.

### What "v2" means
v1 is the textbook five-box pipeline. **v2** adds three Jane Street-grade upgrades that take it from "student-grade" to "deployable at real capital":

</td>
<td width="50%" valign="top">

### Headline numbers
| Metric | Value |
|---|---|
| Tick → order-out (median) | **~12 µs** |
| Tick → order-out (p99) | **~28 µs** |
| Hot path language | C++20 |
| Risk timeout | 100 µs hard cap |
| Risk semantics | **fail-CLOSED** |
| Position reconciliation | **3 independent eyes** |
| Deploy gate | **Parity-CI replay diff** |
| Regulatory compliance | SEC Rule 15c3-5 (pre-trade, inline) |

</td>
</tr>
</table>

<br/>

---

## 🖼 Architecture

The canonical artifact is **[`architecture_diagram.svg`](architecture_diagram.svg)** — open in any browser.

```
                  CONTROL PLANE (Ops UI · Config · 🛑 Kill-Switch)
                                        │
                                        ▼
   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
   │  DATA   │───▶│ SIGNAL  │───▶│  RISK   │───▶│  EXEC   │───▶│  VENUE  │
   │  FEED   │    │ ENGINE  │    │ ENGINE  │    │ ENGINE  │    │   API   │
   └────┬────┘    └────┬────┘    └────┬────┘    └────┬────┘    └────┬────┘
        │ ~1µs         │ ~1µs         │ ~1µs         │ <1µs         │
        ▼              ▼              ▼              ▼              ▼
   ════════════════════════════════════════════════════════════════════════
       JOURNAL (Aeron)  ·  PTP/GPS Clock  ·  Prometheus/ClickHouse
   ════════════════════════════════════════════════════════════════════════
                                        │
                                        ▼
       ♻ REPLAY · PARITY CI · SHADOW-TRADE · RESEARCH↔PROD BRIDGE
            (gates every deploy; backtest IS replay)
```

Full diagram with sub-components, failure modes, latency labels, and the v2 upgrades is in the SVG and the [Mermaid source](architecture_diagram.md).

<br/>

---

## 🚀 Three Pillars

The v2 system is built on three principles. Each maps to one of the three Jane Street upgrades.

<table>
<tr>
<th width="33%">① Deterministic Replay</th>
<th width="33%">② Portfolio Factor-Risk</th>
<th width="33%">③ Adversarial Defense</th>
</tr>
<tr>
<td valign="top">

**Problem.** Every catastrophic HFT incident (Knight 2012, KCG 2013, the Flash Crash) is a parity failure — production diverged from intent and nobody could replay it.

**Solution.** A journal-driven replay harness that re-runs the hot-path binary bit-exactly. A Parity CI gate that diffs the order stream against a golden run on every PR. A shadow-trade binary that consumes live feed in parallel.

**Cost.** 0 µs hot path.
**Buys.** The right to deploy.

</td>
<td valign="top">

**Problem.** Scalar limits (15c3-5) say "is this *order* legal?" They do not say "is this order *wise* given my portfolio?" Correlated bets look fine until they unwind together (Aug 2024, Mar 2020, Aug 2007).

**Solution.** Inline **Factor VaR** (20×20 EWMA covariance), a **Stress Overlay** of canonical scenarios, and **liquidity-adjusted sizing** that scales limits to ADV × depth.

**Cost.** +2.5 µs inline.
**Buys.** Portfolio-aware veto.

</td>
<td valign="top">

**Problem.** Market-making strategies don't die from bad spread; they die from **adverse selection** — an informed counterparty hits your quote, the stock prints against you, you lose for a year.

**Solution.** A **Toxicity Sidecar** (VPIN + Hawkes burst + OFI-decay) on an isolated core writes 1 byte of regime to shm. The SOR reads it and routes defensively (IEX D-Limit, widened spread).

**Cost.** +0.2 µs hot path.
**Buys.** Edge that scales.

</td>
</tr>
</table>

> **Upgrade ① is the foundation.** You cannot safely deploy ② or ③ to a system you cannot bit-exactly replay.

<br/>

---

## ⏱ Latency Budget

Software-path, tick-in → order-out. Full table in [`latency_budget.csv`](latency_budget.csv).

| Stage | v1 median | **v2 median** | v2 p99 | Notes |
|---|---:|---:|---:|---|
| 📡 Data Feed (fiber → NIC → book) | 2.6 µs | **2.6 µs** | 7.0 µs | unchanged |
| 🧠 Signal Engine (features → alpha → combiner) | 4.0 µs | **4.0 µs** | 11 µs | toxicity sidecar runs off-core |
| 🛡 Risk Engine (pre-trade + factor + stress + liq) | 1.0 µs | **3.5 µs** | 9 µs | **+2.5 µs from v2 ②** |
| ⚡ Execution (sched + SOR + encode + NIC TX) | 2.9 µs | **3.1 µs** | 8 µs | +0.2 µs from v2 ③ |
| 🏦 Venue match *(external)* | 50–200 µs | 50–200 µs | 1 ms+ | out of our control |
| **TOTAL (ours, wire-to-wire)** | **~9 µs** | **~12 µs** | **~28 µs** | +3 µs buys portfolio risk + adversarial defense |
| 🟢 FPGA alt path | 1.5 µs | 1.5 µs | 3 µs | top-of-book maker only |

**Off-hot-path components:**

| Component | Cadence | Why it's off-path |
|---|---|---|
| Toxicity Sidecar (v2 ③) | per tick | runs on isolated core; hot path reads 1 byte from shm |
| Replay Harness (v2 ①) | offline / per PR | reads from journal; never blocks live |
| Shadow-Trade (v2 ①) | parallel-live | separate process group from prod |
| Parity CI Gate (v2 ①) | every PR | replays 5 days; minutes to hours |

<br/>

---

## 🛡 Risk Engine

The risk engine is **inline** in the order path, with a **100 µs hard timeout** and **fail-CLOSED** semantics. If it does not respond in budget, the execution gateway rejects every new order by default.

| Layer | Purpose | Mandate |
|---|---|---|
| **Pre-Trade (15c3-5)** | Fat-finger, max notional, max position, restricted/locate, self-trade prevention | 🟥 SEC-mandated, inline, no exceptions |
| **Factor VaR** *(v2 ②)* | Marginal `ΔVaR` per order against a 20×20 EWMA factor covariance | 🟪 New in v2 |
| **Stress Overlay** *(v2 ②)* | Per-symbol worst-case PnL under canonical scenarios (2008·2010·2020·2024) | 🟪 New in v2 |
| **Liquidity-Adj Sizing** *(v2 ②)* | Limit scaled by ADV × quoted depth; unwindable in N min @ Y% POV | 🟪 New in v2 |
| **In-Flight Limits** | Gross/net exposure, intraday drawdown, message-rate throttle, order-to-trade ratio | 🟧 Continuous |

**Three Independent Eyes on Positions** (firm-survival principle):
1. 🟢 Internal book (from own acks)
2. 🟢 Drop-copy feed (independent TCP session from exchange)
3. 🟢 DTCC clearing report (T+1)

Any disagreement → **halt symbol, manual reconcile.** Never auto-correct.

<br/>

---

## 💥 Failure Modes

Full FMEA in [`failure_modes.md`](failure_modes.md) — 9 sections, every component covered. Highlights:

| Failure | Detection | Recovery |
|---|---|---|
| Lost order ack ("did it fill?") | per-`cl_ord_id` timer | Mark **AMBIGUOUS** — never resend. Query via FIX, reconcile vs drop-copy |
| Risk engine unresponsive | inline 100 µs timeout | **Fail CLOSED** — gateway rejects all new orders |
| Clock drift > 1 µs | PTP offset alarm | Disable all microstructure strategies (signals are undefined without trusted time) |
| Toxicity sidecar dead *(v2 ③)* | regime byte stale > 50 ms | **Assume "toxic"** (fail-safe, not fail-clean) |
| Stale covariance > 24h *(v2 ②)* | boot-time hash + age check | **Refuse to start** — no silent fallback to scalar limits |
| Parity CI divergence *(v2 ①)* | byte-diff on order stream | **Build red** — auto-bisect, deploy blocked |
| Kill-switch tripped | HW button + UDP multicast | All gateways drop to flat-only within 1 RTT |

<br/>

---

## 📂 Repository Structure

```
Khang EWY_Week 8/
│
├── 📐 architecture_diagram.svg       ← Canonical pre-rendered v2 diagram (43 KB)
├── 📝 architecture_diagram.md        ← Mermaid source + ASCII fallback + latency table
├── 📊 latency_budget.csv             ← Hop-by-hop median / p99 / p999, v1+v2 tagged
├── 💥 failure_modes.md               ← Full FMEA across 9 sections
├── 📜 writeup.md                     ← Interview-grade design defense (~3 pages)
├── 🎓 BEGINNER_GUIDE.md              ← Plain-English explainer for newcomers
├── 🧪 QUIZ.md                        ← 50-question self-test with answer key
└── 📖 README.md                      ← This file
```

| File | Read time | When to open |
|---|---|---|
| `README.md` | 5 min | First — orients everything |
| `architecture_diagram.svg` | 3 min | The picture — every diagram interview starts here |
| `BEGINNER_GUIDE.md` | 25 min | If "VPIN" or "drop-copy" are new words |
| `writeup.md` | 15 min | The interview-grade defense |
| `failure_modes.md` | 10 min | The FMEA — most interviewers grill on this |
| `latency_budget.csv` | 2 min | The numbers, hop by hop |
| `architecture_diagram.md` | 5 min | Mermaid source if you want to copy the diagram elsewhere |
| `QUIZ.md` | 30 min | After you've read the rest — 50 questions, 4 difficulty tiers, full answer key |

<br/>

---

## 🔧 Tech Stack

### Hot-path infrastructure

| Layer | Technology | Why |
|---|---|---|
| 🌐 Network | **Solarflare X2 NIC** + **OpenOnload** kernel bypass | sub-µs RX/TX, HW timestamps at wire |
| 🕐 Time | **PTP / IEEE-1588** + GPS-disciplined oscillator | µs-accurate, source-of-truth time |
| 💾 Journal | **Aeron** or **Chronicle Queue** single-writer | sub-µs append, bit-exact replay |
| 🧠 Hot-path lang | **C++20** on isolated cores (`isolcpus`, `nohz_full`, pinned IRQs) | predictable codegen, no GC, ecosystem fit |
| 📡 Exchange protocols | **OUCH 4.2** (NASDAQ), **BOE** (CBOE), **FIX 4.4** (fallback) | binary > FIX on µs-sensitive paths |
| 🎯 SIMD | **AVX-512** for feature computation | OFI/QI/VPIN at SIMD throughput |

### Warm path & ops

| Layer | Technology | Why |
|---|---|---|
| 📊 Metrics | **Prometheus** + **ClickHouse** | per-hop p50/p99/p999 histograms |
| 🚨 Alerting | **PagerDuty** + trader chat hooks | ops escalation |
| ⚙️ Config | **etcd** or **ZooKeeper** with signed audit log | controlled, reversible param changes |
| 🧪 CI | Parity replay harness (custom) | every PR gated by 5-day replay diff |
| 🐳 Models | Hash-pinned artifacts; researcher↔prod bridge | research ≡ replay ≡ prod, by construction |

### Regulatory

- **SEC Rule 15c3-5** — pre-trade risk controls (inline, mandatory)
- **Reg NMS** — venue routing rules
- **LULD** — limit-up / limit-down circuit breakers honored by the kill-switch

<br/>

---

## 📈 Roadmap

```mermaid
gantt
    title HFT Platform Evolution
    dateFormat  YYYY-MM
    section v1 (Foundation)
    Five-box pipeline + journal + FMEA  :done, v1, 2026-04, 2026-05
    section v2 (Current)
    Replay / Parity CI / Shadow plane   :done, v2a, 2026-05, 2026-05
    Factor VaR + Stress + Liq           :done, v2b, 2026-05, 2026-05
    Toxicity Sidecar                    :done, v2c, 2026-05, 2026-05
    section v3 (Proposed)
    Chaos drills weekly                 :v3a, 2026-06, 2026-07
    Online regime detection             :v3b, 2026-06, 2026-08
    Cross-asset risk attribution        :v3c, 2026-07, 2026-09
    Adversarial drill (RL-tuned)        :v3d, 2026-08, 2026-10
```

**v3 candidates** (post-submission):
- ⏳ **Chaos drills** — weekly scheduled kill of a primary FIX session in test; verify cancel-on-disconnect + secondary takes over within SLA
- ⏳ **Drop-copy-only reconstruction** — rebuild the firm position book from drop-copy alone, daily, as an independent audit
- ⏳ **Online regime detection** — change-point detection on EWMA covariance; auto-tighten ΔVaR threshold during correlation spikes
- ⏳ **Cross-asset risk attribution** — surface hidden Treasury beta in the equity book, hidden SPX beta in the FX book
- ⏳ **Adversarial drill** — synthetic informed-trader simulator; RL-tuned toxicity thresholds, parity-gated promotion

<br/>

---

## 🎓 New to HFT?

If terms like *VPIN*, *drop-copy*, *kernel bypass*, *ITCH*, *order-flow imbalance*, or *15c3-5* are new, start here:

👉 **[BEGINNER_GUIDE.md](BEGINNER_GUIDE.md)** — A plain-English, no-prerequisites tour of the entire system. Built for university freshmen and curious newcomers. ~20 min read.

The guide walks you through every box in the diagram using analogies (a stock exchange as a giant queue, kernel bypass as a "VIP express lane," the kill-switch as the big red button), explains *why* each design choice exists, and ends with a glossary you can take into any HFT interview.

<br/>

---

## 📜 v2 Changelog

<details>
<summary><strong>Click to expand the full v1 → v2 diff</strong></summary>

### Diagram
- **Added** Toxicity Sidecar component (under Signal Engine)
- **Added** Factor VaR / Stress Overlay / Liquidity-Adj Sizing sub-boxes inside Risk Engine
- **Added** Replay / Parity / Shadow swim-lane at the bottom (4 components)
- **Added** Toxicity-Aware SOR + Counterfactual Logger in Execution
- **Added** purple v2-flow arrows; yellow "v2" badges on every new component
- **Updated** latency footer to show v1 vs v2 side-by-side

### Latency CSV
- Rows tagged with version (`v1` / `v2-①` / `v2-②` / `v2-③` / `external`)
- **Added** rows for Factor VaR (1.2 µs), Stress (0.5 µs), Liquidity-Adj (0.3 µs)
- **Added** rows for Toxicity-Aware SOR (0.8 µs), Counterfactual Logger (off-path)
- **Added** rows for Toxicity Sidecar (5 µs sidecar), Replay/Parity/Shadow/Bridge (0 µs hot-path)
- **Added** `SUM_v2` row: **12 µs median / 28 µs p99**

### Failure modes
- **Added** §7 Toxicity Sidecar (7 modes; fail-safe = assume toxic)
- **Added** §8 Factor Risk subsystem (4 modes; stale covariance refuse-to-start)
- **Added** §9 Replay plane (7 modes; parity-CI bypass discipline)
- Risk Engine §3 gained v2 ② inline additions

### Writeup
- **§2** latency table redone v1-vs-v2 side-by-side
- **§6** new: full end-to-end defense of all three upgrades
- **§7** rescoped to post-v2 (week 10+ roadmap)

### README
- Reformatted to GitHub-professional standard (this file)
- Added badges, TOC, hero, file tree, tech stack, roadmap, beginner pointer
- Added v2 changelog (this section)

</details>

<br/>

---

## 📋 How to Submit / Review

### For the grader

The LMS gives you a textarea **and** an attachment field. Recommended:

1. **📎 Attach** `architecture_diagram.svg` — the canonical deliverable
2. **📝 Paste** into textarea, in this order:
   - The ASCII diagram (renders in any plain-text box)
   - The latency table from §3 of `architecture_diagram.md`
   - The "v2 upgrade defense" section (§6 of `writeup.md`)
3. **📎 Also attach** `writeup.md`, `failure_modes.md`, `latency_budget.csv` if multiple files allowed

If only **one paste block** is allowed, paste `writeup.md` in full — it stands alone.
If only **one file** can be attached, attach `architecture_diagram.svg`.

### For the reviewer (interviewer / risk panel)

| Question they'll ask | File to open |
|---|---|
| *"Show me the architecture."* | `architecture_diagram.svg` |
| *"Where does the latency budget go?"* | §3 of `architecture_diagram.md` + `latency_budget.csv` |
| *"What happens when X dies?"* | `failure_modes.md` |
| *"Why these design tradeoffs?"* | §5 + §6 of `writeup.md` |
| *"Walk me through v2's upgrades."* | §6 of `writeup.md` |
| *"How do you keep research and prod in sync?"* | "Research ↔ Prod Bridge" in `architecture_diagram.svg` + §6 ① of `writeup.md` |

<br/>

---

## 🙏 Acknowledgements

This submission stands on the shoulders of public writing and talks from practitioners at:

- **Jane Street Capital** — for the systematic-trading playbook (replay determinism, single-writer journals, three-eyes reconciliation)
- **Citadel Securities** & **Hudson River Trading** — for the public discourse on factor-risk and microstructure alpha
- **IEX** — for D-Limit / discretionary-peg semantics and the case for venue-level adversarial defense
- **CME / NASDAQ / NYSE** — for ITCH / OUCH / Pillar / PITCH protocol specifications
- **The Aeron and Chronicle Queue communities** — for the single-writer journal design pattern
- **SEC** — for Rule 15c3-5, which made the inline pre-trade risk pattern mandatory and saved at least one Knight-class blowup since

### Required reading (for interviewers)

- Knight Capital incident report (SEC Litigation Release No. 22692, 2013)
- *The Flash Crash* — CFTC/SEC Joint Report (2010)
- *Volume-Synchronized Probability of Informed Trading* — Easley, López de Prado, O'Hara (2012)
- *Modeling Order-Flow Imbalance* — Cont, Kukanov, Stoikov (2014)
- *Hawkes processes in finance* — Bacry, Mastromatteo, Muzy (2015)

<br/>

---

<div align="center">

### *If you can't replay it, you can't trade it.*

<sub>**Khang** · 2026-05-18 · Week 8 — System Audit</sub>
<sub>Built with rigor, defended with numbers.</sub>

</div>
