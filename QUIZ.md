# 🧪 Self-Test Quiz — HFT Architecture
### Drawn entirely from the Week 8 submission package (README · BEGINNER_GUIDE · writeup · architecture_diagram · failure_modes · latency_budget)

> **How to use this quiz:**
> 1. **Cover the answer key at the bottom** before you start.
> 2. Work through each section in order — they build on each other.
> 3. **Write your answer down** (paper, notes app, whatever). Don't just *think* "I know this" — committing an answer is the test.
> 4. After each section, check answers and **note which ones you got wrong** + **why**.
> 5. The four difficulty tiers map to: 🟢 freshman → 🟡 intermediate → 🔴 senior quant → 🟣 panel-grade.
>
> **Scoring:** 50 questions, 1 point each. **45+ = ready for interview. 35–44 = good, fill the gaps. <35 = re-read BEGINNER_GUIDE and try again.**

---

## 📋 Sections

1. [🟢 Fundamentals (10 questions)](#-section-1--fundamentals)
2. [🟡 Architecture & Latency (10 questions)](#-section-2--architecture--latency)
3. [🟡 Risk & Failure Modes (10 questions)](#-section-3--risk--failure-modes)
4. [🔴 The v2 Upgrades (10 questions)](#-section-4--the-v2-upgrades)
5. [🟣 Scenario / System Design (5 questions)](#-section-5--scenario--system-design)
6. [🔢 Numerical / Latency Math (5 questions)](#-section-6--numerical--latency-math)
7. [✅ Answer Key (no peeking)](#-answer-key)

---

## 🟢 Section 1 — Fundamentals
*Test: can you survive a coffee-chat with someone who works in HFT?*

**Q1.** In HFT, what is the typical order of magnitude for "tick-to-trade" latency in a competitive software path?
- a) Milliseconds (ms)
- b) Microseconds (µs)
- c) Nanoseconds (ns)
- d) Seconds

**Q2.** What does "colocation" mean?
- a) Buying stock in the same sector as another firm
- b) Putting your trading servers physically in the same building as the exchange
- c) Co-investing with another fund
- d) Sharing software libraries between teams

**Q3.** Which of the following is **not** one of the five hot-path stages in the architecture?
- a) Data Feed
- b) Signal Engine
- c) Backtest Engine
- d) Execution Engine

**Q4.** The kill-switch must be:
- a) Software-only, controlled by the trading desk
- b) Hardware-only, on a physical button
- c) Both hardware and software, fail-CLOSED
- d) Optional, depending on the strategy

**Q5.** What does SEC Rule 15c3-5 require?
- a) Daily reporting of all trades to the SEC
- b) Pre-trade risk controls on every order, inline (not async)
- c) Posting collateral for short sales
- d) Public disclosure of HFT algorithms

**Q6.** When does the Toxicity Sidecar's regime change "behavior"?
- a) When the market opens
- b) When VPIN + Hawkes burst + OFI-decay suggest informed-trader flow
- c) On every earnings announcement
- d) Once a day at 4:00 PM ET

**Q7.** Which protocol is **slower** but more widely supported?
- a) OUCH 4.2
- b) BOE
- c) FIX 4.4
- d) ITCH

**Q8.** What is the "drop-copy" feed?
- a) Backup of the order book
- b) Independent stream of your own activity sent by the exchange over a separate TCP session
- c) A copy of the strategy code dropped to the SOR
- d) A log of cancelled orders

**Q9.** In the architecture, the journal is:
- a) Multi-writer, distributed across machines
- b) Single-writer, memory-mapped, sub-µs append
- c) A SQL database
- d) Optional — only used for compliance

**Q10.** Which feature measures "the probability that current trades are from someone with private information"?
- a) Micro-price
- b) Queue Imbalance (QI)
- c) VPIN
- d) Order Flow Imbalance (OFI)

---

## 🟡 Section 2 — Architecture & Latency
*Test: can you reason about the diagram without looking at it?*

**Q11.** Why is the hot path written in C++ (and not Java, Go, or Python)?
- a) C++ is the most popular language at HFT firms
- b) Predictable codegen, no GC, ecosystem fit, and no runtime jitter
- c) C++ has the best machine-learning libraries
- d) Legacy — it just hasn't been replaced yet

**Q12.** What's the total v2 wire-to-wire latency (median, ours)?
- a) ~3 µs
- b) ~9 µs
- c) ~12 µs
- d) ~50 µs

**Q13.** Why does v2 cost ~3 µs more than v1?
- a) v2 uses a slower compiler
- b) v2 adds Factor VaR + Stress Overlay + Liquidity-Adj Sizing to the inline Risk Engine
- c) v2 logs more data
- d) v2 supports more venues

**Q14.** The Toxicity Sidecar adds **only ~0.2 µs to the hot path** even though its own compute is ~5 µs. Why?
- a) It runs on FPGA
- b) It runs on an isolated core and publishes a single byte to shared memory; the hot path just reads that byte
- c) It's only enabled at market open
- d) It runs only on every 10th tick

**Q15.** Why does the system use **kernel bypass** (Solarflare + Onload)?
- a) To skip the Linux network stack and shave ~5-10 µs off packet receive time
- b) To avoid paying license fees for the OS
- c) For better security
- d) To support more protocols simultaneously

**Q16.** "A/B line arbitration" in the Data Feed means:
- a) Two strategies A and B trade against each other
- b) The exchange sends duplicate market data on two channels; sequencer picks whichever arrives intact
- c) Two separate alpha models vote on the trade
- d) Backup tape archive

**Q17.** What's the **median Risk Engine latency in v2**?
- a) 1.0 µs
- b) 2.0 µs
- c) 3.5 µs
- d) 10 µs

**Q18.** PTP (IEEE-1588) is used for:
- a) Routing orders between venues
- b) Sub-microsecond clock synchronization across servers, disciplined by GPS
- c) Encrypting messages
- d) Compressing market data

**Q19.** If the PTP clock drifts more than 1 µs, what should the system do?
- a) Ignore it — 1 µs is small
- b) Auto-disable all microstructure strategies — signals built on untrusted time are undefined
- c) Switch to system clock
- d) Continue trading but flag for audit

**Q20.** Why is the journal **single-writer**?
- a) It's a regulatory requirement
- b) To guarantee a total order of events with no locks and sub-µs append, enabling bit-exact replay
- c) To save disk space
- d) Multi-writer journals don't exist

---

## 🟡 Section 3 — Risk & Failure Modes
*Test: do you know what stops a Knight Capital incident?*

**Q21.** You sent an order but did **not** receive an acknowledgment within the timeout. What's the right action?
- a) Resend the order — the original was probably lost
- b) Assume it didn't fill and move on
- c) Mark it AMBIGUOUS, query order status, reconcile against drop-copy, do not resend
- d) Send a cancel for it just to be safe

**Q22.** The Risk Engine becomes unresponsive (100 µs timeout exceeded). What does the system do?
- a) Bypass risk and continue trading
- b) Switch to a backup risk service automatically
- c) Reject every new order at the gateway (fail-CLOSED)
- d) Halt the kill-switch

**Q23.** Why fail-CLOSED on risk and not fail-OPEN?
- a) Fail-OPEN is faster
- b) Asymmetric cost: missed opportunity is bounded; unchecked-position loss is unbounded (Knight 2012 = \$440M in 45 min)
- c) Regulators prefer fail-CLOSED
- d) It uses less CPU

**Q24.** Your internal book says you hold 100 shares; the drop-copy says 1,000. What do you do?
- a) Auto-reconcile to whichever has the higher confidence score
- b) Halt that symbol immediately and reconcile manually
- c) Trust internal book — drop-copy is often stale
- d) Trust drop-copy — exchanges don't lie

**Q25.** The Toxicity Sidecar process dies. The hot path should now assume:
- a) regime = "clean"
- b) regime = "toxic" (fail-safe default)
- c) regime = whatever it last published
- d) Ignore toxicity entirely

**Q26.** The overnight Factor VaR covariance refresh job failed. The Risk Engine should:
- a) Use yesterday's covariance silently
- b) Fall back to v1 scalar limits without alerting
- c) Refuse to start trading until covariance is fresh; alert ops
- d) Skip the Factor VaR check until it's available

**Q27.** Why does v2's Replay/Parity-CI plane have a **fail-the-build** rule on byte-level divergence?
- a) To make CI more expensive and discourage frequent deploys
- b) Because production deploys without bit-exact reproducibility lead to incidents nobody can replay (Knight, KCG, Flash Crash patterns)
- c) Because regulators require it
- d) It's a default behavior of Aeron

**Q28.** Which of the following is a **regulatory mandate** in the US?
- a) Drop-copy reconciliation
- b) Single-writer journal
- c) Pre-trade risk controls (SEC Rule 15c3-5)
- d) PTP clock synchronization

**Q29.** The **Three Eyes Principle** for positions refers to:
- a) Three traders monitoring the desk
- b) Three independent records: internal book, drop-copy feed, DTCC T+1 clearing
- c) Three exchange venues simultaneously
- d) Three layers of the risk engine

**Q30.** Why does the system have **cancel-on-disconnect** enabled at the venue?
- a) To save on connection fees
- b) So that if the FIX session drops, the exchange auto-cancels working orders rather than leaving us with unmanaged risk
- c) To force a graceful shutdown of the strategy
- d) It's a NASDAQ-only feature; not used elsewhere

---

## 🔴 Section 4 — The v2 Upgrades
*Test: can you defend each upgrade in front of a senior quant?*

**Q31.** Which v2 upgrade is the **foundation** that makes the other two safe to deploy?
- a) ② Factor Risk
- b) ③ Toxicity Sidecar
- c) ① Deterministic Replay / Parity CI
- d) None — they're independent

**Q32.** The phrase *"backtest IS replay"* means:
- a) Replays should be backtested before going live
- b) The exact same compiled binary is used in research, replay, shadow, and prod — eliminating research/prod parity drift by construction
- c) Backtests are stored in the journal
- d) Replays inherit parameters from the most recent backtest

**Q33.** What sources of non-determinism must be eliminated for v2 ① to work? *(Select all that apply.)*
- a) `std::chrono::now()` on the hot path
- b) `std::unordered_map` (iteration order is implementation-defined)
- c) Thread-scheduling-dependent code paths
- d) `-ffast-math` compile flag
- e) Floating-point operations entirely

**Q34.** Why use a 20×20 factor covariance matrix and not a 5,000×5,000 stock-by-stock covariance?
- a) Memory cost
- b) Update cost
- c) L1 cache fit, so matrix-vector op stays in budget (~1 µs); stock-by-stock is too sparse and too noisy
- d) All of the above

**Q35.** Stress Overlay scenarios in v2 ② include:
- a) 2008-09-15 (Lehman), 2010-05-06 (Flash Crash), 2020-03-16 (COVID gap), 2024-08-05 (yen unwind)
- b) Only the 2008 financial crisis
- c) Random Monte Carlo scenarios generated daily
- d) Whatever scenarios the trader prefers

**Q36.** Liquidity-adjusted sizing in v2 ② enforces:
- a) That every position can be unwound within N minutes at Y% participation rate
- b) That positions are sized by alpha confidence only
- c) That all positions are equal-weighted across symbols
- d) That ADV is ignored to allow opportunistic sizing

**Q37.** The Toxicity Sidecar combines **three** signals. They are:
- a) RSI, MACD, Bollinger Bands
- b) VPIN, Hawkes burst detector, OFI-decay
- c) P/E ratio, EPS surprise, short interest
- d) Mid-price, spread, ADV

**Q38.** When the SOR sees `regime = toxic`, it should:
- a) Send more aggressive orders to capture flow
- b) Widen spread, shrink size, prefer IEX (D-Limit / discretionary peg), or withdraw
- c) Continue normal routing — toxicity is informational only
- d) Pause for exactly 350 µs

**Q39.** Why is IEX **specifically preferred** in toxic regimes?
- a) IEX has the lowest fees
- b) IEX's 350µs speed bump + D-Limit / discretionary-peg orders are designed to reject toxic flow
- c) IEX is the largest US exchange by volume
- d) IEX is colocated next to NASDAQ

**Q40.** The Counterfactual Logger exists to:
- a) Replace the journal
- b) Measure the toxicity filter's edge in basis points by logging "would-have-quoted" hypothetical fills and comparing to realized PnL
- c) Detect duplicate orders
- d) Replay yesterday's market

---

## 🟣 Section 5 — Scenario / System Design
*Open-ended. Each one is the kind of question a Jane Street panel actually asks. Write 2–6 sentences per answer.*

**Q41.** *"Walk me through what happens, end-to-end, from the moment a quote updates on NASDAQ to the moment your matching order arrives back at NASDAQ. Cover every hop, the latency at each, and what could go wrong."*

> *(Self-grade: do you mention all 5 boxes? Do you name kernel bypass, sequencer, factor risk, toxicity sidecar, OUCH encoder, drop-copy? Do you estimate ~12 µs median total? If you got <4 of those, re-read writeup.md §4.)*

**Q42.** *"You're the senior on-call. At 11:14 AM, you see realized PnL on the desk diverge from drop-copy by \$50,000. What's your sequence of actions in the next 60 seconds?"*

> *(Self-grade: do you halt the affected symbol(s), trigger the kill-switch on that strategy, manually reconcile, log to incident channel, and avoid auto-correcting? If you said "I'd auto-correct to drop-copy" — you fail.)*

**Q43.** *"Why is inline risk (in the hot path) preferred over sidecar risk (async) — even though async would save 1–3 µs?"*

> *(Self-grade: do you cite 15c3-5? Knight Capital? The asymmetry between missed-opportunity cost and unchecked-loss cost? Are you fluent enough to defend it without notes?)*

**Q44.** *"How would you decide whether to deploy a new strategy to production?"*

> *(Self-grade: do you mention parity CI green? Shadow-trade canary? KS-test of shadow PnL vs research backtest? Stress overlay sign-off? Risk-manager approval? Hash-pinned model artifact?)*

**Q45.** *"A junior engineer wants to add a `std::unordered_map` to the hot path because it's faster than the existing intrusive RB-tree for cache lookups. What do you say?"*

> *(Self-grade: do you reject not on perf grounds but on **determinism** grounds? Does your answer reference v2 ① replay parity? Bonus: do you suggest a sorted alternative or a hash with a fixed seed?)*

---

## 🔢 Section 6 — Numerical / Latency Math
*Whip out a calculator if needed. Show your work.*

**Q46.** Light travels approximately **300,000 km/s in vacuum** (about 200,000 km/s in glass fiber). The NASDAQ data center is in Carteret, NJ. A trader's office in Manhattan is ~30 km away. What is the *one-way* fiber latency between them, in microseconds (rough estimate)?

**Q47.** If your wire-to-wire latency is 12 µs median and a competitor's is 5 µs, the competitor reacts to a price change before you do by how much (assuming both see the update simultaneously)?

**Q48.** The exchange matching engine adds **50–200 µs** (typical median). Given v2's ~12 µs of your own software path, what's the realistic round-trip from "your software decides to send" to "you get an ack back" (median)?

**Q49.** Sum the latency rows for the v2 Risk Engine sub-components from the CSV:
- Pre-Trade 15c3-5: 0.6 µs
- Factor VaR: 1.2 µs
- Stress Overlay: 0.5 µs
- Liquidity-Adj Sizing: 0.3 µs
- In-Flight Limits: 0.4 µs

What does v2 Risk Engine median latency total to? Does it match the headline number in the README?

**Q50.** The Toxicity Sidecar sees 5 µs of compute per tick (off the hot path). If a busy stock has **300,000 ticks per trading day** (6.5 hours), how much aggregate sidecar-CPU-time is spent on that one stock per day? Express in seconds.

---

## ✅ Answer Key

<details>
<summary><strong>🔒 Click to reveal the answer key (no peeking until you've written down your answers!)</strong></summary>

### Section 1 — Fundamentals

1. **b)** Microseconds. The system targets ~12 µs median. Milliseconds would be uncompetitive; nanoseconds are FPGA-only territory.
2. **b)** Putting servers in the exchange's building. Latency = ~5 ns per meter — colo is the only way to compete.
3. **c)** Backtest Engine. Backtest is a research/replay activity, not a hot-path stage. The 5 boxes are Data Feed → Signal → Risk → Execution → Venue.
4. **c)** Both hardware and software, fail-CLOSED. Single-source kill-switches are a Knight-class risk.
5. **b)** Pre-trade risk controls on every order, inline. This is *the* regulatory floor for US broker-dealers.
6. **b)** When VPIN + Hawkes burst + OFI-decay flag informed-trader flow. The sidecar publishes a regime byte to shared memory.
7. **c)** FIX 4.4. It's text-based, ~10–20× the bytes of OUCH/BOE. Used as fallback for venues without a native binary.
8. **b)** Independent stream of your own activity over a separate TCP session. The "second eye" of the Three Eyes Principle.
9. **b)** Single-writer, memory-mapped, sub-µs append. Aeron or Chronicle Queue.
10. **c)** VPIN — Volume-Synchronized Probability of Informed Trading.

### Section 2 — Architecture & Latency

11. **b)** Predictable codegen, no GC, ecosystem fit, no runtime jitter. Rust is increasingly viable; managed runtimes (Java, Go) are not for the hot path.
12. **c)** ~12 µs median (v1 was ~9 µs; v2 adds ~3 µs inline risk).
13. **b)** Factor VaR + Stress + Liquidity-Adj Sizing inline in the Risk Engine. ~2.5 µs of that. The remainder is +0.2 µs at the SOR (toxicity-aware) and integration overhead.
14. **b)** Isolated sidecar core, 1-byte shared-memory publish; hot path reads a single byte. This is the cardinal pattern: heavy compute off-path, cheap result on-path.
15. **a)** Skip the Linux network stack — saves ~5–10 µs per packet. The OS just isn't fast enough for HFT.
16. **b)** Duplicate market data on two channels; sequencer arbitrates. Standard exchange redundancy.
17. **c)** 3.5 µs (v2). v1 was 1.0 µs.
18. **b)** Sub-µs clock sync, GPS-disciplined. Without it, microstructure features are undefined.
19. **b)** Auto-disable microstructure strategies. Signals depend on relative event timing; an untrusted clock means corrupt features.
20. **b)** Total order, no locks, sub-µs append, enabling bit-exact replay. The whole v2 ① upgrade rests on this.

### Section 3 — Risk & Failure Modes

21. **c)** Mark AMBIGUOUS, query order status, reconcile against drop-copy, never resend. Resending = double-fill risk.
22. **c)** Reject every new order — fail-CLOSED. This is the answer to the most common HFT interview question.
23. **b)** Asymmetric cost. Missed opportunity ≈ the spread. Unchecked position ≈ firm-killer. Knight 2012 is the canonical case study.
24. **b)** Halt the symbol, manually reconcile. Auto-correcting between independent sources of truth is how small reporting errors become real position errors.
25. **b)** "toxic" (fail-safe default). Cost of false-toxic = forgone spread. Cost of false-clean = unbounded adverse selection.
26. **c)** Refuse to start, alert ops. Silent fallback to scalar is the worst-of-both: ops *thinks* Factor VaR is on while it isn't.
27. **b)** Bit-exact reproducibility is the foundation of every post-incident analysis. Without it, you can't safely deploy.
28. **c)** SEC Rule 15c3-5. The others are best practices; only 15c3-5 is law for US broker-dealers.
29. **b)** Internal book / drop-copy / DTCC T+1. Three independent sources of truth. Any disagreement = halt + manual reconcile.
30. **b)** If the FIX session drops, exchange auto-cancels working orders. Otherwise unmanaged risk could be left exposed across a disconnect.

### Section 4 — The v2 Upgrades

31. **c)** ① Deterministic Replay / Parity CI. Factor Risk and Toxicity are unsafe to deploy without bit-exact replay; this is the foundational principle.
32. **b)** Same binary used in research, replay, shadow, and prod. Eliminates parity drift by construction.
33. **a, b, c, d** — all four. *Not* (e): floating point itself isn't non-deterministic if compiler flags are pinned and `-ffast-math` is banned.
34. **c)** L1 cache fit. The matrix-vector op for `ΔVaR` has to stay in budget (~1 µs). Stock-by-stock covariance is also too sparse and noisy to estimate.
35. **a)** 2008-09-15, 2010-05-06, 2020-03-16, 2024-08-05. Canonical historical scenarios.
36. **a)** Position must be unwindable in N minutes at Y% participation rate. Prevents you from building positions you cannot exit.
37. **b)** VPIN + Hawkes burst + OFI-decay. (Not a, c, or d — those are common-stock indicators not microstructure metrics.)
38. **b)** Widen spread, shrink size, prefer IEX, or withdraw. The toxicity-aware SOR is the consumer of the regime byte.
39. **b)** IEX's 350µs speed bump + D-Limit / discretionary-peg orders are *specifically designed* to reject toxic flow. That's its core value proposition.
40. **b)** Measure the toxicity filter's edge in bps by logging would-have-quoted hypothetical fills vs realized PnL. Without this you can't tune the filter.

### Section 5 — Scenario / System Design

**Q41 — sample strong answer:**
> NASDAQ publishes a quote update on its multicast feed. The packet hits our Solarflare NIC (kernel bypass, ~0.5 µs), then the sequencer + A/B arbitrator + book builder normalize it (~1.5 µs). The feature cache updates OFI, QI, micro-price, VPIN incrementally (~2.5 µs). Alpha eval + combiner produces a target Δposition with urgency (~1.5 µs). Risk Engine v2 runs pre-trade 15c3-5, then ΔVaR on the 20×20 factor covariance, then stress overlay, then liquidity check (~3.5 µs total). The toxicity-aware SOR reads the regime byte from shared memory and picks a venue (~0.8 µs), the encoder serializes to OUCH 4.2 (~1 µs), and the NIC TX sends it back over the fiber to NASDAQ (~0.5 µs). Total: ~12 µs median. Failure modes at each hop: feed gap → A/B + retransmit; risk timeout → fail-CLOSED reject; ack lost → AMBIGUOUS + drop-copy reconcile.

**Q42 — sample strong answer:**
> First, **halt the affected symbol(s)** via ops UI. Second, freeze any strategy holding the symbol — no new orders, manage open ones to flat. Third, page the on-call quant + risk manager. Fourth, do **not** auto-correct between internal book and drop-copy — start a manual reconcile in parallel with the journal as source of truth. Fifth, cross-check against DTCC overnight projections if available. Sixth, if the divergence is growing, trip the kill-switch for the whole strategy. The wrong move is to pick one source as "correct" and resume; that's how a reporting bug becomes a real position bug.

**Q43 — sample strong answer:**
> Three reasons. (1) Regulatory: SEC Rule 15c3-5 mandates *pre-trade* controls — async violates that. (2) Asymmetry: missed opportunity from inline risk is bounded; the cost of unchecked orders during a sidecar's queue lag can exceed a year of P&L (Knight 2012 = \$440M / 45 min). (3) State: if risk is async, you can't refuse-to-send when it's down — only flag after, by which time orders are on the wire. Inline + fail-CLOSED is the only design where "risk service unhealthy" deterministically means "no new orders leave the building." 1–3 µs is a rounding error against the protected downside.

**Q44 — sample strong answer:**
> Gating checklist: (a) Parity CI green — last 5 days replay bit-exact, latency p99 within budget. (b) Shadow-trade canary for at least one full session, comparing PnL vs production with statistical tolerance. (c) Research backtest reproducible via replay; KS-test on shadow PnL matches backtest. (d) Stress overlay sign-off from risk team — new strategy's worst-case stressed PnL within firm budget. (e) Hash-pinned model artifact; researcher↔prod binary version identical. (f) Risk manager + ops sign-off on configured limits. (g) Deploy during a low-volatility window with humans at the desk. No green CI → no deploy. No exceptions.

**Q45 — sample strong answer:**
> "Nope — and not because of perf. `std::unordered_map`'s iteration order is implementation-defined, which means we can't guarantee bit-exact replay (v2 ①). The Parity CI gate would fail, and even if we somehow bypassed it, we'd lose deterministic reproducibility of any incident involving that map. Use a flat array, an intrusive RB-tree (which we already have), or a closed-addressing hash with a fixed seed *and* a deterministic probing order. If you genuinely think we need faster lookups, profile first — I bet the existing RB-tree isn't the bottleneck." Bonus: refer them to writeup.md §6 ① for the parity-CI rationale.

### Section 6 — Numerical / Latency Math

**Q46.** ~150 µs. In glass fiber, light travels ~200,000 km/s, so 30 km = 30 / 200,000 s = 0.00015 s = **150 µs one-way**. (Some sources estimate ~5 ns/m → 30 km = 150,000 ns = 150 µs.) This is *huge* compared to a 12 µs software path — which is exactly why colocation matters.

**Q47.** **7 µs.** That's an eternity in HFT. If both firms see the price update at t=0, the competitor's order arrives at the exchange at t=5 µs; yours arrives at t=12 µs. They get to trade against the old book; you arrive at a market that's already moved.

**Q48.** Median round-trip ≈ 12 µs (your software, tick-in to order-out) + 50–200 µs (exchange match + ack) + 12 µs (ack travels back through your system, simplified) ≈ **~75–225 µs median round-trip**. The variance is dominated by exchange-side, which is outside your control.

**Q49.** 0.6 + 1.2 + 0.5 + 0.3 + 0.4 = **3.0 µs**. The README headline is 3.5 µs — the difference (~0.5 µs) accounts for cross-component overhead (data movement between sub-components, branch costs, the position-book single-writer commit). Matches within the budget tolerance.

**Q50.** 300,000 ticks × 5 µs = 1,500,000 µs = **1.5 seconds** of sidecar CPU time per stock per day. Trivial — a single sidecar core can comfortably handle tens of busy symbols. This is the engineering virtue of the design: heavy compute is amortized off the hot path.

</details>

---

## 🎯 How to interpret your score

| Score | Where you are | What to do next |
|---|---|---|
| **45–50** | Ready for an HFT system-design interview. You understand both the *what* and the *why*. | Practice §5 scenario questions out loud with a friend. Move to advanced reading (Cartea/Jaimungal textbook, Easley papers). |
| **35–44** | Solid foundation, but specific gaps. Cross-reference the questions you missed with their source files. | Re-read `failure_modes.md` if §3 was rough; re-read `writeup.md` §6 if §4 was rough. |
| **25–34** | You've got the big picture but not the details. | Re-read `BEGINNER_GUIDE.md` end-to-end. Then retry the quiz in 48 hours. |
| **<25** | The system is still abstract. | Start with `BEGINNER_GUIDE.md`. Don't worry about the v2 upgrades yet — get the v1 five-box pipeline solid first. |

---

<div align="center">

*"If you can't replay it, you can't trade it."*

[← Back to README](README.md) · [Beginner's Guide →](BEGINNER_GUIDE.md)

</div>
