# 🎓 Beginner's Guide to HFT Architecture
### A plain-English tour of the trading system in this repo — built for freshmen, curious newcomers, and anyone who's never read an exchange protocol manual.

> **Who this is for:** If you've heard "Wall Street" and "algorithms" and "milliseconds matter," but words like *VPIN*, *kernel bypass*, *drop-copy*, or *15c3-5* make your eyes glaze over — start here.
>
> **What you'll get:** By the end, you'll be able to look at the architecture diagram in this repo and understand what every box does, *why* it exists, and what happens when things go wrong. You won't be a quant — but you'll be able to read the room.
>
> **Time to read:** ~25 minutes, slowly. ~15 minutes if you skim the analogies.

---

## 📖 Table of Contents

1. [What is HFT? (the 30-second pitch)](#1-what-is-hft-the-30-second-pitch)
2. [Why microseconds matter — a thought experiment](#2-why-microseconds-matter--a-thought-experiment)
3. [The big picture: the five-box pipeline](#3-the-big-picture-the-five-box-pipeline)
4. [Box 1: The Data Feed — drinking from the firehose](#4-box-1-the-data-feed--drinking-from-the-firehose)
5. [Box 2: The Signal Engine — the brain](#5-box-2-the-signal-engine--the-brain)
6. [Box 3: The Risk Engine — the bouncer](#6-box-3-the-risk-engine--the-bouncer)
7. [Box 4: The Execution Engine — the post office](#7-box-4-the-execution-engine--the-post-office)
8. [Box 5: The Venue API — the actual exchange](#8-box-5-the-venue-api--the-actual-exchange)
9. [The journal & the three eyes (firm-survival stuff)](#9-the-journal--the-three-eyes-firm-survival-stuff)
10. [The three v2 upgrades (the cool stuff)](#10-the-three-v2-upgrades-the-cool-stuff)
11. [Failure modes — when things go wrong](#11-failure-modes--when-things-go-wrong)
12. [Glossary (cheat sheet for interviews)](#12-glossary-cheat-sheet-for-interviews)
13. [Where to go next](#13-where-to-go-next)

---

## 1. What is HFT? (the 30-second pitch)

**High-Frequency Trading (HFT)** is the use of computers to buy and sell stocks (and other assets) very, very fast — sometimes thousands of times per second, on price differences smaller than a penny. The firms that do this well make money the way a vending machine does: tiny margins, enormous volume, every transaction automated.

Three things make HFT different from "normal" trading:

1. **Speed.** The fastest firms measure time in **microseconds** (millionths of a second). A human blink takes ~100,000 microseconds. The system in this repo decides whether to send an order in about **12 microseconds**.
2. **Volume.** A single HFT firm might send millions of orders per day across dozens of stocks.
3. **Automation.** No human is in the loop on individual trades. Humans set policy, the machine executes.

> 📌 **Analogy.** Imagine an auction at a fish market. A *normal investor* walks up, looks at the prices, and buys 5 lbs of cod. An *HFT firm* watches every auction at every fish market simultaneously, notices that cod is $0.001/lb cheaper at one market than another, and instantly buys at the cheap market and sells at the expensive one. By the time a human notices, the difference is gone. They do this 100,000 times a day across 8,000 fish.

---

## 2. Why microseconds matter — a thought experiment

Why does *speed* matter so much? Two reasons:

**Reason 1: First in line gets the trade.** When a price changes on the exchange, every HFT firm sees it at roughly the same time. The first one to *react* and send an order is the one that gets to trade at the old price. Being 1 microsecond faster than the next firm literally means you make the trade and they don't.

**Reason 2: Stale prices are dangerous.** If your data is 1 millisecond old, the market has already moved. You might quote a price that's no longer reasonable — and a faster trader will instantly hit it. This is called **adverse selection**, and we'll come back to it.

> 📌 **How much is 1 microsecond?**
> - Light travels about **300 meters** in 1 microsecond.
> - A modern CPU executes about **3,000 instructions** in 1 microsecond.
> - The distance from New York City to the NASDAQ data center in Carteret, NJ is about 50 km — about **170 microseconds** at the speed of light, *just one-way*.
> - This is why HFT firms put their servers physically inside the exchange's building. It's called **colocation**. They're literally renting space in the same room as the exchange computer.

---

## 3. The big picture: the five-box pipeline

Almost every automated trading system is some version of this pipeline:

```
   What's happening      What should I do      Is it allowed       Send the order      It arrives
   in the market?    →   about it?         →   to do that?     →   to the exchange  →  at the venue

   ┌──────────┐         ┌──────────┐          ┌──────────┐         ┌──────────┐        ┌──────────┐
   │   DATA   │   ───▶  │  SIGNAL  │   ───▶   │   RISK   │  ───▶   │   EXEC   │  ───▶  │  VENUE   │
   │   FEED   │         │  ENGINE  │          │  ENGINE  │         │  ENGINE  │        │   API    │
   └──────────┘         └──────────┘          └──────────┘         └──────────┘        └──────────┘
```

Think of it like a kitchen in a busy restaurant:

| Box | Restaurant analogy | What it actually does |
|---|---|---|
| **Data Feed** | The waiter shouting orders from tables | Receives real-time market data: every quote, every trade, every change to the order book, from every exchange |
| **Signal Engine** | The head chef deciding what to cook | Looks at the data and decides "do I want to buy or sell? How much?" |
| **Risk Engine** | The kitchen manager checking food safety | Says yes or no — "you can't put 10× the salt in that dish" |
| **Execution Engine** | The line cooks plating and packaging | Decides how to actually send the order: which venue, how to slice it up, what format |
| **Venue API** | The delivery driver to the customer | Hands the order to the exchange (or broker) over the network |

Each box does one job. The boxes pass work down the line. The whole pipeline runs in about **12 microseconds**.

> 📌 **Why split it into boxes?** Same reason restaurants don't have one person do everything: each role is specialized. The signal team writes the alpha. The risk team writes the limits. The execution team writes the order routing. Splitting cleanly means each team can change their box without breaking the others.

---

## 4. Box 1: The Data Feed — drinking from the firehose

**Job:** Get every event from every exchange, as fast as possible, in a clean format.

### What's an "event"?

Three kinds of events come from an exchange:

1. **Quote update:** *"There's a new bid for AAPL at \$182.43 for 200 shares."*
2. **Trade print:** *"100 shares of AAPL just traded at \$182.44."*
3. **Order book change:** *"The order at level 3 of the AAPL book was cancelled."*

A busy stock like AAPL might generate **millions of these events per day**. Across all US stocks, the rate during market hours is comfortably **hundreds of thousands of events per second**.

### The components

| Component | What it does | Analogy |
|---|---|---|
| **Exchange feeds** (ITCH, Pillar, PITCH, SIP) | The raw data streams from each exchange. Each exchange has its own format — like each country having its own language | Reading the news in five languages simultaneously |
| **NIC kernel-bypass** | A special network card that delivers packets directly to your program, skipping the operating system | A VIP express lane that skips airport security |
| **Sequencer / Gap Detector** | Catches lost packets and arranges them in order | A mail sorter making sure no envelope is missing |
| **Book Builder** | Reconstructs the live "order book" — who wants to buy / sell at what price | Building a giant scoreboard from a stream of one-line updates |

### Why kernel bypass?

Normally, when a network packet arrives at your computer, the operating system handles it. It takes ~5-10 microseconds. In HFT, that's *forever* — you literally cannot afford to wait for the OS. So you use special hardware (Solarflare NICs) and software (OpenOnload) that delivers packets directly to your program in <1 microsecond.

> 📌 **Analogy.** Normally when a package arrives, the building doorman signs for it, sorts it, and delivers it to your apartment — takes 10 minutes. Kernel bypass is like having a private delivery slot that drops the package directly through your window. Faster, but you're responsible for handling it yourself.

### The A/B line trick

Exchanges send the same data on **two parallel channels** (A and B) over different physical paths. If one drops a packet, the other usually has it. The "sequencer" picks whichever copy arrives first, falls back to the other if there's a gap, and only escalates if *both* are missing. This is a basic redundancy pattern.

---

## 5. Box 2: The Signal Engine — the brain

**Job:** Look at the data and decide: do I want to buy, sell, or do nothing? How much?

This is where the *intellectual property* of the firm lives. The math here is what makes one HFT firm more profitable than another.

### What's a "signal"?

A signal is a number — usually between -1 and +1 — that says **how much you want to buy or sell something right now**.

- **+1** = strong buy
- **-1** = strong sell
- **0** = no opinion

The signal is computed from **features** — pieces of information about the current market state.

### Some real microstructure features (don't worry, you don't have to memorize them)

| Feature | What it measures | Plain English |
|---|---|---|
| **Order Flow Imbalance (OFI)** | Net buying vs selling pressure in the order book | "Is the herd leaning toward buy or sell?" |
| **Queue Imbalance (QI)** | Size of orders at bid vs ask | "More people lined up to buy at \$182.40 than sell at \$182.45?" |
| **Micro-price** | A more accurate "true" price than the mid-point | "Where is the price *really* right now?" |
| **VPIN** | Probability that the trades happening now are from someone with inside information | "Is this normal flow, or is someone who knows something hammering us?" |
| **Spread** | Distance between best bid and best ask | "How wide is the wholesale-vs-retail margin right now?" |
| **Queue age** | How long the front of the order book has been sitting there | "Has this order been quietly waiting for 10 seconds, or just got there?" |

A modern signal engine combines dozens of these features. Each feature is updated incrementally as new ticks arrive — you never recompute from scratch.

### Combiner: from many features to one decision

The **combiner** takes all the features and produces a single decision: target position size and **urgency** (how badly do I want this trade *right now*).

If the strategy already holds 100 shares and the combiner says "I want to hold 150," the system needs to **buy 50 more shares**. That's what gets passed downstream.

> 📌 **Why "urgency"?** Some signals decay fast (a 100-millisecond opportunity). Others are slow (a 30-minute drift). The execution engine needs to know — if it's urgent, send a market order; if it's not, work it slowly using TWAP/VWAP so you don't move the price against yourself.

---

## 6. Box 3: The Risk Engine — the bouncer

**Job:** Veto any order that's too big, too dangerous, or against the rules.

The risk engine is the **most important box in the system**. Get it wrong, and you can blow up the firm.

### Why it exists

Imagine the signal engine has a bug. It accidentally outputs "buy 100,000,000 shares of AAPL." Without a risk engine, the execution engine would faithfully send that order. Within seconds, the firm is bankrupt.

In 2012, **Knight Capital** lost \$440 million in 45 minutes because a deploy went wrong and old code started sending bogus orders. They couldn't stop it fast enough. The firm — once a giant of the industry — was effectively dead by the end of the day.

The risk engine is what stops this from happening.

### The layers

| Layer | What it checks | Example reject |
|---|---|---|
| **Fat-finger check** | Is the price or quantity wildly outside normal? | "Buy 50,000 shares at \$2,000/share" → REJECTED (intended \$200) |
| **Max notional** | Is this single order too big in dollars? | "\$50M order" when limit is \$1M → REJECTED |
| **Max position** | Will this push our total position past the limit? | Already long 10,000 shares, limit is 12,000, order is 5,000 → REJECTED |
| **Restricted list** | Are we allowed to trade this stock at all? | Stock is restricted for compliance reasons → REJECTED |
| **Self-trade prevention** | Are we about to trade with ourselves? | Strategy A is selling, Strategy B is buying, same stock, same price → REJECTED |
| **Drawdown** | Are we already down too much money today? | Down \$5M today, daily limit is \$2M → all new orders REJECTED |

These checks are **regulatory mandates** in the US: **SEC Rule 15c3-5** requires that every order pass pre-trade risk checks before it can reach the exchange. You can't skip them, you can't shortcut them, you can't run them "asynchronously."

### Fail-CLOSED — the most important principle

If the risk engine **crashes or doesn't respond in 100 microseconds**, the execution engine **rejects every new order by default**. This is called **failing CLOSED**.

The alternative, **failing OPEN** ("if risk is down, just send orders anyway so we don't miss opportunities"), is exactly what killed Knight Capital. **You never fail open on risk.**

> 📌 **Analogy.** The kitchen bouncer is on a smoke break. Does the kitchen keep serving food unchecked? No — the kitchen *stops*. Better to lose a few orders than to send something dangerous.

---

## 7. Box 4: The Execution Engine — the post office

**Job:** Take the approved order and figure out *how* to actually send it.

### Why this is harder than it sounds

Suppose the signal says "buy 10,000 shares of AAPL right now." The execution engine has to decide:

- **Which exchange?** AAPL trades on NASDAQ, NYSE, CBOE, IEX, MEMX, and more. They have different prices, different fees, different speed.
- **One order or many?** A single order for 10,000 shares would crash the price up. Better to send 100 orders of 100 shares each, spread out.
- **Limit or market?** A market order trades immediately at any price. A limit order trades only at a price you set.
- **What format?** Each exchange speaks a different protocol (OUCH for NASDAQ, BOE for CBOE, FIX for most others).

### The components

| Component | What it does | Analogy |
|---|---|---|
| **Child Order Scheduler** | Splits a big parent order into smaller child orders over time (TWAP, VWAP, POV, IS) | Carrying 50 boxes upstairs one at a time instead of all at once |
| **Smart Order Router (SOR)** | Picks which exchange to send each child to | Choosing which post office has the shortest line right now |
| **Order Encoder** | Translates the order into the exchange's binary format | Translating English into Mandarin, Japanese, and Korean for different destinations |
| **Ack Reconciler** | Tracks "did this order get filled?" by matching outgoing orders with returning confirmations | The waiter checking that every plate that left the kitchen actually reached a table |

### The TWAP/VWAP/POV alphabet

These are common ways to split a big order:

- **TWAP** (Time-Weighted Average Price): spread the order evenly over time. If you want to buy 10,000 over 1 hour, buy ~167 shares per minute.
- **VWAP** (Volume-Weighted Average Price): buy more when the market is busy, less when it's quiet — to match what would have happened naturally.
- **POV** (Percentage of Volume): always buy a fixed percentage of whatever's trading — e.g., 10% of every minute's volume.
- **IS** (Implementation Shortfall): try to minimize the difference between the price when you decided to trade and the price you actually paid.

> 📌 **Why split orders?** A 10,000-share order hitting the market all at once will push the price up against you. The market will see "huge buyer!" and prices will jump. Splitting hides your intent.

---

## 8. Box 5: The Venue API — the actual exchange

**Job:** Get the order across the wire to the actual exchange, and get acknowledgments back.

### Where are the exchanges?

Big secret: the major US exchanges all live in three data centers in New Jersey:

- **NY4 / NY5** (Secaucus) — most CBOE, EDGX, MEMX
- **Mahwah** — NYSE
- **Carteret** — NASDAQ

HFT firms rent rack space *in those same buildings* (called **colocation** or "colo"). Your server is connected to the exchange's server by a few meters of fiber optic cable.

> 📌 **Why?** Because every meter of distance is ~5 nanoseconds of latency. Being in the same room is the only way to compete at the µs level.

### The drop-copy feed

Here's a beautiful piece of paranoia: every exchange sends you a **separate stream** of all your own activity. This is the **drop-copy feed**. It comes over a different TCP connection, sometimes a different physical line.

Why? Because **your own software might be lying to you.** If there's a bug in your ack reconciler, you might think you have 100 shares when you actually have 1,000. The drop-copy gives you an independent second opinion straight from the exchange.

### The Three Eyes Principle

Real HFT firms maintain **three independent records of every position**:

1. 🟢 **Internal book** — what your own software thinks you hold (built from your acks)
2. 🟢 **Drop-copy feed** — what the exchange tells you, independently, that you hold
3. 🟢 **DTCC clearing report** — the next-day settlement file from the central clearinghouse

If any two of these disagree, you **halt that symbol immediately** and reconcile by hand. You **never** auto-correct between them — that's how you turn a small reporting error into a real position error.

> 📌 **Why three eyes?** Because in HFT, the firm-killing risk isn't "I lost a trade." It's "I think I have 100 shares but I actually have 100,000 and the market just moved against me." Triple-checking your position is the cheapest insurance there is.

---

## 9. The journal & the three eyes (firm-survival stuff)

Two cross-cutting concerns that wrap around the whole system:

### The Journal

Every event the system sees or produces is **written to a journal** — a special log file optimized for super-fast appending. Think of it as a flight recorder for your trading system.

The journal is **append-only** and **single-writer** (only one process writes to it, in order). It runs at **sub-microsecond** speed using memory-mapped files (Aeron, Chronicle Queue, or LMAX-style designs).

Why bother? Three reasons:

1. **Crash recovery.** If anything crashes, the journal is the source of truth. You replay from the last checkpoint and resume.
2. **Debugging.** When something weird happens at 10:34:17 EST, you can rewind the system and see *exactly* what it saw.
3. **Replay & determinism** (this is the v2 upgrade — see next section).

> 📌 **Rule.** *Never trade without journaling first.* If the journal can't write, the system stops sending orders. Better to miss a trade than to have one that you can't reconstruct.

### Clocks (the unglamorous critical thing)

In HFT, **time itself is a shared resource that must be trusted**. The system uses **PTP (Precision Time Protocol, IEEE-1588)** synchronized to **GPS-disciplined oscillators**. Every server's clock is accurate to within **a few hundred nanoseconds**.

Why does this matter? Because all your microstructure features depend on the **relative timing** of events. If your clock is wrong by even 1 microsecond, the order in which you think things happened can be wrong — and your signal is corrupted.

**Rule:** if PTP drift exceeds ~1 µs, **all microstructure strategies auto-disable**. You can't trust signals built on untrusted time.

---

## 10. The three v2 upgrades (the cool stuff)

The system in this repo isn't just the basic five-box pipeline. It has three **Jane Street-grade upgrades** that take it from "student project" to "production deployable." Let's walk through each in plain English.

### ① Deterministic Replay & Parity CI

**The problem.** Suppose something weird happens in production at 2:47 PM. The signal misfired, you lost \$50,000, and the team needs to figure out why. In a typical system, you have logs and maybe a database — but no way to *exactly reproduce* what the system saw.

**The solution.** Make the system **deterministic** — meaning the same inputs, in the same order, always produce the same outputs. Then store every input in the journal. Now you can **replay** any moment of trading offline, on your laptop, and watch the bug happen step by step.

**Even better:** every time someone changes the code, the system **automatically replays the last 5 days of trading** and checks that the new code produces the **byte-for-byte identical** outputs. If even one bit differs, the build is rejected and the developer has to explain why.

> 📌 **Why this is huge.** It means you can deploy code on a Monday morning without sweating. "It works in production" stops being a coin flip. This is the foundation that makes everything else safe.

**The rule:** *"If you can't replay it, you can't trade it."*

### ② Portfolio Factor-Risk

**The problem.** The basic risk engine answers "is this single order legal?" It does *not* answer "is this order *wise* given everything else I'm doing?"

Example: you're long short-volatility positions in 50 different names. Each one looks fine on its own. But if there's a sudden volatility spike (like August 5, 2024, when the Japanese yen unwound and global markets gapped), **all 50 positions lose money at the same time**, because they're really one bet on volatility.

**The solution.** Build a **portfolio risk model** that thinks of every position in terms of underlying *factors* — sector, momentum, size, volatility, beta, etc. Before approving any order, compute "how much more risk does this add to my portfolio overall?" If it's too much, reject — even if the order itself is small.

Add a **stress overlay**: pre-compute what your portfolio would lose in canonical bad scenarios (2008, 2010 Flash Crash, March 2020, August 2024). Reject any order that would breach your stress limit.

Add **liquidity-adjusted sizing**: don't let yourself build a position you can't unwind in a reasonable amount of time.

> 📌 **Why this matters.** Scalar limits ("max 100,000 shares of any one name") protect against one bad order. Factor risk protects against *correlated* positions that look fine individually but together are one giant bet. This is what saves you in a crisis.

### ③ The Toxicity Sidecar (adversarial defense)

**The problem.** When you quote a price in the market, you're saying "I'll buy at this price." Sometimes someone hits your quote because they want to sell at that price. Great — you make the spread.

But sometimes they hit it because **they know something you don't** — news is about to break, an earnings leak, a big institutional seller. They take your shares, the price moves against you, and you lose. This is **adverse selection**, and it's the slow poison that kills market-making strategies.

**The solution.** Build a separate process (a "**sidecar**") that constantly watches the market for signs of "toxic flow" — patterns that suggest informed trading is happening *right now*. Three signals:

- **VPIN** — measures the probability that recent trades are from someone with private information
- **Hawkes burst detector** — flags clustering of aggressive trades on one side (a leading indicator)
- **OFI decay** — tracks how order-flow imbalance is changing

When any of these flag "toxic," the sidecar writes a single byte to shared memory: `regime = TOXIC`. The execution engine reads this byte (which takes 1 nanosecond) and **changes its behavior**: widens the spread, shrinks the quote size, routes to IEX (which has a built-in 350µs speed bump that protects against toxic flow), or stops quoting entirely.

> 📌 **The fail-safe trick.** If the toxicity sidecar dies, the system **assumes "toxic"** by default. That way, you might miss some opportunities (cost = a few cents of spread), but you'll never be picked off blindly (cost = potentially huge).

**The rule (Jane Street paraphrased):** *"Measure your edge in basis points after adverse selection, not before."*

---

## 11. Failure modes — when things go wrong

Real systems are mostly the *failure handling*. The happy path is easy; what makes a system trustworthy is what happens when something breaks. A few classic scenarios:

### "Did my order fill?" (the ambiguous ack)

You sent an order. You did *not* receive an acknowledgment. Did the exchange get it? Did it fill?

**Wrong answer:** Resend it. (Risk: now you might double-fill.)
**Right answer:** Mark the order **AMBIGUOUS**, freeze further activity on that symbol, query the order status, and **reconcile against the drop-copy** before doing anything else.

### "The risk engine is unresponsive"

**Wrong answer:** Send orders anyway "to not miss opportunities."
**Right answer:** Reject *every* new order at the gateway. **Fail closed.** This is the Knight Capital lesson, written in \$440M of red ink.

### "The clock drifted by 2 microseconds"

**Wrong answer:** Keep trading.
**Right answer:** Auto-disable all microstructure strategies. Without trusted time, your signals are meaningless.

### "The toxicity sidecar process crashed"

**Wrong answer:** Assume everything's fine and quote normally.
**Right answer:** Assume "toxic" and quote defensively. The cost of being wrong toward "fine" is unbounded; the cost of being wrong toward "toxic" is bounded.

### "Position book says I'm long 100 shares but drop-copy says 1,000"

**Wrong answer:** Pick one and keep trading.
**Right answer:** **Halt that symbol immediately.** Manually reconcile with a human in the loop. Resume only when both sources agree.

> 📌 **Pattern.** Notice that every "right answer" is **more conservative** than the obvious instinct. In HFT, the asymmetry between missed-opportunity cost (small) and uncontrolled-risk cost (catastrophic) means the default behavior on failure is always "stop, then check," never "keep going, hope for the best."

---

## 12. Glossary (cheat sheet for interviews)

| Term | Plain English |
|---|---|
| **ADV** | Average Daily Volume — how many shares of this stock trade in a typical day |
| **Adverse selection** | Getting picked off by someone who knows something you don't |
| **Aeron / Chronicle Queue** | Two popular single-writer journals used in HFT |
| **Alpha** | A predictive signal — math that suggests "this stock is about to go up" |
| **Ask** | The lowest price someone is willing to sell at |
| **Backtest** | Running a strategy against historical data to see how it would have done |
| **Bid** | The highest price someone is willing to buy at |
| **BOE** | CBOE's binary order-entry protocol |
| **Colocation (colo)** | Renting space in the same building as the exchange to minimize latency |
| **Drop-copy** | An independent stream of your own activity from the exchange (your "second eye") |
| **DTCC** | Depository Trust & Clearing Corporation — handles US securities settlement |
| **FIX** | A widely-used (but slow) text-based protocol for order entry |
| **15c3-5** | The SEC rule requiring pre-trade risk controls. Inline. Mandatory. |
| **FPGA** | Field-Programmable Gate Array — custom hardware for ultra-low-latency processing |
| **GBDT** | Gradient-Boosted Decision Tree — a popular ML model used in alpha generation |
| **Hawkes process** | A math model for "self-exciting" event clustering (used in toxicity detection) |
| **HFT** | High-Frequency Trading |
| **IEX** | An exchange with a built-in 350µs speed bump that protects against toxic flow |
| **ITCH** | NASDAQ's market-data protocol |
| **Journal** | Append-only log that records every event for replay/recovery |
| **Kernel bypass** | Special networking that skips the OS, getting packets directly to your program |
| **Kill-switch** | A hardware + software way to instantly halt all trading |
| **LULD** | Limit-Up / Limit-Down — circuit breakers that halt stocks moving too fast |
| **Market data** | The stream of quotes, trades, and book updates from exchanges |
| **Mid-price** | The midpoint between best bid and best ask |
| **Multicast** | One-to-many network delivery (how exchanges send market data) |
| **NIC** | Network Interface Card — the hardware that connects your server to the network |
| **OFI** | Order Flow Imbalance — measures net buying vs selling pressure |
| **OUCH** | NASDAQ's binary order-entry protocol (much faster than FIX) |
| **Parity CI** | Continuous Integration that gates every code change on bit-exact replay match |
| **POV** | Percentage of Volume — execution strategy that trades as % of market volume |
| **PTP** | Precision Time Protocol — keeps clocks synced to sub-microsecond |
| **QI** | Queue Imbalance — order book asymmetry between bid and ask |
| **Risk engine** | The system that checks every order is allowed before it leaves the building |
| **Sequencer** | The component that catches lost packets and orders them |
| **Sidecar** | A helper process running alongside the main system on a separate core |
| **SIP** | Securities Information Processor — the official consolidated quote feed |
| **SOR** | Smart Order Router — decides which exchange to send each order to |
| **Spread** | Distance between best bid and best ask |
| **Tick** | A single market data update |
| **Toxicity** | The degree to which incoming trades are from informed (and dangerous) counterparties |
| **TWAP** | Time-Weighted Average Price — spread an order evenly over time |
| **VaR** | Value-at-Risk — "how much can I lose in a bad scenario?" |
| **Venue** | An exchange or other trading destination |
| **VPIN** | Volume-Synchronized Probability of Informed Trading — toxicity metric |
| **VWAP** | Volume-Weighted Average Price — execution strategy matching natural volume |

---

## 13. Where to go next

If this guide made you want to learn more, here's a sensible reading order:

### Read in this repo (in order)
1. **[`architecture_diagram.svg`](architecture_diagram.svg)** — now you can actually read the diagram!
2. **[`writeup.md`](writeup.md)** — the interview-grade defense of the design
3. **[`failure_modes.md`](failure_modes.md)** — every component, every way it can break

### Free public resources
- **"The Flash Crash"** — CFTC/SEC joint report (2010). The defining case study of cascading HFT failure. *Free PDF, ~100 pages, very readable.*
- **"Algorithmic and High-Frequency Trading"** — Cartea, Jaimungal, Penalva. The textbook. Math-heavy but the gold standard.
- **Jane Street Tech Talks (YouTube)** — search "Jane Street OCaml" or "Jane Street trading systems." Several hours of public lectures from senior engineers.
- **IEX's "Investors Exchange" documentary** ("The Hummingbird Project", or for non-fiction, Michael Lewis's *Flash Boys*). Controversial but engaging primer.
- **The CME / NASDAQ developer docs** — read an actual ITCH spec. It's surprisingly short and clear.

### Concepts to learn next (in order of accessibility)
1. **Order book mechanics** — how quotes/trades update the visible book in real time
2. **Limit orders vs market orders** — the two primary order types and their tradeoffs
3. **Market making vs taking** — why some firms post quotes (makers) and others hit them (takers)
4. **Reg NMS** — the US rules that govern routing between exchanges (Order Protection Rule, etc.)
5. **Microstructure features** — once you understand books, the features in this repo will click
6. **Adverse selection & toxicity** — the deepest concept; once you get this, you understand market-making
7. **Factor models & portfolio risk** — the move from "is this order ok?" to "is this *portfolio* ok?"

### Interview prep specifically
- Be able to **draw the five-box diagram** from memory
- Be able to **explain fail-CLOSED** without hesitation
- Memorize the **Three Eyes principle** (internal book / drop-copy / DTCC)
- Have an opinion on **why binary protocols beat FIX** on hot paths
- Be ready to discuss **at least one historical incident** (Knight 2012 is the classic)
- Practice **stating tradeoffs** as "X buys Y at the cost of Z" — no vague gestures

---

## A final word

The system in this repo is dense, but every box and every line exists for a reason. The reasons are usually **one of these four**:

1. **Latency** — every microsecond matters
2. **Correctness** — the system must produce the orders we intended
3. **Survival** — failure modes must not be catastrophic
4. **Auditability** — we must be able to explain what we did and why, after the fact

When you read about a design choice and wonder "why?", ask yourself which of those four it serves. Usually it's obvious. Sometimes it's all four.

Good luck. Welcome to the field.

---

<div align="center">

*"If you can't replay it, you can't trade it."*

[← Back to README](README.md)

</div>
