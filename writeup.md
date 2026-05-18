# Week 8 — System Audit: Technical Architecture Write-Up  (v2)

**Submission for:** Week 8 — *The Engine, Project 2 Review*
**Author:** Khang
**Lens:** Senior Quant, Jane Street Capital — Systematic Trading Group
**Companion artifacts:** `architecture_diagram.svg` (canonical) · `architecture_diagram.md` · `latency_budget.csv` · `failure_modes.md`

> **v2 = v1 core + three Jane Street upgrades:** ① Deterministic Replay / Parity CI / Shadow-Trade plane, ② Portfolio Factor-Risk inside the Risk Engine, ③ Adversarial Microstructure (Toxicity) Sidecar.
> v1 numbers are retained for comparison; §6 below defends each upgrade end-to-end.

---

## 1. System Overview

The system is a colocated, software-path US equities trading platform operating in the **microstructure-frequency regime** (tick-to-trade ≈ 5–25 µs median, parent-order horizon seconds-to-minutes). It is designed for a small number of correlated alpha strategies running across NASDAQ, NYSE, CBOE/EDGX, MEMX, ARCA, and IEX. Infrastructure assumptions: physical colocation in NY4/NY5/Mahwah/Carteret, kernel-bypass NICs (Solarflare X2 + OpenOnload), C++ on isolated cores (`isolcpus`, `nohz_full`, pinned IRQs), and PTP-disciplined clocks.

The diagram in `architecture_diagram.md` shows five hot-path stages — **Data Feed → Signal Engine → Risk Engine → Execution Engine → Venue API** — wrapped by a control plane (config + kill-switch) and an observability/journal plane (single-writer journal + nanosecond timestamps).

---

## 2. Data Flow & Latency

Per-hop budget for **v2** (full table in `latency_budget.csv`; v1 baseline retained for comparison):

| Stage | v1 median | **v2 median** | v2 p99 | What changed in v2 |
|---|---|---|---|---|
| Data Feed (fiber → NIC → book) | 2.6 µs | 2.6 µs | 7.0 µs | unchanged; v2 adds an upstream tap to the Toxicity Sidecar |
| Signal Engine (features → alpha → combiner) | 4.0 µs | 4.0 µs | 11 µs | unchanged on hot path; Toxicity Sidecar runs off-core |
| **Risk Engine** (pre-trade + Factor VaR + Stress + Liq + in-flight) | 1.0 µs | **3.5 µs** | 9 µs | **v2 ② adds Factor VaR + Stress + Liquidity-Adj; +2.5 µs** |
| Execution (sched + Toxicity-Aware SOR + encode + NIC TX) | 2.9 µs | 3.1 µs | 8 µs | v2 ③ SOR reads 1 byte from shared memory (~+0.2 µs) |
| **Wire-to-wire (ours)** | ~9 µs | **~12 µs** | **~28 µs** | **+3 µs vs v1, defensible (see §6)** |
| Venue match (out of our control) | 50–200 µs | 50–200 µs | 1 ms+ | unchanged |

**Off hot path (don't count against tick-to-trade):**
- **Toxicity Sidecar (v2 ③):** 5 µs on an isolated core — hot path only reads the 1-byte regime state.
- **Replay Harness & Parity CI (v2 ①):** offline, never blocks live.
- **Shadow-Trade (v2 ①):** parallel-live process group, separate from prod.

Two parallel planes operate at different time-scales:
- **Hot path (µs):** data → signal → risk → execution, all single-writer, lock-free, on pinned cores.
- **Warm path (ms–s):** parent-order scheduling, portfolio risk, calibration, ops dashboards.

The split matters because the µs hot path *cannot* afford locks, allocations, or syscalls — anything that can block goes on the warm path with backpressure isolation.

---

## 3. Failure Modes & Recovery (highlights — full FMEA in `failure_modes.md`)

The three failure scenarios most likely to come up in a Jane Street panel:

1. **Lost order ack ("did it fill or didn't it?").** The wrong answer is to resend — that risks doubling the position. The right answer is to mark the order `AMBIGUOUS`, freeze further activity on that symbol, query order status via FIX, and reconcile against the **drop-copy feed** (which is a separate TCP session originated by the exchange, so it survives the loss of our primary session). Only resume when book state is independently verified.

2. **Risk engine becomes unresponsive.** The risk engine sits *inline* in the order path with a hard timeout (≈100 µs). If it does not respond, the execution gateway **rejects all new orders by default** — fail CLOSED. We never bypass risk to "keep trading"; the cost of a stuck order is bounded, the cost of an unbounded position is not.

3. **Clock drift.** If PTP offset exceeds tolerance (~1 µs), all microstructure-sensitive strategies are auto-disabled. Microstructure alpha is built on relative event timing; without a trusted clock, signal quality is undefined behavior. This is the failure mode most teams under-engineer.

A fourth, regulatory: **SEC Rule 15c3-5** mandates *pre-trade* risk controls — fat-finger, max-notional, max-position, restricted-list. These cannot be bypassed, sampled, or moved to a sidecar. They are inline, in every order, every time.

---

## 4. Component Interaction Notes

- **Sync vs async boundaries.** Everything between the NIC ingress and the NIC egress is *synchronous* and on a single core (or a small NUMA-local group). Journal writes, metrics, alerts, ops UI updates are *asynchronous* — they consume from a tail of the journal so they cannot back-pressure the hot path.
- **State ownership.** The position book has exactly one writer (the ack reconciler). The risk engine reads from a shared-memory snapshot updated by that writer. No two-phase commits, no distributed locks; the system stays correct by being small and single-master per concern.
- **Idempotency.** Every order carries a strictly monotonic `cl_ord_id`. Encoder refuses to emit a duplicate. The exchange-assigned `exch_ord_id` is paired in the reconciler; any divergence is a P0 incident.
- **Replay.** The single-writer journal (Aeron or Chronicle Queue) is the source of truth for crash recovery. On restart, every component replays from its last journaled checkpoint; we do not trust in-memory state across a restart.
- **Independent verification.** Position state is reconciled against the **drop-copy feed** every few seconds intraday and against **DTCC clearing** overnight. Three independent eyes on positions — internal book, drop-copy, clearing — is the firm-survival principle.

---

## 5. Design Tradeoffs I Would Defend in Interview

| Decision | Alternative | Why I chose this |
|---|---|---|
| **Inline risk engine**, not sidecar | Async risk with post-hoc kill | Sidecar risk means orders can leave the building before they are checked. 15c3-5 requires pre-trade; more importantly, the worst-case loss of a misrouted order in µs of unchecked time can exceed a full year of P&L. The latency cost (~1 µs) is worth it. |
| **Binary protocols** (OUCH, BOE) on primary venues; FIX as fallback | FIX everywhere for engineering simplicity | FIX 4.4 is ~10–20× the bytes and parse cost of OUCH. On NASDAQ where we send the most volume, OUCH saves several µs per order — multiplied by millions of orders/day, it pays for itself. FIX stays for venues without a native binary option. |
| **Single-writer journal** (Aeron / Chronicle), in-memory + memory-mapped | Kafka / distributed log | The hot path cannot tolerate a network hop or broker indirection. A single-writer mmap'd journal is sub-µs and gives us bit-exact replay. We pay the cost of running this redundantly across two machines for HA. |
| **C++ on isolated cores**, not Java/Go/Rust | Rust is tempting | The hot path is C++ for ecosystem (FIX engines, exchange libs, FPGA SDKs all C++) and for predictable codegen. Rust is great and we use it on the warm path. The hot path stays C++ until the tooling lead is gone. |
| **Fail-closed everywhere**, even at the cost of missed opportunity | Fail-open to avoid stop-outs | The asymmetry is enormous: a missed trade costs the spread; an unchecked trade can blow up the firm (Knight 2012 lost $440M in 45 minutes from a fail-open deployment). Always fail closed. |
| **Strategy decides; risk vetoes** | Risk shapes orders | Separation of concerns. Risk should be a simple, auditable veto layer — not an optimizer. If risk starts modifying orders, you cannot reason about what your strategy is doing. |
| **Drop-copy as independent reconciler** | Trust own ack stream | The single most important resilience pattern in HFT. Your own state can be wrong; an exchange-originated drop-copy stream is the cheapest credible second opinion. |

---

## 6. v2 Upgrade Defense — the three additions, end-to-end

The v1 system is correct. v2 is what an actual Jane Street senior quant would push for after staring at it for 30 minutes. Each upgrade is small in code, large in firm-protection.

### Upgrade ① — Deterministic Replay / Parity CI / Shadow-Trade plane

**The problem v1 has.** v1 can journal everything, but it cannot *prove* that what ran in production is what would run today against the same inputs. Every catastrophic HFT incident (Knight 2012, KCG 2013, the 2010 Flash Crash) has the same DNA: a divergence between intended and actual behavior that nobody could replay.

**What v2 ① adds.**
1. A **Deterministic Replay Harness** that ingests the journal and re-runs the exact hot-path binary in compressed wall-clock. Output is hashed and compared byte-for-byte. Achieving this requires eliminating non-determinism on the hot path: no `gettimeofday()`, no `std::unordered_map`, no `std::random` without a journaled seed, no `-ffast-math`, pinned compiler + flags. Time comes from journaled HW timestamps only.
2. A **Parity CI Gate** that replays the last 5 trading days on every PR. Any byte-level divergence in the order stream fails the build. Latency p99 budgets are also enforced — any hop regressing > 10% fails the build.
3. A **Shadow-Trade** binary that consumes the live feed in parallel with prod, emits a "would-have-sent" stream to the journal, and is compared in real time. Promotion requires both parity-CI green *and* a passing KS-test on shadow PnL vs research backtest.
4. A **Research ↔ Prod Bridge:** the same compiled binary is used in research, backtest, replay, shadow, and prod. The researcher's notebook span is linkable to a journal range. The backtest *is* a replay — by construction, not by hope.

**Cost.** Engineering: months. Hot-path latency: 0 µs (entirely offline + parallel).
**Benefit.** The right to deploy any code, any time, with a defensible audit trail. The single most important infrastructural moat at a top-tier firm.

### Upgrade ② — Portfolio Factor-Risk inside the Risk Engine

**The problem v1 has.** v1's risk engine answers "is this order legal?" (15c3-5: yes / no). It does *not* answer "is this order *wise* given my current portfolio?" 50 correlated short-vol positions look fine to scalar limits; they are one giant trade. The 2007 quant quake and August 2024 yen-unwind both punished firms whose risk systems treated correlated bets as independent.

**What v2 ② adds.**
1. **Factor VaR (marginal):** every fill incrementally updates a 20×20 EWMA covariance matrix over factors (sector, momentum, size, beta, short-vol, liquidity, value). Before approving an order, the risk engine computes `ΔVaR = VaR(portfolio + order) − VaR(portfolio)`. Reject if the marginal contribution exceeds the portfolio cap. The matrix-vector op fits in L1 cache — costs ~1.2 µs.
2. **Stress Overlay:** per-symbol precomputed PnL under canonical scenarios (2008-09-15, 2010-05-06, 2020-03-16, 2024-08-05 yen unwind). Worst-case stressed PnL of the *resulting* portfolio is the hard cap — reject if breached.
3. **Liquidity-adjusted sizing:** every position limit is scaled by current ADV × quoted depth. Building positions we cannot unwind in N minutes at Y% participation rate is rejected by construction.

**Cost.** +2.5 µs on the inline risk path (3.5 µs total).
**Benefit.** Portfolio-aware veto power. The latency cost is a rounding error against the loss avoided in one correlated drawdown event. Defensible to any risk panel.

**Failure-mode discipline (v2 ②):** if the overnight covariance refresh job failed, the risk engine *refuses to start*. We never silently fall back to scalar limits — that would create the worst possible scenario where ops believes Factor VaR is on while it isn't.

### Upgrade ③ — Adversarial Microstructure / Toxicity Sidecar

**The problem v1 has.** Every market-making strategy in size dies the same death: adverse selection. v1 measures success by spread captured. Real desks measure success by **realized spread minus adverse-selection cost**. v1 has no defense against an informed counterparty hitting our quotes 100 ms before a news print.

**What v2 ③ adds.**
1. **Toxicity Sidecar** on an isolated core: combines VPIN (Volume-Synchronized Probability of Informed Trading), Hawkes-process burst detector (clustering of aggressive trades on one side), and OFI-decay (queue imbalance dynamics). Emits a single byte to shared memory: `regime ∈ {clean, toxic, halt}`.
2. **Toxicity-Aware SOR**: hot-path reads the regime byte (1 cache line). On `toxic`, the SOR widens spread, shrinks displayed size, prefers IEX (their 350 µs speed bump + D-Limit / discretionary-peg orders are *specifically designed* to reject toxic flow), and in the limit fully withdraws.
3. **Counterfactual Logger**: every "would-have-quoted" order suppressed by the filter is logged with its hypothetical fill. Daily we compute realized P&L of "filter on" vs "filter off (would-have)" — the toxicity edge is measured in basis points and audited.

**Cost.** +0.2 µs on hot path (one byte from shared memory). 5 µs sidecar compute, off the hot path.
**Benefit.** Edge that *scales*. The bigger you trade, the more adverse-selection matters. This upgrade converts a project that wins on small size into a system that survives at real size.

**Failure-mode discipline (v2 ③):** if the sidecar dies, the hot path **assumes "toxic"** (fail-safe, not fail-clean). The cost of a missed quote is the spread; the cost of an unchecked toxic fill is unbounded.

### How the three fit together

Upgrade ① is the *foundation*: you cannot safely deploy ② or ③ to a system you cannot bit-exactly replay. Upgrade ② protects against *portfolio* failures (correlated drawdowns). Upgrade ③ protects against *microstructure* failures (adverse selection). Together they raise the system from "student-grade correctness on small size" to "deployable at real capital."

If forced to pick one for week 9: build ① first. It is the upgrade that *makes the other two safe*.

---

## 7. What I would build next (week 10+, post-v2)

- **Chaos drills:** weekly scheduled kill of a primary FIX session in test; verify cancel-on-disconnect + secondary takes over within SLA.
- **Drop-copy-only reconstruction service:** rebuild the firm position book from drop-copy alone, daily, as an independent audit (complements v2 ① replay).
- **Online regime detector for factor covariance:** change-point detection on the EWMA, automatically tighten ΔVaR threshold when correlations spike.
- **Cross-asset risk attribution:** the equity book unknowingly has Treasury beta; the FX book unknowingly has SPX beta. A warm-path factor-decomposition service that exposes hidden exposures.
- **Adversarial drill:** synthetic informed-trader simulator in shadow environment; tune toxicity sidecar thresholds via reinforcement learning, gate via Parity CI.

---

*All numbers are interview-defensible budgets, not vendor marketing. Real systems hit them on clean days and miss them at p999; the engineering job is shrinking that gap. v2's +3 µs of latency buys what no amount of latency could buy back: portfolio-aware risk, adversarial defense, and the right to deploy.*
