## Test System:
* 2017 MacBook Pro
* 2.8 GHz Quad-Core Intel Core i7
* MacOS 13.1

## Run md5 on 1000 lines of `/usr/share/dict/words` piped to rust-parallel = 0.478 seconds real time elapsed (~16x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.2.0

$ time head -1000 /usr/share/dict/words | rust-parallel md5 -s

rust-parallel md5 -s  0.80s user 1.97s system 580% cpu 0.478 total
```

## Run md5 on 1000 lines of `/usr/share/dict/words` piped to [GNU Parallel](https://www.gnu.org/software/parallel/) = 7.510 seconds real time elapsed

```
$ parallel -V
GNU parallel 20221222

time head -1000 /usr/share/dict/words | parallel md5 -s

parallel md5 -s  5.37s user 9.54s system 198% cpu 7.510 total
```

## Run md5 on 10,000 lines of `/usr/share/dict/words` piped to rust-parallel = 4.458 seconds real time elapsed (~17x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.2.0

$ time head -10000 /usr/share/dict/words | rust-parallel md5 -s

rust-parallel md5 -s  7.65s user 18.62s system 589% cpu 4.458 total
```

## Run md5 on 10,000 lines of `/usr/share/dict/words` piped to [GNU Parallel](https://www.gnu.org/software/parallel/) = 75.84 seconds real time elapsed

```
$ parallel -V
GNU parallel 20221222

$ time head -10000 /usr/share/dict/words | parallel md5 -s

parallel md5 -s  53.80s user 97.28s system 199% cpu 1:15.84 total
```