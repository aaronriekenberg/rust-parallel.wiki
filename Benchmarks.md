## Test System
* 2017 MacBook Pro
* 2.8 GHz Quad-Core Intel Core i7
   * 4 physical cores: `hw.physicalcpu: 4`
   * 2 threads per core, 8 total: `hw.logicalcpu: 8`
   * Note that on this machine `num_cpus::get()` returns 8 so `rust-parallel` uses 8 parallel jobs by default.
* 16GB RAM
* MacOS 13.1

## TLDR

* `rust-parallel` is more than an order of magnitude faster than GNU Parallel in tests below (~16 times faster)
* `rust-parallel` is about 35-40% faster than command line `xargs` with 8 processes.

## 1000 invocations of `md5 -s`

### rust-parallel 0.413 seconds real time elapsed (~36% faster than xargs -P8, ~16x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.2.6

$ time head -1000 /usr/share/dict/words | rust-parallel md5 -s

rust-parallel md5 -s  0.76s user 1.81s system 621% cpu 0.413 total
```

### xargs with 8 processes 0.674 real time elapsed

```
$ time head -1000 /usr/share/dict/words | xargs -P8 -n1 md5 -s

xargs -P8 -n1 md5 -s  0.57s user 1.45s system 299% cpu 0.674 total
```

### [GNU Parallel](https://www.gnu.org/software/parallel/) 6.674 seconds real time elapsed

```
$ parallel -V
GNU parallel 20230122

$ time head -1000 /usr/share/dict/words | parallel md5 -s

parallel md5 -s  4.93s user 8.48s system 200% cpu 6.674 total
```

## 10,000 invocations of `md5 -s`

### rust-parallel 4.060 seconds real time elapsed (~39% faster than xargs -P8, ~16x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.2.6

$ time head -10000 /usr/share/dict/words | rust-parallel md5 -s

rust-parallel md5 -s  7.50s user 17.91s system 625% cpu 4.060 total
```

### xargs with 8 processes 6.693 seconds real time elapsed

```
$ time head -10000 /usr/share/dict/words | xargs -P8 -n1 md5 -s

xargs -P8 -n1 md5 -s  5.63s user 14.39s system 299% cpu 6.693 total
```

### [GNU Parallel](https://www.gnu.org/software/parallel/) 66.99 seconds real time elapsed

```
$ parallel -V
GNU parallel 20230122

$ time head -10000 /usr/share/dict/words | parallel md5 -s

parallel md5 -s  46.68s user 84.73s system 196% cpu 1:06.99 total
```