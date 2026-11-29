# TickForge — Project Proposal

Nov 7, 2026 · Adithya · updated Nov 29, 2026

## Summary

TickForge is a two-machine, fault-tolerant exchange and low-latency trading engine in C++20, built end to end and measured on real hardware by June 2027.

An exchange machine replays a real NASDAQ trading day as ITCH 5.0 market data over UDP multicast. A trading machine receives it, maintains full-depth order books, decides, and sends orders back over TCP. Every stage is timestamped, tuned and documented, from the NIC and the kernel scheduler (QuantumShift) up to sequencing, replication and crash recovery.

## Why this project

The goal is a quant SDE offer in the June 2027 campus placement season at NITK Surathkal. CP gets me shortlisted; this project gets me selected.

- **It mirrors the job.** Feed handlers, order books, order gateways, matching engines and latency tuning are core HFT infrastructure.
- **It covers all four interview areas:** low latency, OS, networking and system design, in one system.
- **It ties my profile together.** QuantumShift (kernel scheduling) and the Arista internship (networking) become parts of one trading-systems story.
- **It answers "Design a stock exchange"** with something I built, broke and fixed.
- **Evidence beats claims.** Every optimization comes with before/after latency data measured on real hardware, never simulated.
- **Every component is a deep-dive topic** I can defend for 20–30 minutes in an interview.

CP stays first: weekly Codeforces contests and daily practice continue throughout.

## Goals and success criteria

The project is done when every criterion below is met and backed by a reproducible measurement in `docs/results/`.

| Area | Success criterion |
| --- | --- |
| Correctness | Over a full NASDAQ ITCH sample day, the fast L3 book agrees with a simple reference book after every message, and no book invariant is ever violated |
| Determinism | Replaying a full day produces byte-identical exchange output |
| Latency | p50, p99, p99.9 and max wire-to-wire tick-to-trade reported from HdrHistogram |
| Tuning | Each optimization has its own before/after chart, one variable changed at a time |
| QuantumShift | Default scheduler vs. QuantumShift vs. `isolcpus` compared, idle and under load |
| Recovery | A process killed mid-session recovers from snapshot + journal with no lost state |
| Failover | Killing the primary promotes the standby with no duplicate fills |
| Networking | Gap recovery works under injected packet loss; socket vs. AF\_XDP compared |
| Robustness | Every protocol decoder survives continuous fuzzing with no crashes or sanitizer errors; CI is green on every commit to `main` |
| Simulation | The exchange passes deterministic simulation runs with injected crashes, drops and reordering; any failure replays exactly from its seed |
| Strategy | Queue position is tracked for every resting order, and the strategy's fill model is checked against the real day |
| Reproducibility | One script regenerates every chart in `docs/results/` from raw data, with the hardware and kernel settings recorded |
| Write-up | README, 15–20 ADRs, a short write-up per milestone, a final blog post and a 3–5 minute demo video |

## System architecture

Two Linux machines on a direct Ethernet cable: the exchange sequences, matches and publishes; the trader receives, decides and sends orders back. See [Hardware plan](#hardware-plan) for which machine does what.

```mermaid
flowchart TB
    subgraph EX["Exchange machine"]
        GW["Order gateway<br/>SoupBinTCP / OUCH<br/>token bucket, backpressure"]
        RISK["Pre-trade risk"]
        SEQ["Sequencer<br/>global order + write-ahead journal<br/>snapshots"]
        ME["Matching engines<br/>sharded by symbol"]
        HS["Hot standby"]
        MD["Market data publisher<br/>ITCH 5.0 in MoldUDP64"]
        AUX["Retransmit server<br/>Snapshot server<br/>Drop copy"]
        GW --> RISK --> SEQ
        SEQ --> ME
        SEQ -.->|same journaled stream| HS
        ME --> MD
        MD --- AUX
    end

    subgraph TR["Trader machine"]
        FH["Feed handler<br/>socket + AF_XDP<br/>A/B arbitration, gap recovery"]
        BOOK["L3 order book"]
        STRAT["Strategy"]
        OC["Order client"]
        FH -->|SPSC ring| BOOK -->|SPSC ring| STRAT -->|SPSC ring| OC
        QS["QuantumShift (sched_ext)<br/>pinned, isolated cores"]
        QS -.-> FH
        QS -.-> BOOK
        QS -.-> STRAT
        QS -.-> OC
    end

    MD ==>|"UDP multicast, A/B feeds"| FH
    OC ==>|"TCP orders"| GW
    AUX -.->|"retransmit / snapshot"| FH
```

The sequencer is the single source of order: everything after it (matching shards, the hot standby, market data) consumes the same journaled stream. Until a second machine is available, both sides run on the E590, with the exchange in a network namespace over a veth pair, and those results are labeled same-host.

## Components

Twenty-one components across four groups; each gets its own ADR before it is built.

### A. Exchange

1. **Order gateway**: TCP server with a SoupBinTCP/OUCH-style binary protocol (login, heartbeats, sequence numbers, session recovery), per-client token-bucket rate limiting, bounded queues with an explicit reject/throttle policy.
2. **Pre-trade risk**: position limits, max order size, price collars, open-order value checks, inside a tight hot-path latency budget.
3. **Sequencer**: single point of total ordering; every event gets a global sequence number and is journaled before processing. Makes the exchange an event-sourced, deterministic state machine.
4. **Matching engine**: price-time priority; limit, market, IOC, cancel/replace, partial fills; deterministic; sharded by symbol with hot-symbol analysis.
5. **Persistence and recovery**: write-ahead journal + periodic book snapshots; recovery = latest snapshot + journal replay; batched `fsync` with a measured durability/latency tradeoff.
6. **Replication and failover**: hot standby consuming the same sequenced stream; heartbeat failure detection; promotion; split-brain prevention; consistency over availability.
7. **Market data**: ITCH 5.0 in MoldUDP64 over UDP multicast; A/B feeds; retransmission server; snapshot server for late joiners.
8. **Drop copy**: independent trade-confirmation stream for reconciliation.

### B. Trading client

9. **Feed handler**: socket path (`SO_BUSY_POLL`, tuned buffers) and AF\_XDP path, benchmarked against each other; A/B arbitration; gap recovery; zero-copy, branch-light ITCH parsing with no heap allocation.
10. **L3 order book**: full depth per order for every symbol; flat array indexed by price tick with pooled nodes, benchmarked against `std::map`. Verified by differential testing: a deliberately simple `std::map` reference book processes the same messages, and the two must agree after every message. Invariants are checked continuously: executes and cancels refer to live orders, quantities never go negative, and the book is never crossed outside auctions.
11. **Strategy**: market making that knows its queue position. The L3 book tracks how much size sits ahead of each of our resting orders, and the strategy estimates fill probability from it. Book-imbalance signals sit on top. The trading logic stays simple; the queue model is what makes it realistic.
12. **Order client**: pre-encoded binary messages, `TCP_NODELAY`, session and sequence management.
13. **Lock-free pipeline**: SPSC rings between pinned threads, acquire/release ordering, cache-line padding, Disruptor-style stage handoff.

### C. OS layer

14. **QuantumShift integration**: a sched\_ext policy built around the pipeline's threads; compared with CFS/EEVDF and `isolcpus`, idle and under load, on p99 and p99.9.
15. **Core and memory isolation**: `isolcpus`, `nohz_full`, `rcu_nocbs`, IRQ affinity off trading cores, C-states and turbo off, `mlock`, huge pages, everything preallocated.
16. **NIC tuning**: interrupt coalescing (`ethtool -C`), RSS queue pinning, ring sizes, `SO_TIMESTAMPING` hardware timestamps where the NIC supports them.
17. **Kernel observability**: eBPF/`bpftrace` probes along NIC → softirq → socket → user space; `perf` and flame graphs for hotspots, cache misses, branch misses.

### D. Observability and testing

18. **Latency measurement**: `rdtsc` at every stage boundary; HdrHistogram p50/p99/p99.9/p99.99/max; wire-to-wire tick-to-trade across the two machines.
19. **Async binary logger**: hot path writes compact structs to a ring; a background thread formats and writes.
20. **Dashboards**: Prometheus + Grafana for throughput, latency, queue depth, gaps, retransmits, risk rejects.
21. **Testing**: unit tests; deterministic full-day replay with byte comparison; fault injection (packet drops, process kills, delays, slow consumer); failover tests. Deterministic simulation testing: the whole exchange runs in a simulated world driven by one seed (simulated clock, network and disk), with crashes and faults injected, so every failure reproduces exactly. libFuzzer and sanitizers on every protocol decoder (ITCH, MoldUDP64, SoupBinTCP, OUCH). GitHub Actions CI builds and tests every push, and tracks benchmark results over time.

## Tech stack and repo

C++20 everywhere on the hot path, Linux 6.12+ for sched\_ext, Python only for analysis.

| Layer | Tools |
| --- | --- |
| Language | C++20; Python for analysis and plots |
| Build and test | CMake, GoogleTest, Google Benchmark, libFuzzer, ASan/UBSan/TSan, GitHub Actions |
| Kernel | Linux 6.12+ (sched\_ext), libbpf, bpftrace, perf |
| Networking | POSIX sockets, UDP multicast, AF\_XDP (libxdp) |
| Observability | HdrHistogram, Prometheus, Grafana |
| Data | NASDAQ TotalView-ITCH 5.0 sample files |
| Hardware | Trader: desktop or mini-PC with an Intel NIC; exchange: E590; direct Ethernet cable (see Hardware plan) |

```
tickforge/
├── common/          # protocol structs (ITCH, MoldUDP64, OUCH), SPSC ring, timing, logger
├── exchange/
│   ├── gateway/     # TCP sessions, rate limiter, backpressure
│   ├── risk/
│   ├── sequencer/   # sequencing + journal + snapshots
│   ├── matching/    # matching engine (shardable)
│   ├── replication/ # hot standby, heartbeats, failover
│   └── marketdata/  # A/B publisher, retransmit, snapshot server, drop copy
├── client/
│   ├── feed/        # socket + AF_XDP receive, arbitration, gap recovery, parser
│   ├── book/        # L3 order book
│   ├── strategy/
│   └── orders/      # order gateway client
├── scheduler/       # QuantumShift sched_ext policy for the pipeline
├── tools/           # ITCH replayer, fault injector, eBPF scripts
├── bench/           # microbenchmarks + end-to-end latency harness
├── tests/           # unit, replay, differential, fuzz, simulation, failover
├── analysis/        # notebooks, histogram plots
├── dashboards/      # Grafana configs
├── scripts/         # reproduce.sh: regenerate every result from raw data
├── .github/         # CI workflows (build, tests, sanitizers, fuzzing, benchmarks)
└── docs/
    ├── adr/         # one design note per decision
    └── results/     # experiments with before/after charts
```

## Hardware plan

The E590 is the only Linux machine today, and most of the project runs fine on it. The parser, book, SPSC rings, tuning experiments and QuantumShift depend on the CPU and memory far more than the network card. It has an invariant TSC and hardware performance counters, so `rdtsc` timings and `perf stat` counts are real. Until a second machine arrives, both sides run on the E590, and those results are labelled same-host.

**E590 limits and how to handle them**

| Limit | Handling |
| --- | --- |
| 4 cores | Disable SMT (hyperthreads share L1/L2 and corrupt measurements); one core for housekeeping, the rest pinned to pipeline stages |
| Laptop power management | Benchmark on AC power, turbo off, C-states limited, fixed frequency; record these settings with every result |
| Likely Realtek NIC (check with `lspci`) | No hardware timestamps and only generic XDP; label socket/AF\_XDP results as such. No PCIe slot, and USB NICs add jitter, so the NIC can't be upgraded |

**Second machine:** a used desktop or mini-PC with an Intel NIC: an i210 for hardware timestamps, or an X520/X710 for native AF\_XDP. It becomes the **trader**, so tick-to-trade and receive-path numbers come from the better NIC. The E590 becomes the **exchange**, which mainly needs CPU and a disk for the journal.

## Experiments

Nine experiments, each published in `docs/results/` with method, raw data and a before/after chart. Change one variable at a time; report percentiles, never only averages.

| # | Experiment | Compare | Key metric |
| --- | --- | --- | --- |
| 1 | Order book layout | Flat array vs. `std::map` | ns per update, cache misses |
| 2 | Receive path | Blocking socket vs. busy-poll vs. AF\_XDP | p99 receive latency |
| 3 | Tuning steps | Each of isolation, IRQ affinity, huge pages, C-states, coalescing | p99 / p99.9 delta per step |
| 4 | Scheduler | CFS/EEVDF vs. QuantumShift vs. `isolcpus`, idle and loaded | p99.9 tick-to-trade |
| 5 | Durability | `fsync` per event vs. batched | Latency vs. events at risk |
| 6 | Recovery | Snapshot frequency | Recovery time |
| 7 | Failover | Kill primary mid-session | Failover time, duplicate fills (must be 0) |
| 8 | Packet loss | Injected drop rates | Gap recovery time, book correctness |
| 9 | Queue position | Simple fill model vs. queue-position model, on the real day | Fill-prediction error, adverse selection |

Every result records the CPU, kernel, NIC, SMT/turbo/C-state settings and git commit, and `scripts/reproduce.sh` regenerates it.

Honesty rules: label same-host (namespace/veth) runs as such, not wire-to-wire; if QuantumShift does not beat `isolcpus`, report it and explain why.

## Learning foundations

Learn each topic just before the part that needs it, not all upfront.

| Topic | What to learn | Read | Used for |
| --- | --- | --- | --- |
| Market structure | Order types, book, price-time matching, L1/L2/L3, tick-to-trade | Larry Harris, *Trading and Exchanges* (order and market-structure chapters); NASDAQ ITCH 5.0, MoldUDP64, SoupBinTCP, OUCH specs | Parser, book, matching |
| C++ for low latency | Move semantics, RAII, `constexpr`, no virtuals on hot path, pools, `std::atomic` and the memory model | Anthony Williams, *C++ Concurrency in Action*; CppCon: Carl Cook, "When a Microsecond Is an Eternity" | Everything on the hot path |
| Architecture and memory | Caches, false sharing, prefetch, TLB, huge pages, branch prediction, invariant TSC | Ulrich Drepper, "What Every Programmer Should Know About Memory"; CS:APP | Book layout, padding, benchmarks |
| OS internals | CFS/EEVDF, preemption, IRQs, softirqs, `nohz_full`, VM, page faults, affinity | OSTEP; Michael Kerrisk, *The Linux Programming Interface*; kernel docs on sched\_ext and isolation | Isolation, QuantumShift |
| Networking | TCP internals, Nagle/delayed ACK, UDP multicast and IGMP, Linux receive path (NAPI, softirq), RSS, coalescing, XDP | W. Richard Stevens, *Unix Network Programming, Vol. 1*; kernel AF\_XDP docs | Feed, gateway, NIC tuning |
| Performance method | Benchmark design, percentiles, HdrHistogram, `perf`, flame graphs, eBPF | Brendan Gregg, *Systems Performance* and *BPF Performance Tools* | Latency lab, experiments |
| Lock-free design | SPSC/MPSC rings, spinning vs. blocking, ABA, seqlock, Disruptor | Martin Fowler, "The LMAX Architecture"; Disruptor paper; Martin Thompson on mechanical sympathy | Pipeline, snapshots |
| Distributed systems | Event sourcing, state machine replication, WAL, snapshots, partitioning, failover, CAP, backpressure, token bucket | Martin Kleppmann, *Designing Data-Intensive Applications* (replication, partitioning, logs) | Sequencer, recovery, gateway |
| Market microstructure | Queue position, fill probability, adverse selection | Moallemi and Yuan, "A Model for Queue Position Valuation in a Limit Order Book"; Harris (as above) | Strategy, experiment 9 |
| Testing | Differential testing, property-based tests, fuzzing, deterministic simulation | Will Wilson, "Testing Distributed Systems w/ Deterministic Simulation" (Strange Loop 2014); TigerBeetle's VOPR; libFuzzer docs | Book verification, decoders, exchange |

## Timeline

The late-November-to-January holidays cover the first three phases; the semester carries system design and polish, with CP running the whole way.

```mermaid
gantt
    title TickForge roadmap · Nov 2026 to June 2027
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section Build
    Foundation :p1, 2026-11-23, 2026-12-31
    Network loop :p2, 2026-12-15, 2027-01-31
    Tuning and OS :p3, 2027-01-15, 2027-02-28
    System design :p4, 2027-02-15, 2027-04-30
    Ship :p5, 2027-05-01, 2027-05-31
    section Goal
    Placements :milestone, 2027-06-01, 0d
```

Each phase ends with its experiments published and its ADRs written, so the project is presentable at every checkpoint.

## Risks and mitigations

The biggest risk is breadth without depth; every mitigation below protects depth and honesty.

| Risk | Mitigation |
| --- | --- |
| Scope outruns time and CP slips | Keep weekly contests non-negotiable; finish each milestone fully before starting the next |
| Order-book projects are common | Differentiate with real protocols, measured numbers, QuantumShift, networking depth and the write-up |
| QuantumShift gain is small once cores are isolated | Test under shared-core load too; report honestly if `isolcpus` wins, and explain why |
| Onboard NIC may be Realtek with weak native XDP and no HW timestamps | Check with `lspci` first; label E590 results accordingly; move the trader to the second machine with an Intel NIC (see Hardware plan) |
| Every change goes straight to `main` | CI must pass before pushing; a failing build or test is fixed before the next commit |
| Laptop numbers look slow next to production | Present the method and the deltas, never absolute competitiveness |
| Same-host runs mislabeled as wire-to-wire | Label namespace/veth results clearly; get a second machine for true wire-to-wire |
| Interviewers probe the weakest part | Only put on the resume what is built, measured and defensible |

## Deliverables, resume and interviews

**Deliverables**

- Open-source repo with a README: architecture diagram, results charts, reproduction steps
- 15–20 ADRs in `docs/adr/`
- A short write-up after each milestone, then a long-form blog post with the full story and numbers
- `scripts/reproduce.sh`: clone, run, get the same charts
- A 3–5 minute demo: live trading, killing the primary and watching failover, latency dashboards

**Resume entry** (numbers filled in only after measuring)

**TickForge: Fault-Tolerant Low-Latency Exchange & Trading Engine** (C++20, Linux, eBPF, AF\_XDP)

- Designed a sequencer-based, event-sourced exchange (write-ahead journal, snapshot recovery, symbol-sharded matching, hot-standby failover) with ITCH 5.0/MoldUDP64 A/B multicast market data, gap recovery and a rate-limited, risk-checked TCP order gateway.
- Built a trading client with an AF\_XDP feed handler, L3 order book and lock-free pipelines, reaching **Y µs** p99 wire-to-wire tick-to-trade via core/IRQ isolation, busy-polling and huge pages.
- Integrated QuantumShift (custom sched\_ext scheduler) and analyzed tail latency against CFS/EEVDF and `isolcpus`; verified deterministic replay of a full NASDAQ day and failover with no state loss.

**Interview coverage**

| Interview area | Where the project covers it |
| --- | --- |
| C++ and low latency | Parser, order book, SPSC rings, memory layout |
| OS | QuantumShift, isolation, interrupts, memory locking |
| Networking | Multicast, TCP tuning, NIC, AF\_XDP, gap recovery |
| System design | Sequencer, sharding, replication, recovery, rate limiting, pub/sub |
| Debugging and performance | eBPF, perf, histograms, experiment method |
| "Design a stock exchange" | The whole system |

## ADR template and progress

Write one ADR before building each component; tick items off as they ship.

```markdown
# ADR-NNN: <decision>

## Context
Problem and constraints (latency budget, throughput, failure tolerance).

## Options
1. ...
2. ...
3. ...

## Decision
What I chose and why.

## Result
What I measured afterwards, and whether the reasoning held.
```

**Foundation (late Nov–Dec)**

- [ ] Check NIC with `lspci`; install Linux 6.12+ on the E590
- [ ] CMake skeleton + GitHub Actions CI (build, tests, sanitizers)
- [ ] ITCH 5.0 parser + benchmark harness + fuzz target
- [ ] Reference book + invariant checker
- [ ] L3 order book, differentially verified against the reference over a full sample day
- [ ] Matching engine (price-time, all order types)
- [ ] SPSC rings + pinned-thread pipeline
- [ ] Milestone write-up

**Network loop (Dec–Jan)**

- [ ] MoldUDP64 multicast publisher + feed handler
- [ ] Gap detection + retransmission server
- [ ] SoupBinTCP/OUCH-style order entry, end-to-end loop
- [ ] `rdtsc` instrumentation + HdrHistogram reports
- [ ] Queue-position tracking + strategy fill model (experiment 9)
- [ ] Fuzz targets for MoldUDP64, SoupBinTCP, OUCH
- [ ] Milestone write-up

**Tuning and OS (Jan–Feb)**

- [ ] Core/IRQ/memory isolation experiments
- [ ] NIC and socket tuning experiments
- [ ] eBPF packet-path tracing
- [ ] QuantumShift policy + scheduler comparison
- [ ] Second machine with an Intel NIC; move the trader onto it
- [ ] AF\_XDP receive path
- [ ] Milestone write-up

**System design (Feb–Apr)**

- [ ] Sequencer + write-ahead journal
- [ ] Snapshots + crash recovery
- [ ] Gateway: rate limiting, risk checks, backpressure
- [ ] Symbol sharding
- [ ] Hot standby + failover
- [ ] A/B feeds, snapshot server, drop copy
- [ ] Async logger + Grafana dashboards
- [ ] Deterministic replay + fault-injection suite
- [ ] Deterministic simulation harness (seeded clock, network, disk)
- [ ] Milestone write-up

**Ship (May)**

- [ ] README with charts
- [ ] `scripts/reproduce.sh` regenerates every result
- [ ] All ADRs written up
- [ ] Blog post
- [ ] Demo video
- [ ] Resume numbers filled from measured results
