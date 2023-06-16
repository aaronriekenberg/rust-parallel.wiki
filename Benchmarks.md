## Test System
* 2017 MacBook Pro (my personal laptop)
* 2.8 GHz Quad-Core Intel Core i7
   * 4 physical cores: `hw.physicalcpu: 4`
   * 2 threads per core, 8 threads total: `hw.logicalcpu: 8`
   * `rust-parallel` uses 8 parallel jobs by default on this machine
* 16GB RAM
* MacOS 13.4

## Test Setup
* Run `md5 -s` on first 1000 words from `/usr/share/dict/words`
* Benchmarks run using [hyperfine](https://github.com/sharkdp/hyperfine) testing tool 

## rust-parallel 541.8 milliseconds (30% faster than xargs, 14x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 1.2.0

$ hyperfine --warmup 3 'head -1000 /usr/share/dict/words | rust-parallel md5 -s'
Benchmark 1: head -1000 /usr/share/dict/words | rust-parallel md5 -s
  Time (mean ± σ):     541.8 ms ±   7.3 ms    [User: 916.8 ms, System: 2300.1 ms]
  Range (min … max):   533.5 ms … 558.7 ms    10 runs
```

## xargs with 8 processes 770.1 milliseconds

```
$ hyperfine --warmup 3 'head -1000 /usr/share/dict/words | xargs -P8 -n1 md5 -s'
Benchmark 1: head -1000 /usr/share/dict/words | xargs -P8 -n1 md5 -s
  Time (mean ± σ):     770.1 ms ±  30.4 ms    [User: 604.9 ms, System: 1629.1 ms]
  Range (min … max):   746.2 ms … 847.4 ms    10 runs
```

## [GNU Parallel](https://www.gnu.org/software/parallel/) 7.797 seconds

```
$ parallel -V
GNU parallel 20230522

$ hyperfine --warmup 3 'head -1000 /usr/share/dict/words | parallel md5 -s'
Benchmark 1: head -1000 /usr/share/dict/words | parallel md5 -s
  Time (mean ± σ):      7.797 s ±  0.800 s    [User: 9.947 s, System: 13.880 s]
  Range (min … max):    7.211 s …  9.945 s    10 runs
```
