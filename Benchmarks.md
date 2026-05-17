## Test System
* 15-inch Macbook Air M2, 2023 (my personal laptop)
* `rust-parallel` uses 8 parallel jobs by default on this machine
* MacOS 26.4.1

## Test Setup
* Run `echo` on 1000 strings `1` to `1000`
* Benchmarks run using [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 
* Link to [benchmark script](https://github.com/aaronriekenberg/rust-parallel/blob/main/scripts/benchmark.sh)

## Summary
* rust-parallel is 9.31 times faster than GNU parallel
* rust-parallel is 2.02 times faster than xargs with 8 processes.  Note that this use of xargs does not prevent [output interleaving](https://github.com/aaronriekenberg/rust-parallel/wiki/Output-Interleaving).

## Versions
```
$ rust-parallel -V
rust-parallel 1.23.0

$ parallel -V
GNU parallel 20260422
```

## Results
```
Benchmark 1: seq 1 1000 | rust-parallel echo
  Time (mean ± σ):     243.4 ms ±   2.2 ms    [User: 656.9 ms, System: 907.9 ms]
  Range (min … max):   240.1 ms … 248.1 ms    12 runs

Benchmark 2: seq 1 1000 | xargs -P8 -L1 echo
  Time (mean ± σ):     492.8 ms ±   3.7 ms    [User: 499.9 ms, System: 895.0 ms]
  Range (min … max):   486.5 ms … 500.7 ms    10 runs

Benchmark 3: seq 1 1000 | parallel echo
  Time (mean ± σ):      2.266 s ±  0.008 s    [User: 3.166 s, System: 3.889 s]
  Range (min … max):    2.253 s …  2.276 s    10 runs

Summary
  seq 1 1000 | rust-parallel echo ran
    2.02 ± 0.02 times faster than seq 1 1000 | xargs -P8 -L1 echo
    9.31 ± 0.09 times faster than seq 1 1000 | parallel echo
```