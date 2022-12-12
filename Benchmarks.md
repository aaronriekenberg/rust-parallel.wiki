## Test System:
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

## Run md5 on 1000 lines of `/usr/share/dict/words` piped to rust-parallel = 0.460 seconds real time elapsed (~16x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.1.17

$ time head -1000 /usr/share/dict/words| awk '{printf "md5 -s %s\n", $1}' | rust-parallel

rust-parallel  0.77s user 1.97s system 597% cpu 0.460 total
```

## Run md5 on 10,000 lines of `/usr/share/dict/words` piped to [GNU Parallel](https://www.gnu.org/software/parallel/) = 68.35 seconds real time elapsed

```
$ parallel -V
GNU parallel 20221122

$ time head -10000 /usr/share/dict/words| awk '{printf "md5 -s %s\n", $1}' | parallel

parallel  48.01s user 90.53s system 202% cpu 1:08.35 total
```


## Run md5 on 10,000 lines of `/usr/share/dict/words` piped to rust-parallel = 4.191 seconds real time elapsed (~16x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.1.17

$ time head -10000 /usr/share/dict/words| awk '{printf "md5 -s %s\n", $1}' | rust-parallel

rust-parallel  7.46s user 18.93s system 629% cpu 4.191 total
```