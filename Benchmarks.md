## Test System
* 15-inch Macbook Air M2, 2023 (my personal laptop)
* `rust-parallel` uses 8 parallel jobs by default on this machine
* MacOS 13.5

## Test Setup
* Run `echo` on 1000 strings `1` to `1000`
* Benchmarks run using [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 
* Link to [benchmark script](https://github.com/aaronriekenberg/rust-parallel/blob/main/scripts/benchmark.sh)

## Summary
* rust-parallel is 1.43 times faster when the path cache is enabled (this is enabled by default)
* rust-parallel is 1.65 times faster than xargs with 8 processes.  Note that this use of xargs does not prevent [output interleaving](https://github.com/aaronriekenberg/rust-parallel/wiki/Output-Interleaving).
* rust-parallel is 13.41 times faster than GNU parallel

## Versions
```
$ rust-parallel -V
rust-parallel 1.8.1

$ parallel -V
GNU parallel 20230722
```

## Results
```
$ hyperfine --warmup 3 \
  'seq 1 1000 | rust-parallel echo' \
  'seq 1 1000 | rust-parallel --disable-path-cache echo' \
  'seq 1 1000 | xargs -P8 -L1 echo' \
  'seq 1 1000 | parallel echo'

Benchmark 1: seq 1 1000 | rust-parallel echo
  Time (mean ± σ):     148.7 ms ±   1.4 ms    [User: 225.6 ms, System: 741.9 ms]
  Range (min … max):   147.2 ms … 152.9 ms    20 runs

Benchmark 2: seq 1 1000 | rust-parallel --disable-path-cache echo
  Time (mean ± σ):     212.0 ms ±   0.8 ms    [User: 254.5 ms, System: 992.3 ms]
  Range (min … max):   211.1 ms … 213.4 ms    14 runs

Benchmark 3: seq 1 1000 | xargs -P8 -L1 echo
  Time (mean ± σ):     245.1 ms ±   1.4 ms    [User: 146.1 ms, System: 545.8 ms]
  Range (min … max):   242.4 ms … 246.8 ms    12 runs

Benchmark 4: seq 1 1000 | parallel echo
  Time (mean ± σ):      1.993 s ±  0.010 s    [User: 2.445 s, System: 3.597 s]
  Range (min … max):    1.975 s …  2.004 s    10 runs

Summary
  seq 1 1000 | rust-parallel echo ran
    1.43 ± 0.01 times faster than seq 1 1000 | rust-parallel --disable-path-cache echo
    1.65 ± 0.02 times faster than seq 1 1000 | xargs -P8 -L1 echo
   13.41 ± 0.14 times faster than seq 1 1000 | parallel echo
```
