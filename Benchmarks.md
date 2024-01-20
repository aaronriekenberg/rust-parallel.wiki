## Test System
* 15-inch Macbook Air M2, 2023 (my personal laptop)
* `rust-parallel` uses 8 parallel jobs by default on this machine
* MacOS 14.2.1

## Test Setup
* Run `echo` on 1000 strings `1` to `1000`
* Benchmarks run using [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 
* Link to [benchmark script](https://github.com/aaronriekenberg/rust-parallel/blob/main/scripts/benchmark.sh)

## Summary
* rust-parallel is 1.36 times faster when the path cache is enabled (this is enabled by default)
* rust-parallel is 2.10 times faster than xargs with 8 processes.  Note that this use of xargs does not prevent [output interleaving](https://github.com/aaronriekenberg/rust-parallel/wiki/Output-Interleaving).
* rust-parallel is 11.92 times faster than GNU parallel

## Versions
```
$ rust-parallel -V
rust-parallel 1.13.1

$ parallel -V
GNU parallel 20231222
```

## Results
```
Benchmark 1: seq 1 1000 | rust-parallel echo
  Time (mean ± σ):     164.4 ms ±   2.7 ms    [User: 215.6 ms, System: 588.5 ms]
  Range (min … max):   161.6 ms … 173.5 ms    18 runs

Benchmark 2: seq 1 1000 | rust-parallel --disable-path-cache echo
  Time (mean ± σ):     224.4 ms ±   1.6 ms    [User: 258.4 ms, System: 855.6 ms]
  Range (min … max):   222.8 ms … 228.7 ms    13 runs

Benchmark 3: seq 1 1000 | xargs -P8 -L1 echo
  Time (mean ± σ):     344.7 ms ±   1.7 ms    [User: 153.2 ms, System: 512.5 ms]
  Range (min … max):   342.6 ms … 347.7 ms    10 runs

Benchmark 4: seq 1 1000 | parallel echo
  Time (mean ± σ):      1.960 s ±  0.007 s    [User: 2.539 s, System: 3.433 s]
  Range (min … max):    1.952 s …  1.975 s    10 runs

Summary
  seq 1 1000 | rust-parallel echo ran
    1.36 ± 0.02 times faster than seq 1 1000 | rust-parallel --disable-path-cache echo
    2.10 ± 0.04 times faster than seq 1 1000 | xargs -P8 -L1 echo
   11.92 ± 0.20 times faster than seq 1 1000 | parallel echo
```