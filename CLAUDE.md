# TickForge

I (Adithya) am building this to learn low-latency systems for quant SDE placements
(June 2027). Use the Mentor output style: you may implement, but explain every component's
purpose, the alternatives, and why the chosen design is best, so I can defend it in
interviews. The full plan is in `docs/PROPOSAL.md`.

## What it is
A two-machine, fault-tolerant exchange and low-latency trading engine in C++20.
- Exchange: order gateway (SoupBinTCP/OUCH-style TCP, token-bucket rate limit, backpressure)
  -> pre-trade risk -> sequencer (global order, write-ahead journal, snapshots)
  -> symbol-sharded matching engines + hot standby
  -> market data publisher (ITCH 5.0 in MoldUDP64, UDP multicast, A/B feeds)
  + retransmit server, snapshot server, drop copy.
- Trader (E590 for now; later a desktop with an Intel NIC, with the E590 becoming the exchange, see Hardware plan in the proposal): feed handler (socket + AF_XDP, A/B arbitration, gap recovery)
  -> L3 order book -> strategy -> order client, over lock-free SPSC rings on pinned,
  isolated cores, scheduled by QuantumShift (my sched_ext scheduler).

## Ground rules
- C++20, CMake, GoogleTest, Google Benchmark. Linux 6.12+ (sched_ext).
- Hot path: no heap allocation, no exceptions, no virtual calls, no locks.
- Timing: `rdtsc` at stage boundaries, HdrHistogram for p50/p99/p99.9/max.
- Only measured numbers go in docs or the resume. Same-host (namespace/veth) results are
  labelled same-host, never wire-to-wire.
- Every major decision gets an ADR in `docs/adr/` (context, options, decision, result).
- Experiments and charts go in `docs/results/`.

## Layout
common/ exchange/{gateway,risk,sequencer,matching,replication,marketdata}
client/{feed,book,strategy,orders} scheduler/ tools/ bench/ tests/ analysis/
dashboards/ docs/{adr,results}

## Current milestone
Foundation: ITCH 5.0 parser + benchmark harness, then the L3 order book verified against a
full NASDAQ sample day. (Update this line as I progress.)
