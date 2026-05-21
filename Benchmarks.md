## Test System
* 15-inch Macbook Air M2, 2023 (my personal laptop)
* `rust-parallel` uses 8 parallel jobs by default on this machine
* MacOS 26.4.1

## Test Setup
* Run 100 `echo` commands on strings `1` to `100`
* Benchmarks run using [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 
* Link to [benchmark script](https://github.com/aaronriekenberg/rust-parallel/blob/main/scripts/benchmark.sh)

## Summary
* rust-parallel is 12.15 times faster than GNU parallel
* rust-parallel is 1.78 times faster than xargs with 8 processes.  Note that this use of xargs does not prevent [output interleaving](https://github.com/aaronriekenberg/rust-parallel/wiki/Output-Interleaving).

## Versions
```
$ rust-parallel -V
rust-parallel 1.23.0

$ parallel -V
GNU parallel 20260422
```

## Results
```
Benchmark 1: seq 1 100 | rust-parallel echo
  Time (mean ± σ):      27.8 ms ±   0.4 ms    [User: 67.8 ms, System: 93.4 ms]
  Range (min … max):    27.1 ms …  29.1 ms    96 runs

Benchmark 2: seq 1 100 | xargs -P8 -L1 echo
  Time (mean ± σ):      49.7 ms ±   1.7 ms    [User: 50.8 ms, System: 89.4 ms]
  Range (min … max):    46.7 ms …  53.2 ms    55 runs

Benchmark 3: seq 1 100 | parallel echo
  Time (mean ± σ):     338.3 ms ±   1.6 ms    [User: 375.9 ms, System: 440.6 ms]
  Range (min … max):   336.1 ms … 341.8 ms    10 runs

Summary
  seq 1 100 | rust-parallel echo ran
    1.78 ± 0.07 times faster than seq 1 100 | xargs -P8 -L1 echo
   12.15 ± 0.19 times faster than seq 1 100 | parallel echo
```