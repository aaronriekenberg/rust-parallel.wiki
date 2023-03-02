## Test System
* 2017 MacBook Pro (my personal laptop)
* 2.8 GHz Quad-Core Intel Core i7
   * 4 physical cores: `hw.physicalcpu: 4`
   * 2 threads per core, 8 threads total: `hw.logicalcpu: 8`
   * `rust-parallel` uses 8 parallel jobs by default on this machine
* 16GB RAM
* MacOS 13.1

## TLDR

* `rust-parallel` is more than an order of magnitude faster than GNU Parallel in tests below (~15 times faster)
* `rust-parallel` is ~40% faster than command line `xargs` with 8 processes.
* Below tests are not the most scientific/accurate (e.g. there is only 1 iteration of each test) but give a rough idea of relative performance.

## 1000 invocations of `md5 -s`

### rust-parallel 0.480 seconds real time elapsed (~39% faster than xargs -P8, ~15x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.2.8

$ time head -1000 /usr/share/dict/words | rust-parallel md5 -s

rust-parallel md5 -s  0.81s user 1.95s system 574% cpu 0.480 total
```

### xargs with 8 processes 0.797 real time elapsed

```
$ time head -1000 /usr/share/dict/words | xargs -P8 -n1 md5 -s

xargs -P8 -n1 md5 -s  0.65s user 1.72s system 297% cpu 0.797 total
```

### [GNU Parallel](https://www.gnu.org/software/parallel/) 7.161 seconds real time elapsed

```
$ parallel -V
GNU parallel 20230222

$ time head -1000 /usr/share/dict/words | parallel md5 -s

parallel md5 -s  5.09s user 9.11s system 198% cpu 7.161 total
```

## 10,000 invocations of `md5 -s`

### rust-parallel 4.095 seconds real time elapsed (~40% faster than xargs -P8, ~16x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.2.8

$ time head -10000 /usr/share/dict/words | rust-parallel md5 -s

rust-parallel md5 -s  7.44s user 17.95s system 619% cpu 4.095 total
```

### xargs with 8 processes 6.875 seconds real time elapsed

```
$ time head -10000 /usr/share/dict/words | xargs -P8 -n1 md5 -s

xargs -P8 -n1 md5 -s  5.83s user 15.03s system 303% cpu 6.875 total
```

### [GNU Parallel](https://www.gnu.org/software/parallel/) 67.93 seconds real time elapsed

```
$ parallel -V
GNU parallel 20230222

$ time head -10000 /usr/share/dict/words | parallel md5 -s

parallel md5 -s  49.71s user 88.40s system 203% cpu 1:07.93 total
```