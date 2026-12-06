# GC Comparison: G1 vs ZGC
Comparison of throughput between G1 and ZGC collectors. Higher scores (ops/s) are better.

| Benchmark | G1 Score | ZGC Score | Ratio (ZGC/G1) | Winner | Improvement |
|---|---|---|---|---|---|
| allocateLargeObjects (listSize:1000) | 31971.396 ops/s | 32282.927 ops/s | 1.010x | **ZGC** | +0.974% |
| allocateLargeObjects (listSize:10000) | 31764.203 ops/s | 28582.883 ops/s | 0.900x | **G1** | +11.130% |
| allocateShortLived (listSize:1000) | 166588.877 ops/s | 194761.248 ops/s | 1.169x | **ZGC** | +16.911% |
| allocateShortLived (listSize:10000) | 17201.165 ops/s | 18571.108 ops/s | 1.080x | **ZGC** | +7.964% |

## Summary
Overall, **ZGC** performed better in this suite, winning 3 out of 4 tests.

### Key Differences
- **G1 GC**: Traditional generational collector, balanced throughput and latency. Default in most JDKs.
- **ZGC**: Low-latency scalable collector, designed for sub-millisecond pauses even with large heaps.

## Benchmarks Description

### `allocateShortLived` (Throughput)
Allocates many short-lived `String` objects to a `List`. This benchmark tests how efficiently the GC handles high allocation rates of small objects. High throughput here means the GC can keep up with rapid allocations without excessive stalling.

### `allocateLargeObjects` (Throughput)
Allocates 1MB byte arrays repeatedly. This benchmark tests how the GC handles large object allocations (Humongous objects in G1). G1 might struggle more with these as they require contiguous regions.
