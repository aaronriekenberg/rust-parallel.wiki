## Test System
* 15-inch Macbook Air M2, 2023 (my personal laptop)
* `rust-parallel` uses 8 parallel jobs by default on this machine
* MacOS 26.2

## Test Setup
* Run `echo` on 1000 strings `1` to `1000`
* Benchmarks run using [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 
* Link to [benchmark script](https://github.com/aaronriekenberg/rust-parallel/blob/main/scripts/benchmark.sh)

## Summary
* rust-parallel is 10.10 times faster than GNU parallel
* rust-parallel is 2.09 times faster than xargs with 8 processes.  Note that this use of xargs does not prevent [output interleaving](https://github.com/aaronriekenberg/rust-parallel/wiki/Output-Interleaving).

## Versions
```
$ rust-parallel -V
rust-parallel 1.21.0

$ parallel -V
GNU parallel 20251222
```

## Results
```
Benchmark 1: seq 1 1000 | rust-parallel echo
  Time (mean ± σ):     215.7 ms ±   1.4 ms    [User: 587.8 ms, System: 805.1 ms]
  Range (min … max):   212.7 ms … 217.5 ms    13 runs

Benchmark 2: seq 1 1000 | xargs -P8 -L1 echo
  Time (mean ± σ):     451.2 ms ±   5.9 ms    [User: 441.4 ms, System: 794.3 ms]
  Range (min … max):   442.7 ms … 458.5 ms    10 runs

Benchmark 3: seq 1 1000 | parallel echo
  Time (mean ± σ):      2.178 s ±  0.022 s    [User: 3.027 s, System: 3.642 s]
  Range (min … max):    2.156 s …  2.225 s    10 runs

Summary
  seq 1 1000 | rust-parallel echo ran
    2.09 ± 0.03 times faster than seq 1 1000 | xargs -P8 -L1 echo
   10.10 ± 0.12 times faster than seq 1 1000 | parallel echo
```