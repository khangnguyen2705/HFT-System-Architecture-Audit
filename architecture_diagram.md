# Technical Architecture Diagram v2 — Systematic Equities Trading System

**Author:** Khang — Week 8 Submission (System Audit)
**Role lens:** Senior Quant, Jane Street Capital — Systematic Trading Group
**Asset class:** US Equities (NMS), mid-frequency microstructure (µs–ms regime)
**Deployment assumption:** Colocated in NY4 / NY5 / Mahwah / Carteret, cross-connected to NASDAQ, NYSE, CBOE, IEX, MEMX, ARCA. Drop-copy mirrored to a secondary DC for warm DR.

> **v2 upgrades from v1:**
> **①** Deterministic Replay / Parity CI / Shadow-Trade plane
> **②** Portfolio Factor-Risk (Factor VaR + Stress Overlay + Liquidity-Adjusted Sizing) inside the Risk Engine
> **③** Adversarial Microstructure / Toxicity Sidecar wired into Signal Engine and SOR

The canonical artifact is `architecture_diagram.svg`. Sources below are kept for portability and diff-review.

---

## 1. Primary Diagram (Mermaid)

```mermaid
flowchart LR
    %% =====================================================
    %% CONTROL PLANE
    %% =====================================================
    subgraph CTRL["⚙️  CONTROL PLANE  (out-of-band, ms-scale)"]
        direction LR
        OPS["Ops UI"]
        KILL["🛑 Kill-Switch<br/>(HW + SW)"]
        CFG["Config Service<br/>ZK/etcd · signed audit"]
        OPS --> CFG --> KILL
    end

    %% =====================================================
    %% HOT PATH
    %% =====================================================
    subgraph DATA["📡  DATA FEED"]
        NIC["NIC bypass<br/>Solarflare + Onload"]
        SEQ["Sequencer / Gap Detector<br/>A/B arbitration"]
        BOOK["Book Builder<br/>L2/L3 lock-free"]
        NIC --> SEQ --> BOOK
    end

    subgraph SIG["🧠  SIGNAL ENGINE"]
        FEAT["Feature Cache<br/>OFI · QI · micro-price · VPIN"]
        ALPHA["Alpha Library<br/>linear + GBDT"]
        COMBINE["Signal Combiner<br/>→ Δposition + urgency"]
        FEAT --> ALPHA --> COMBINE
    end

    %% v2 ③ — TOXICITY SIDECAR
    subgraph TOX["🟣 v2 ③ TOXICITY SIDECAR (isolated core)"]
        TOXIN["VPIN + Hawkes burst<br/>+ OFI-decay"]
        REGIME["regime ∈ {clean, toxic, halt}<br/>1 byte to shared memory"]
        TOXIN --> REGIME
    end

    subgraph RISK["🛡️  RISK ENGINE  (in-line, fail-CLOSED)"]
        PRE["Pre-Trade (15c3-5)<br/>fat-finger · max notional<br/>STP · locate"]
        FVAR["🟣 v2 ② Factor VaR<br/>20×20 EWMA cov<br/>ΔVaR per order"]
        STRESS["🟣 v2 ② Stress Overlay<br/>2008·2010·2020·2024 scenarios"]
        LIQ["🟣 v2 ② Liquidity-Adj Sizing<br/>limit ∝ ADV × depth"]
        LIVE["In-Flight Limits<br/>gross/net · drawdown · OTR"]
        PRE --> FVAR --> STRESS --> LIQ --> LIVE
    end

    subgraph EXEC["⚡  EXECUTION ENGINE"]
        SCHED["Child Scheduler<br/>TWAP/VWAP/POV/IS"]
        SOR["🟣 v2 ③ Toxicity-Aware SOR<br/>regime-byte → widen/shrink/IEX"]
        ENC["Encoder<br/>OUCH · BOE · FIX 4.4"]
        ACK["Ack Reconciler<br/>cl_ord_id ↔ exch_ord_id"]
        CF["🟣 v2 ③ Counterfactual Logger<br/>would-have-quoted edge in bps"]
        SCHED --> SOR --> ENC --> ACK --> CF
    end

    subgraph VEN["🏦  BROKERAGE / VENUE API"]
        GW["NASDAQ · NYSE · CBOE · MEMX · IEX"]
        DC["Drop-Copy Feed<br/>(independent recon)"]
    end

    %% Hot-path flow
    BOOK -- "L2 deltas ~1µs" --> FEAT
    BOOK -- "tap" --> TOXIN
    COMBINE -- "target Δ ~1µs" --> PRE
    LIVE -- "approved ~1µs" --> SCHED
    ENC -- "binary order <1µs" --> GW
    GW -. "fills" .-> ACK
    GW -.-> DC

    %% v2 ③ — regime byte fan-out
    REGIME -. "shared-mem<br/>1 byte" .-> SOR
    REGIME -. "freeze on halt" .-> COMBINE

    ACK -- "position Δ" --> LIVE
    DC -- "out-of-band recon" --> LIVE

    %% Control plane
    KILL -. "fail-closed gate" .-> ENC
    KILL -. "freeze" .-> COMBINE
    CFG -. "params · covariance · limits" .-> ALPHA
    CFG -.-> PRE

    %% =====================================================
    %% JOURNAL + OBSERVABILITY
    %% =====================================================
    subgraph OBS["📊  JOURNAL + OBSERVABILITY"]
        JRNL["Aeron / Chronicle<br/>single-writer journal"]
        TS["PTP / IEEE-1588<br/>GPS clock · HW timestamps"]
        METRICS["Prometheus + ClickHouse<br/>per-hop p50/p99/p999"]
        EYES["3 Eyes on Positions<br/>internal · drop-copy · DTCC T+1"]
    end

    BOOK -.-> JRNL
    COMBINE -.-> JRNL
    REGIME -.-> JRNL
    LIVE -.-> JRNL
    ACK -.-> JRNL
    DC -.-> JRNL

    %% =====================================================
    %% v2 ① — REPLAY / PARITY / SHADOW PLANE
    %% =====================================================
    subgraph REPLAY["♻ v2 ① REPLAY / PARITY / SHADOW PLANE"]
        RP["Deterministic Replay Harness<br/>bit-exact, compressed wall-clock"]
        CI["Parity CI Gate<br/>diff order stream vs golden<br/>any divergence = build red"]
        SHADOW["Shadow-Trade (parallel-live)<br/>candidate binary on live feed"]
        BRIDGE["Research ↔ Prod Bridge<br/>backtest IS replay"]
        RP --> CI
        SHADOW --> CI
        BRIDGE --> RP
    end

    JRNL --> RP
    CI -. "gates every deploy" .-> CFG
    DATA -. "live feed tap" .-> SHADOW

    %% =====================================================
    %% STYLING
    %% =====================================================
    classDef hot fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
    classDef risk fill:#ffebee,stroke:#b71c1c,stroke-width:3px,color:#000
    classDef v2 fill:#f3e5f5,stroke:#4a148c,stroke-width:2px,color:#000
    classDef ctrl fill:#e8eaf6,stroke:#1a237e,stroke-width:1px,color:#000
    classDef obs fill:#f1f8e9,stroke:#33691e,stroke-width:1px,color:#000
    classDef venue fill:#e0f2f1,stroke:#004d40,stroke-width:2px,color:#000

    class DATA,SIG,EXEC hot
    class RISK risk
    class CTRL ctrl
    class OBS obs
    class VEN venue
    class TOX,REPLAY v2
```

---

## 2. ASCII Fallback (v2)

```
                ┌──────────────────────── CONTROL PLANE (ms) ────────────────────────┐
                │   Ops UI ─── Config (etcd, signed) ─── 🛑 Kill-Switch (fail-closed)│
                └────────┬──────────────────┬──────────────────────────┬─────────────┘
                         │ params + cov     │ limits                   │ fail-closed gate
                         ▼                  ▼                          ▼
   ┌────────────┐   ┌────────────┐   ┌─────────────────┐   ┌────────────┐   ┌────────────┐
   │ DATA FEED  │──▶│  SIGNAL    │──▶│  RISK ENGINE    │──▶│ EXECUTION  │──▶│   VENUE    │
   │ ITCH/Pillar│   │ OFI · QI   │   │ ─── v1 ───      │   │ Scheduler  │   │ NASDAQ/NYSE│
   │ PITCH·SIP  │   │ micro-px   │   │ 15c3-5 pre-trade│   │ ┃ v2 ③ ┃   │   │ CBOE·MEMX  │
   │ NIC bypass │   │ VPIN       │   │ in-flight       │   │ Toxicity-  │   │ IEX (D-Lim)│
   │ A/B arb    │   │ ensemble   │   │ ─── v2 ② ───    │◀──│ aware SOR  │   │ drop-copy  │
   │ book build │   │ → urgency  │   │ Factor VaR Δ    │   │ Encoder    │   └────┬───────┘
   │ ┃ tap ┃────┼──▶│ ┃ v2 ③  ┃ │   │ Stress Overlay  │   │ Ack recon  │        │
   └─────┬──────┘   │ Toxicity   │   │ Liquidity-Adj   │   │ ┃ v2 ③ ┃   │        │
         │  ~1µs    │ Sidecar    │   │ ─────────────── │   │ Counterfact│        │
         │          │ → regime ──┼───┼───────────────▶┼──▶│ logger     │        │
         │          │   (1 byte) │   │                 │   └─────┬──────┘        │
         │          └─────┬──────┘   └────────┬────────┘         │  fills        │
         │                │  ~1µs             │  ~1µs            │  ~<1µs        │
         ▼                ▼                   ▼                  ▼               ▼
   ┌────────────────────────────────────────────────────────────────────────────────┐
   │  JOURNAL (Aeron · single-writer)  •  PTP/GPS clock  •  Prometheus+ClickHouse   │
   │  Three Eyes on Positions:  internal book  ·  drop-copy  ·  DTCC T+1            │
   └─────────────────────────────────┬──────────────────────────────────────────────┘
                                     │ journal feed
                                     ▼
   ┌─────────── v2 ① REPLAY / PARITY / SHADOW PLANE ─────────────────────────────┐
   │  ♻ Deterministic Replay  ⇄  Parity CI Gate  ⇄  Shadow-Trade  ⇄  Res↔Prod    │
   │  bit-exact replay        any divergence     parallel-live    backtest IS    │
   │  compressed wall-clock   = build red        candidate diff   replay         │
   └───────────────┬────────────────────────────────────────────────────────────┬┘
                   │ gates every config push (deploy gate)                       │
                   └─────────────────────────────────────────────────────────────┘
                                                ▲
                                                │ live feed tap
                                       (from Data Feed lane)

   v2 BADGES:  ┃ ① ┃ = Deterministic Replay   ┃ ② ┃ = Factor/Stress/Liq Risk   ┃ ③ ┃ = Toxicity Sidecar
```

---

## 3. Annotated Latency Budget v2 (tick-to-trade)

| # | Hop | Median | p99 | Notes |
|---|---|---|---|---|
| 1 | Exchange → fiber → colo rack | 0.3 µs | 0.5 µs | dark fiber |
| 2 | NIC ingress (Onload) | 0.5 µs | 1.0 µs | HW timestamp at wire |
| 3 | Feed handler + sequencer + book build | 1.8 µs | 5.5 µs | C++ lock-free |
| 4 | Feature compute (OFI/QI/micro-price/VPIN) | 2.5 µs | 6 µs | SIMD AVX-512 |
| 5 | Alpha eval + combiner | 1.5 µs | 5 µs | linear + GBDT leaf |
| 6 | **Risk v2** (Pre-trade + Factor VaR + Stress + Liq) | **3.5 µs** | **9 µs** | **+2.5 µs vs v1 — buys portfolio risk** |
| 7 | Execution: scheduler + toxicity-aware SOR + encode | 3.1 µs | 8 µs | regime byte read = 1 cache line |
| 8 | NIC egress + fiber to exchange | 0.5 µs | 1.0 µs | mirrors hop 2 |
| **Σ** | **Wire-to-wire (v2)** | **~12 µs** | **~28 µs** | **+3 µs vs v1, defensible** |

**Off-hot-path (don't count against tick-to-trade):**

| Component | Cadence | Latency | Why off-path |
|---|---|---|---|
| Toxicity Sidecar (v2 ③) | per tick | 5 µs sidecar core | shared-memory pub; hot path reads 1 byte |
| Replay Harness (v2 ①) | offline (CI + post-trade) | 0 µs | runs from journal, never blocks live |
| Shadow-Trade (v2 ①) | live, parallel | 0 µs | candidate binary in separate process group |
| Parity CI Gate (v2 ①) | every PR | minutes | replays 5 days, fails build on divergence |

> **Honest caveat:** the µs numbers above are the *budget*. v2 spends ~3 µs more than v1 for portfolio-aware risk and toxicity-aware routing. That tradeoff is defensible: the loss avoided in one correlated drawdown (Aug 2024 yen unwind, Mar 2020 COVID gap) dwarfs a year of latency-attributable PnL leak.

---

## 4. How to render this diagram

**Pre-rendered:** [`architecture_diagram.svg`](architecture_diagram.svg) in this folder is the canonical artifact — open it in any browser or image viewer; it scales without loss and exports cleanly to PDF.

The three sources above are kept for portability:
- **GitHub / Notion / Obsidian:** paste the Mermaid block from §1 — renders inline.
- **Submission textarea (LMS):** paste the ASCII version (§2) directly; reviewer sees the diagram even in a plain-text-only box.
- **draw.io:** the Mermaid block imports via *Arrange → Insert → Advanced → Mermaid*.

See `failure_modes.md` for the FMEA (with v2 upgrade failure modes) and `writeup.md` §6 for the v2 design-defense narrative.
