# Shashi

**Data engineering · ML infrastructure · Distributed systems**

I’ve spent a decade working in data engineering and analytics. I’m now focusing on how AI systems behave when data arrives late, requests compete for capacity, or part of a system fails.

## Selected projects

### [InferFlow](https://github.com/shashi11193/inferflow) · Python

**Should an inference router wait for a warm cache or pick a shorter queue?** I compared six scheduling policies in a CPU simulator using 2,000 historical requests. Predictive routing matched or beat cache-aware routing on simulated p99 latency, even when cache reuse improved.

[Experiment design](https://github.com/shashi11193/inferflow/blob/main/METHODS.md) · [Worker failure study](https://github.com/shashi11193/inferflow/tree/main/failures)

### [FeatureGuard](https://github.com/shashi11193/featureguard) · Python, DuckDB

**What could a model actually know at prediction time?** FeatureGuard tracks when each revision became available. In a replay of 308 months of US payroll data, the first and third growth estimates had opposite signs in 16 months.

[Reproduce the payroll analysis](https://github.com/shashi11193/featureguard/blob/main/REPLAY.md) · [DuckDB implementation](https://github.com/shashi11193/featureguard/blob/main/duckguard.py)

### [MarketPulse](https://github.com/shashi11193/marketpulse) · C++17, Python

**When should a market data receiver replay missing messages or request a fresh snapshot?** Across five Nasdaq symbols and 6,052 simulated recoveries, every reconstructed book matched uninterrupted playback. Adaptive routing reduced failed replay attempts, while replay first had the lowest median interruption.

[Recovery model](https://github.com/shashi11193/marketpulse/blob/main/depth/README.md) · [Results by symbol](https://github.com/shashi11193/marketpulse/blob/main/depth/multisymbol.csv)

## Current research

- **Inference scheduling** — Test whether routing decisions hold up under tighter KV memory limits and unseen workloads.
- **Data reliability** — Measure how late corrections affect point-in-time joins when a few entities dominate traffic.
- **Market data systems** — Explore how several order books recover when they share a congested channel.

I use AI-assisted development and publish the assumptions, tests and benchmark results alongside the code. Counterexamples and reproducibility reports are welcome in each project’s issue tracker.
