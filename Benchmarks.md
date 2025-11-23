## Test System
* 15-inch Macbook Air M2, 2023 (my personal laptop)
* `rust-parallel` uses 8 parallel jobs by default on this machine
* MacOS 26.1

## Test Setup
* Run `echo` on 1000 strings `1` to `1000`
* Benchmarks run using [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 
* Link to [benchmark script](https://github.com/aaronriekenberg/rust-parallel/blob/main/scripts/benchmark.sh)

## Summary
* rust-parallel is 10.07 times faster than GNU parallel
* rust-parallel is 1.8 times faster than xargs with 8 processes.  Note that this use of xargs does not prevent [output interleaving](https://github.com/aaronriekenberg/rust-parallel/wiki/Output-Interleaving).

## Versions
```
$ rust-parallel -V
rust-parallel 1.19.0

$ parallel -V
GNU parallel 20251022
```

## Results
```
Benchmark 1: seq 1 1000 | rust-parallel echo
  Time (mean ± σ):     212.9 ms ±   2.8 ms    [User: 591.7 ms, System: 771.3 ms]
  Range (min … max):   209.9 ms … 220.5 ms    14 runs

Benchmark 2: seq 1 1000 | xargs -P8 -L1 echo
  Time (mean ± σ):     383.1 ms ±  15.6 ms    [User: 425.6 ms, System: 682.1 ms]
  Range (min … max):   367.6 ms … 413.7 ms    10 runs

Benchmark 3: seq 1 1000 | parallel echo
  Time (mean ± σ):      2.144 s ±  0.013 s    [User: 3.023 s, System: 3.574 s]
  Range (min … max):    2.128 s …  2.164 s    10 runs

Summary
  seq 1 1000 | rust-parallel echo ran
    1.80 ± 0.08 times faster than seq 1 1000 | xargs -P8 -L1 echo
   10.07 ± 0.15 times faster than seq 1 1000 | parallel echo
```