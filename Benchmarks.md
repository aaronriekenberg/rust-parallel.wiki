## Test System
* 15-inch Macbook Air M2, 2023 (my personal laptop)
* `rust-parallel` uses 8 parallel jobs by default on this machine
* MacOS 13.4.1

## Test Setup
* Run `echo` on 1000 strings `1` to `1000`
* Benchmarks run using [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 
* Link to [benchmark script](https://github.com/aaronriekenberg/rust-parallel/blob/main/scripts/benchmark.sh)

## Summary
* rust-parallel is 1.42 times faster when the path cache is enabled (this is enabled by default)
* rust-parallel is 1.65 times faster than xargs with 8 processes
* rust-parallel is 13.40 times faster than GNU parallel

## Versions
```
$ rust-parallel -V
rust-parallel 1.4.3

$ parallel -V
GNU parallel 20230622
```

## Results
```
$ hyperfine --warmup 3 \
  'seq 1 1000 | rust-parallel echo' \
  'seq 1 1000 | rust-parallel --disable-path-cache echo' \
  'seq 1 1000 | xargs -P8 -L1 echo' \
  'seq 1 1000 | parallel echo'

Benchmark 1: seq 1 1000 | rust-parallel echo
  Time (mean ± σ):     149.5 ms ±   1.0 ms    [User: 226.3 ms, System: 743.7 ms]
  Range (min … max):   148.2 ms … 152.3 ms    19 runs

Benchmark 2: seq 1 1000 | rust-parallel --disable-path-cache echo
  Time (mean ± σ):     212.3 ms ±   1.9 ms    [User: 255.2 ms, System: 991.9 ms]
  Range (min … max):   209.4 ms … 216.8 ms    13 runs

Benchmark 3: seq 1 1000 | xargs -P8 -L1 echo
  Time (mean ± σ):     246.1 ms ±   1.2 ms    [User: 146.9 ms, System: 549.3 ms]
  Range (min … max):   244.5 ms … 248.1 ms    12 runs

Benchmark 4: seq 1 1000 | parallel echo
  Time (mean ± σ):      2.003 s ±  0.012 s    [User: 2.458 s, System: 3.606 s]
  Range (min … max):    1.985 s …  2.028 s    10 runs

Summary
  seq 1 1000 | rust-parallel echo ran
    1.42 ± 0.02 times faster than seq 1 1000 | rust-parallel --disable-path-cache echo
    1.65 ± 0.01 times faster than seq 1 1000 | xargs -P8 -L1 echo
   13.40 ± 0.12 times faster than seq 1 1000 | parallel echo
```
