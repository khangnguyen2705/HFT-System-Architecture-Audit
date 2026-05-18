# Failure Modes & Recovery (FMEA) — v2

> Read in interview as: *"For every box in the diagram, what kills it, how do we know, and what do we do?"*
> The non-negotiable principle: **the system must be fail-CLOSED on risk and fail-OPEN on data only when independently verified.**
>
> **v2 additions:** sections 7 (Toxicity Sidecar), 8 (Factor Risk subsystem), and 9 (Replay/Parity/Shadow plane) cover the three new upgrade surfaces. The original 1–6 are unchanged except the Risk Engine table now includes the v2 ② failure modes inline.

---

## 1. Data Feed

| Failure Mode | Detection | Recovery | Blast Radius |
|---|---|---|---|
| Sequence gap on A-line multicast | Sequencer sees `expected_seq != msg_seq` | Use B-line copy if intact; else issue retransmit request to exchange; if gap unrecoverable within N µs → **mark book stale, freeze strategy on affected symbol** | Per-symbol |
| Full feed outage (A + B down) | Heartbeat watchdog (>50 ms no msg) | Switch to SIP (consolidated tape) as degraded backup; **disable maker strategies**, allow only flat-or-reduce | Per-venue |
| Slow consumer / book builder backpressure | Ring-buffer fill % > 80 | Drop strategy compute for that tick window; never drop the journal write; alert ops | Per-strategy |
| Corrupted message (bad checksum) | Parser CRC fail | Discard message, increment counter; if rate > threshold → treat as feed outage | Per-feed |
| Stale clock (PTP drift > 1 µs) | Chrony / ptp4l offset alarm | **Immediately disable all latency-sensitive strategies** — microstructure signals are meaningless without trusted clock | Whole system |
| Wrong ref data (symbol mapping, lot size, tick size) | Pre-market validation diff vs SIP master | Block strategy start until reconciled; never trade on unreviewed ref data | Per-symbol |

---

## 2. Signal Engine

| Failure Mode | Detection | Recovery | Blast Radius |
|---|---|---|---|
| Stale features (no tick in N ms for active symbol) | Per-feature heartbeat | Mark signal as stale → combiner outputs `flat`; cancels open quotes | Per-symbol |
| NaN / Inf in feature pipeline | Assertion + sentinel check at combiner input | Drop the tick, log, increment counter; if rate > threshold, disable strategy | Per-strategy |
| Alpha model produces outlier (|z| > 6) | Online z-score on signal output | Clamp to last-known-good band; alert; investigate post-close | Per-strategy |
| Model/code version mismatch between research & prod | Hash check on model artifact at startup | Refuse to start; demand explicit ops override | Whole strategy |
| Process crash (segfault, OOM) | systemd / supervisor + journal heartbeat | Cold restart from journal replay; **all open orders cancel-on-disconnect** at exchange | Per-strategy |

---

## 3. Risk Engine  ← THE box you must not get wrong

| Failure Mode | Detection | Recovery | Blast Radius |
|---|---|---|---|
| Risk service down / unresponsive | Inline timeout (e.g. 100 µs hard cap) | **Fail CLOSED** — execution gateway rejects all new orders by default. No "try again" | Whole system |
| Position state desync vs drop-copy | Independent reconciler compares own book vs drop-copy every N seconds | Halt new orders on affected symbol; manual reconcile; never auto-correct positions | Per-symbol |
| Pre-trade limit breach (fat-finger / max notional / max position) | Inline check before encoder | Reject order at risk box; log + alert; persistent breaches → auto-disable strategy | Per-order |
| Intraday drawdown limit hit | Live P&L tick on each fill | **Auto-flatten** mode: cancel all working orders, send liquidating orders only | Per-strategy |
| Self-trade between strategy instances | STP (self-trade prevention) flag on order + cross-strategy ID registry | Exchange cancels one side; we additionally route via STP groups | Per-firm |
| Kill-switch tripped (hardware button or ops UI) | Signal propagated via shared memory + UDP multicast (redundant) | All gateways drop to flat-only mode within 1 RTT; positions held, no new risk | Whole system |
| Locate/restricted-list violation (short sale without locate) | Pre-trade lookup vs SecLending feed | Reject order; if persistent, disable short-side of strategy | Per-symbol |

**Rule of thumb (Jane Street-style):** *the risk engine is the only component allowed to be paranoid.* Every other box is allowed to assume happy path; the risk box assumes everything is broken until proven otherwise.

### Risk Engine — v2 ② additions (Factor / Stress / Liquidity)

| Failure Mode | Detection | Recovery |
|---|---|---|
| Stale factor covariance matrix (>24h since refresh) | Timestamp check on artifact + boot-time hash | Fall back to v1 scalar limits; alert ops; never trade with stale covariance silently |
| Factor model returns NaN/Inf marginal VaR | Sentinel + assertion before reject decision | Treat as reject; log full vector for post-hoc investigation |
| Stress-scenario lookup miss (symbol added intraday w/o stress entry) | Lookup returns null | Conservative reject (no stress data = no trust); ops bridge to compute on demand |
| Liquidity-adj sizing collapses to zero (ADV feed dead) | ADV staleness alarm | Use last-known ADV with degraded confidence cap; if >24h stale, fall back to fixed cap |
| Covariance jumps regime (correlations spike intraday) | Online change-point detector vs prior 30-day baseline | Tighten ΔVaR threshold automatically; page risk manager; do NOT silently widen |
| Cross-strategy double-counting of exposure | Single-writer aggregator across strategy registry | All strategies report into one position book; aggregator enforces uniqueness |

---

## 4. Execution Engine

| Failure Mode | Detection | Recovery | Blast Radius |
|---|---|---|---|
| Lost FIX / OUCH session | TCP RST, missed heartbeat (~30s) | Resend from last seen `MsgSeqNum`; if exchange supports **Cancel-on-Disconnect**, rely on it for safety; reconciler verifies via drop-copy | Per-venue |
| Order ack timeout (sent but no ack in T ms) | Per-`cl_ord_id` timer | Mark order **AMBIGUOUS**, do NOT resend (would double); query order status via FIX `OrderStatusRequest`; reconcile with drop-copy before any further action on that symbol | Per-order |
| Duplicate `cl_ord_id` (we sent twice) | Encoder asserts strict monotonic | Refuse to send; alert; this should be a P0 because it indicates state corruption | Per-order |
| Venue rejects order (price-band, LULD, halted) | FIX `8=...35=8...39=8` reject | Strategy receives reject, updates state, decides whether to re-quote; never blind retry | Per-order |
| Latency spike on one venue | Per-venue p99 monitor | SOR re-weights away from that venue; if persistent, mark venue degraded | Per-venue |
| Exchange-side cancel-on-disconnect not honored / not enabled | Pre-market test + drop-copy reconciler | **Hot standby gateway** takes over session; firm-wide flatten policy runs from secondary | Per-venue |

---

## 5. Brokerage / Venue API

| Failure Mode | Detection | Recovery | Blast Radius |
|---|---|---|---|
| Exchange matching engine outage (e.g. NASDAQ halt) | Heartbeat + venue status feed | SOR routes away; if all venues for symbol down → strategy disables on symbol | Per-venue |
| Market-wide halt (LULD Level 3 / circuit breaker) | Reg-NMS halt feed | All strategies disable new orders; positions held; resume only after explicit ops re-enable | Whole market |
| Drop-copy feed delayed / stale | Drop-copy seq vs wall-clock | Switch reconciler to query-on-demand mode; investigate; never trade blind without recon | Whole system |
| Cross-connect / colo network partition | Link-state + BGP monitoring | Failover to redundant cross-connect (every venue has two); if both down, the gateway is offline by definition | Per-venue |
| Clock skew between our colo and exchange | PTP offset > threshold | Recalibrate; disable timestamp-sensitive checks until within tolerance | Per-venue |

---

## 6. Cross-Cutting / Whole-System

| Failure Mode | Detection | Recovery |
|---|---|---|
| Power loss in colo cage | UPS alarm | UPS holds ~10 min; firm-wide flatten initiated automatically; failover to secondary DC for control plane only (positions are at the exchange, not at us) |
| Bad config push (limits set wrong) | Pre-push schema validation + canary on one strategy for N minutes | Auto-rollback if canary trips alert; config service keeps signed history |
| Bad model push | Shadow-trade for 1 session before going live; compare predicted vs realized | Promote only if KS-test vs research matches within tolerance |
| Insider risk (rogue param change) | Two-person approval on prod config changes; full audit log in journal | All param changes journaled with operator ID and signature |
| Journal disk full / write latency spike | Disk-free monitor; write-latency p99 alarm | Rotate to secondary journal; if both saturated, **freeze new orders** — we never trade without a journal write |

---

## 7. The "Three Independent Eyes" Principle

A safe HFT firm never trusts one source of truth on positions. We keep **three** and reconcile continuously:

1. **Our internal book** — updated from our own acks.
2. **Drop-copy feed** — independent stream from the exchange, different TCP session, different process.
3. **End-of-day clearing report** — DTCC / NSCC settlement file, T+1.

Any disagreement between (1) and (2) intraday → halt the affected symbol and reconcile manually. Disagreement between (1)+(2) and (3) overnight → P0 incident.

This is the single most important slide in any HFT system-design interview. Memorize it.

---

## 7. Toxicity Sidecar  ·  v2 ③

The sidecar runs on an isolated core, reads the same feed tap as the book builder, and publishes one byte of `regime ∈ {clean, toxic, halt}` to shared memory. The hot path reads that byte; it never blocks on sidecar compute.

| Failure Mode | Detection | Recovery |
|---|---|---|
| **Sidecar process dead** | shared-mem regime byte timestamp > 50 ms stale | Hot path **assumes "toxic"** by default → defensive routing (widen, shrink, IEX). Fail-safe semantics: better to miss spread than be picked off. |
| **Stale regime byte** (sidecar starved but alive) | Heartbeat counter in shm; if stalled, treat as dead | Same as above — fail to "toxic" |
| **False-positive runaway** (sidecar flags everything toxic) | Counterfactual logger compares "would-have-quoted" PnL vs realized; if filter cost > realized adverse selection by threshold | Auto-relax threshold by 1σ; page on-call quant; investigate calibration drift |
| **False-negative drift** (toxic regime not detected; adverse selection rising) | Daily post-trade: realized AS cost vs predicted by sidecar; rolling Sharpe of "captured spread − AS cost" | Tighten threshold; retrain VPIN / Hawkes parameters; gate via Parity CI before deploy |
| **Hawkes process numerical blowup** (intensity → ∞ in burst) | Bounded-output assertion in sidecar | Clamp + log; emit "halt" regime conservatively until reset |
| **VPIN denominator small** (low-volume symbol) | Min-volume guard | Skip VPIN component; fall back to OFI-decay + burst only |
| **Counterfactual logger gap** (we have fills but no would-have-quoted record) | CI replay diff vs journal | Build red — we cannot ship a system that can't measure its own toxicity edge |

**Why the fail-safe is "assume toxic, not clean":** the cost of a false toxic-positive is a few missed quotes (spread capture forgone). The cost of a false toxic-negative is a string of adverse-selected fills. Asymmetry favors the conservative default.

---

## 8. Factor / Stress / Liquidity Risk Subsystem  ·  v2 ②

Already partially covered in Section 3 above as inline additions to the Risk Engine. The orthogonal cross-cutting concerns:

| Failure Mode | Detection | Recovery |
|---|---|---|
| **Overnight covariance estimation job fails** (model service crashed at 3am) | Boot-time check: covariance artifact age > 18h | Refuse to start trading; ops must manually approve fallback to scalar v1 risk |
| **Stress library hasn't been updated post-major event** (e.g., new regime emerges) | Quarterly review SLA + automated alert if no commit in 90d | Block deploy of strategies in regimes not covered by current stress scenarios |
| **Cross-asset risk attribution lies** (e.g., equity strategy unknowingly long Treasury beta) | Independent factor-decomposition service on the warm path; daily reconcile | Strategy disabled until factor exposure explained or hedged |
| **Marginal VaR computation drifts from offline backtest** | Bit-exact replay through factor risk module via v2 ① CI gate | Replay reproduces it deterministically; bisect to commit; revert |

---

## 9. Replay / Parity / Shadow Plane  ·  v2 ①

The plane is offline (replay, CI) and parallel-live (shadow). It never blocks the hot path. Its own failure modes:

| Failure Mode | Detection | Recovery |
|---|---|---|
| **Replay produces non-bit-exact output** vs production for a known journal | CI hash diff; auto-bisect to the offending commit | **Build red, deploy blocked.** This is non-negotiable. Find and remove the non-determinism (usually a `chrono::now()`, an `unordered_map`, or a `-ffast-math` flag) |
| **Hidden non-determinism leaks in** (some platform-specific code path) | Cross-platform replay run weekly (Linux + container images of past prod kernels) | Fix or quarantine the offending code; add to CI's prohibited-symbol list |
| **Journal disk full / write latency spike** | Disk-free monitor; write-latency p99 alarm | Rotate to secondary journal; if both saturated, **freeze new orders** — we never trade without a journal write |
| **Parity CI gate is bypassed by ops in an emergency** | Audit log: every deploy must reference a green CI run id | Post-incident review; the right answer is to *fix CI to be fast enough that bypass is never tempting*, not to weaken the gate |
| **Shadow-trade binary diverges from prod under live load** but parity passes on stored journals | Daily comparison of shadow-PnL vs prod-PnL with statistical tolerance | Investigate as if it were a divergence — the shadow is a live canary, and a passing CI does not absolve it |
| **Research → prod binary drift** (researcher trained against an older build) | Model artifact carries the binary version hash it was trained against | Refuse to load if mismatched; force retrain or rebuild |
| **CI takes too long, blocking deploys** | Track time-to-green; SLO of < 30 min for a full replay | Invest in CI infra; this is treated as production engineering work, not "DevOps overhead" |

**The deepest principle of this plane** (and arguably of the whole firm-survival posture): *you do not run code in production that you cannot bit-exactly reproduce offline.* Every other resilience pattern in this document depends on it.
