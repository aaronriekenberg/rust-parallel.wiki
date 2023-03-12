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

## 1000 invocations of `md5 -s`

### rust-parallel 0.441 seconds real time elapsed (~37% faster than xargs -P8, ~15x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.2.12

$ time head -1000 /usr/share/dict/words | rust-parallel md5 -s

rust-parallel md5 -s  0.80s user 1.96s system 623% cpu 0.441 total
```

### xargs with 8 processes 0.695 real time elapsed

```
$ time head -1000 /usr/share/dict/words | xargs -P8 -n1 md5 -s

xargs -P8 -n1 md5 -s  0.59s user 1.53s system 304% cpu 0.695 total
```

### [GNU Parallel](https://www.gnu.org/software/parallel/) 6.758 seconds real time elapsed

```
$ parallel -V
GNU parallel 20230222

$ time head -1000 /usr/share/dict/words | parallel md5 -s

parallel md5 -s  4.95s user 8.47s system 198% cpu 6.758 total
```

## 10,000 invocations of `md5 -s`

### rust-parallel 4.242 seconds real time elapsed (~39% faster than xargs -P8, ~16x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.2.12

$ time head -10000 /usr/share/dict/words | rust-parallel md5 -s

rust-parallel md5 -s  7.72s user 19.03s system 630% cpu 4.242 total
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