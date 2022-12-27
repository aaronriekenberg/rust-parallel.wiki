## Test System:
* 2017 MacBook Pro
* 2.8 GHz Quad-Core Intel Core i7
* MacOS 13.1

## Run md5 on 1000 lines of `/usr/share/dict/words` piped to [GNU Parallel](https://www.gnu.org/software/parallel/) = 7.349 seconds real time elapsed

```
$ parallel -V
GNU parallel 20221222

$ time head -1000 /usr/share/dict/words| awk '{printf "md5 -s %s\n", $1}' | parallel

parallel  5.62s user 10.03s system 201% cpu 7.785 total
```

## Run md5 on 1000 lines of `/usr/share/dict/words` piped to rust-parallel = 0.458 seconds real time elapsed (~17x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.1.20

$ time head -1000 /usr/share/dict/words| awk '{printf "md5 -s %s\n", $1}' | rust-parallel

rust-parallel  0.79s user 1.91s system 588% cpu 0.458 total
```

## Run md5 on 10,000 lines of `/usr/share/dict/words` piped to [GNU Parallel](https://www.gnu.org/software/parallel/) = 68.35 seconds real time elapsed

```
$ parallel -V
GNU parallel 20221222

$ time head -10000 /usr/share/dict/words| awk '{printf "md5 -s %s\n", $1}' | parallel

parallel  55.06s user 100.31s system 199% cpu 1:17.82 total
```


## Run md5 on 10,000 lines of `/usr/share/dict/words` piped to rust-parallel = 4.477 seconds real time elapsed (~17x faster than GNU Parallel)

```
$ rust-parallel -V
rust-parallel 0.1.20

$ time head -10000 /usr/share/dict/words| awk '{printf "md5 -s %s\n", $1}' | rust-parallel

rust-parallel  7.75s user 18.71s system 591% cpu 4.477 total
```