# Benchmarks

Test System:
* 2017 MacBook Pro
* 2.8 GHz Quad-Core Intel Core i7
* MacOS 13.0.1

## Run md5 on 1000 lines of `/usr/share/dict/words` piped to [GNU Parallel](https://www.gnu.org/software/parallel/) = 7.349 seconds real time elapsed

```
$ parallel -V
GNU parallel 20221122

$ time head -1000 /usr/share/dict/words| awk '{printf "md5 -s %s\n", $1}' | parallel

parallel  5.26s user 9.76s system 204% cpu 7.349 total
```

## Run md5 on 1000 lines of `/usr/share/dict/words` piped to `rust-parallel` = 0.444 seconds real time elapsed (~16.5x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.1.16

$ time head -1000 /usr/share/dict/words| awk '{printf "md5 -s %s\n", $1}' | rust-parallel

rust-parallel  0.76s user 1.93s system 606% cpu 0.444 total
```

