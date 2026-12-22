## Test System
* 15-inch Macbook Air M2, 2023 (my personal laptop)
* rust-parallel uses 8 parallel jobs by default on this machine
* MacOS 27.2.1

## Test Setup
* Run 100 echo commands on strings `1` to `100`
* Benchmarks use [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 
* Link to [benchmark script](https://github.com/aaronriekenberg/rust-parallel/blob/main/scripts/benchmark.sh)

## Summary
* rust-parallel is 15.2 times faster than GNU parallel
* rust-parallel is 2.1 times faster than xargs with 8 processes.  Note that this use of xargs does not prevent [output interleaving](https://github.com/aaronriekenberg/rust-parallel/wiki/Output-Interleaving).

## Versions
```
$ rust-parallel -V
rust-parallel 1.25.1

$ parallel -V
GNU parallel 20261122
```

## Results
```
Benchmark 1: seq 1 100 | rust-parallel echo (95 runs)
                mean     ±       σ          min     …     max
  Wall Time     25.5 ms  ±     0.4 ms      24.6 ms  …    26.4 ms
  Memory         6.4 MiB ±     0.0 MiB      6.4 MiB …     6.4 MiB

Benchmark 2: seq 1 100 | xargs -P8 -L1 echo (51 runs)
                mean     ±       σ          min     …     max
  Wall Time     52.8 ms  ±     0.7 ms      50.8 ms  …    55.3 ms          +106.8%  (2.1x slower)
  Memory         6.4 MiB ±     0.0 MiB      6.4 MiB …     6.4 MiB           -0.1%

Benchmark 3: seq 1 100 | parallel echo (10 runs)
                mean     ±       σ          min     …     max
  Wall Time    387.5 ms  ±     1.5 ms     385.0 ms  …   389.5 ms         +1416.9%  (15.2x slower)
  Memory        22.7 MiB ±     0.1 MiB     22.6 MiB …    23.0 MiB         +253.3%  (3.5x more)
```