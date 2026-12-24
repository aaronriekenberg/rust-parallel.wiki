## Test System
* 15-inch Macbook Air M2, 2023 (my personal laptop)
* rust-parallel uses 8 parallel jobs by default on this machine
* MacOS 27.2.1

## Test Setup
* Run 100 echo commands on strings `1` to `100`
* Benchmarks use [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 
* Link to [benchmark script](https://github.com/aaronriekenberg/rust-parallel/blob/main/scripts/benchmark.sh)

## Summary
* rust-parallel is 14.8 times faster than GNU parallel
* rust-parallel is 2.0 times faster than xargs with 8 processes.  Note that this use of xargs does not prevent [output interleaving](https://github.com/aaronriekenberg/rust-parallel/wiki/Output-Interleaving).

## Versions
```
$ rust-parallel -V
rust-parallel 1.26.0

$ parallel -V
GNU parallel 20261122
```

## Results
```
Benchmark 1: seq 1 100 | rust-parallel echo (96 runs)
                mean     ±       σ          min     …     max
  Wall Time     25.8 ms  ±     0.3 ms      25.1 ms  …    26.7 ms
  Memory         6.4 MiB ±     0.0 MiB      6.4 MiB …     6.4 MiB

Benchmark 2: seq 1 100 | xargs -P8 -L1 echo (56 runs)
                mean     ±       σ          min     …     max
  Wall Time     52.6 ms  ±     2.8 ms      47.1 ms  …    68.7 ms          +104.1%  (2.0x slower)
  Memory         6.4 MiB ±     0.0 MiB      6.4 MiB …     6.4 MiB            0.0%

Benchmark 3: seq 1 100 | parallel echo (10 runs)
                mean     ±       σ          min     …     max
  Wall Time    381.4 ms  ±     1.6 ms     380.3 ms  …   385.6 ms         +1379.6%  (14.8x slower)
  Memory        22.6 MiB ±     0.0 MiB     22.5 MiB …    22.6 MiB         +252.0%  (3.5x more)
```