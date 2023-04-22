## Test System
* 2017 MacBook Pro (my personal laptop)
* 2.8 GHz Quad-Core Intel Core i7
   * 4 physical cores: `hw.physicalcpu: 4`
   * 2 threads per core, 8 threads total: `hw.logicalcpu: 8`
   * `rust-parallel` uses 8 parallel jobs by default on this machine
* 16GB RAM
* MacOS 13.3.1

## Test Setup
* Run `md5 -s` on first 1000 words from `/usr/share/dict/words`
* Benchmarks run using [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 

## rust-parallel 474.5 milliseconds (30% faster than xargs, 13x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.6.0

$ hyperfine --warmup 3 'head -1000 /usr/share/dict/words | rust-parallel md5 -s'
Benchmark 1: head -1000 /usr/share/dict/words | rust-parallel md5 -s
  Time (mean ± σ):     474.5 ms ±   6.8 ms    [User: 908.0 ms, System: 2219.8 ms]
  Range (min … max):   466.0 ms … 488.7 ms    10 runs
```

## xargs with 8 processes 670.4 milliseconds

```
$ hyperfine --warmup 3 'head -1000 /usr/share/dict/words | xargs -P8 -n1 md5 -s'
Benchmark 1: head -1000 /usr/share/dict/words | xargs -P8 -n1 md5 -s
  Time (mean ± σ):     670.4 ms ±   6.1 ms    [User: 693.8 ms, System: 1713.9 ms]
  Range (min … max):   663.4 ms … 682.0 ms    10 runs
```

## [GNU Parallel](https://www.gnu.org/software/parallel/) 6.261 seconds

```
$ parallel -V
GNU parallel 20230322

$ hyperfine --warmup 3 'head -1000 /usr/share/dict/words | parallel md5 -s'
Benchmark 1: head -1000 /usr/share/dict/words | parallel md5 -s
  Time (mean ± σ):      6.261 s ±  0.081 s    [User: 5.010 s, System: 8.566 s]
  Range (min … max):    6.132 s …  6.393 s    10 runs
```
