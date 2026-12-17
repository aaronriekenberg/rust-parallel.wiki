## Test System
* 15-inch Macbook Air M2, 2023 (my personal laptop)
* rust-parallel uses 8 parallel jobs by default on this machine
* MacOS 26.6.1

## Test Setup
* Run 100 echo commands on strings `1` to `100`
* Benchmarks use [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 
* Link to [benchmark script](https://github.com/aaronriekenberg/rust-parallel/blob/main/scripts/benchmark.sh)

## Summary
* rust-parallel is 14.4 times faster than GNU parallel
* rust-parallel is 2 times faster than xargs with 8 processes.  Note that this use of xargs does not prevent [output interleaving](https://github.com/aaronriekenberg/rust-parallel/wiki/Output-Interleaving).

## Versions
```
$ rust-parallel -V
rust-parallel 1.25.0

$ parallel -V
GNU parallel 20261122
```

## Results
```
Benchmark 1: seq 1 100 | rust-parallel echo (96 runs)
                mean     ±       σ          min     …     max
  Wall Time     26.9 ms  ±     0.9 ms      25.4 ms  …    30.3 ms
  Memory         6.4 MiB ±     0.0 MiB      6.4 MiB …     6.4 MiB

Benchmark 2: seq 1 100 | xargs -P8 -L1 echo (51 runs)
                mean     ±       σ          min     …     max
  Wall Time     53.3 ms  ±     1.2 ms      51.2 ms  …    57.7 ms           +98.1%  (2.0x slower)
  Memory         6.4 MiB ±     0.0 MiB      6.4 MiB …     6.4 MiB            0.0%

Benchmark 3: seq 1 100 | parallel echo (10 runs)
                mean     ±       σ          min     …     max
  Wall Time    386.6 ms  ±     5.5 ms     381.9 ms  …   399.8 ms         +1336.1%  (14.4x slower)
  Memory        22.6 MiB ±     0.1 MiB     22.6 MiB …    23.0 MiB         +252.9%  (3.5x more)
```