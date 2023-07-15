## Demos for rust-parallel 1.5.0
There are 2 major ways to use rust-parallel:
1. Run commands from arguments using `:::` syntax to separate argument groups similar to GNU parallel.
1. Reading commands from stdin and/or input files similar to xargs.

Demos of command line arguments mode are first as it is simpler to understand:
1. [Commands from arguments](#commands-from-arguments)
1. [Small demo of echo commands](#small-demo-of-echo-commands)
1. [Debug logging](#debug-logging)
1. [Timeout](#timeout)
1. [Specifying command and intial arguments on command line](#specifying-command-and-intial-arguments-on-command-line)
1. [Using awk to form complete commands](#using-awk-to-form-complete-commands)
1. [Using as part of a shell pipeline](#using-as-part-of-a-shell-pipeline)
1. [Working on a set of files from find command](#working-on-a-set-of-files-from-find-command)
1. [Reading multiple inputs](#reading-multiple-inputs)
1. [Calling a bash function](#calling-a-bash-function)
1. [Calling a bash function commands from arguments](#calling-a-bash-function-commands-from-arguments)

## Commands from arguments.

The `:::` separator can be used to run the [Cartesian Product](https://en.wikipedia.org/wiki/Cartesian_product) of command line arguments.  This is similar to the `:::` behavior in GNU Parallel.

```
$ rust-parallel echo ::: A B ::: C D ::: E F G
A C F
A D G
B C F
A C G
A D E
A D F
B C E
A C E
B C G
B D G
B D F
B D E

$ rust-parallel echo hello ::: larry curly moe
hello curly
hello larry
hello moe

# run gzip -k on all *.html files in current directory
$ rust-parallel gzip -k ::: *.html
```

If there is no leading command and args before the first `:::` then the cartesian product of all commands and arguments are run:
```
# runs ls and md5 on all combinations of argument groups:
$ rust-parallel ::: ls md5 ::: /usr/share/dict/words /usr/share/dict/README ~/.profile
/usr/share/dict/words
/Users/aaron/.profile
MD5 (/usr/share/dict/README) = d000837a7447a8b71bb0fa4f0e28a46c
/usr/share/dict/README
MD5 (/Users/aaron/.profile) = eca8293bbd1e51e55083fb709e6ee967
MD5 (/usr/share/dict/words) = f920f969528c6adf9fec6e803470083d
```

## Small demo of echo commands.

Using command line arguments mode we can run 5 echo commands.

With `-j5` all commands run in parallel, with `-j1` commands run sequentially.

```
$ rust-parallel -j5 echo ::: hi there how are you
hi
how
you
there
are

$ rust-parallel -j1 echo ::: hi there how are you
hi
there
how
are
you
```
Exactly equivalent to above a file `test` is created with 5 echo commands and piped to stdin of `rust-parallel`.

One advantage of reading input from stdin or input files is it can process much larger amounts of inputs than command line arguments.  Also this mode can be used as part of a shell pipeline.

```
$ cat >./test <<EOL
echo hi
echo there
echo how
echo are
echo you
EOL

$ cat test | rust-parallel -j5
how
hi
there
you
are

$ cat test | rust-parallel -j1
hi
there
how
are
you
```
## Debug logging.

Set environment variable `RUST_LOG=debug` to see debug output.

This logs structured information about command line arguments and commands being run.

Recommend enabling debug logging for all demos to understand what is happening in more detail.

```
$ RUST_LOG=debug rust-parallel echo ::: hi there how are you | grep command_line_args | head -1
2023-07-15T22:12:20.227020Z DEBUG try_main: rust_parallel::command_line_args: command_line_args = CommandLineArgs { discard_output: None, input_file: [], jobs: 8, null_separator: false, shell: false, timeout_seconds: None, channel_capacity: 16, disable_path_cache: false, shell_path: "/bin/bash", command_and_initial_arguments: ["echo", ":::", "hi", "there", "how", "are", "you"] }

$ RUST_LOG=debug rust-parallel echo ::: hi there how are you | grep command_line_args:1
2023-07-15T22:12:20.231548Z DEBUG Command::run{cmd="/bin/echo" args=["there"] line=command_line_args:1}: rust_parallel::command: begin run
2023-07-15T22:12:20.231695Z DEBUG Command::run{cmd="/bin/echo" args=["there"] line=command_line_args:1 child_pid=22336}: rust_parallel::command: spawned child process, awaiting completion
2023-07-15T22:12:20.232502Z DEBUG Command::run{cmd="/bin/echo" args=["there"] line=command_line_args:1 child_pid=22336}: rust_parallel::command: command exit status = exit status: 0
2023-07-15T22:12:20.232533Z DEBUG Command::run{cmd="/bin/echo" args=["there"] line=command_line_args:1 child_pid=22336}: rust_parallel::command: end run
```
## Timeout.

The `-t` option can be used to specify a command timeout in seconds:

```

$ rust-parallel -t1 sleep ::: 0 3 5
[2m2023-07-15T22:12:21.236984Z[0m [33m WARN[0m [2mrust_parallel::command[0m[2m:[0m child process error command: cmd="/bin/sleep",args=["5"],line=command_line_args:2: timeout: deadline has elapsed
[2m2023-07-15T22:12:21.236984Z[0m [33m WARN[0m [2mrust_parallel::command[0m[2m:[0m child process error command: cmd="/bin/sleep",args=["3"],line=command_line_args:1: timeout: deadline has elapsed
```
## Specifying command and intial arguments on command line:

Here `md5 -s` will be prepended to each input line to form a command like `md5 -s aal`

```
$ head -100 /usr/share/dict/words | rust-parallel md5 -s | head -10
MD5 ("A") = 7fc56270e7a70fa81a5935b72eacbe29
MD5 ("aa") = 4124bc0a9335c27f086f24ba207a4912
MD5 ("aalii") = 0a1ea2a8d75d02ae052f8222e36927a5
MD5 ("a") = 0cc175b9c0f1b6a831c399e269772661
MD5 ("aal") = ff45e881572ca2c987460932660d320c
MD5 ("Aani") = e9b22dd6213c3d29648e8ad7a8642f2f
MD5 ("aam") = 35c2d90f7c06b623fe763d0a4e5b7ed9
MD5 ("aardvark") = 88571e5d5e13a4a60f82cea7802f6255
MD5 ("aardwolf") = 66a4a1a2b442e8d218e8e99100069877
MD5 ("Aaron") = 1c0a11cc4ddc0dbd3fa4d77232a4e22e
```

## Using `awk` to form complete commands:

```
$ head -100 /usr/share/dict/words | awk {printf md5 -s %s\n, } | rust-parallel | head -10
MD5 ("A") = 7fc56270e7a70fa81a5935b72eacbe29
MD5 ("aal") = ff45e881572ca2c987460932660d320c
MD5 ("aardvark") = 88571e5d5e13a4a60f82cea7802f6255
MD5 ("a") = 0cc175b9c0f1b6a831c399e269772661
MD5 ("aam") = 35c2d90f7c06b623fe763d0a4e5b7ed9
MD5 ("Aani") = e9b22dd6213c3d29648e8ad7a8642f2f
MD5 ("aalii") = 0a1ea2a8d75d02ae052f8222e36927a5
MD5 ("aa") = 4124bc0a9335c27f086f24ba207a4912
MD5 ("aardwolf") = 66a4a1a2b442e8d218e8e99100069877
MD5 ("Aaron") = 1c0a11cc4ddc0dbd3fa4d77232a4e22e
```

## Using as part of a shell pipeline.  

stdout and stderr from each command run are copied to stdout/stderr of the rust-parallel process.

```
$ head -100 /usr/share/dict/words | rust-parallel md5 -s | grep -i abba
MD5 ("abbacomes") = 76640eb0c929bc97d016731bfbe9a4f8
MD5 ("Abba") = 5fa1e1f6e07a6fea3f2bb098e90a8de2
MD5 ("abbacy") = 08aeac72800adc98d2aba540b6195921
MD5 ("Abbadide") = 7add1d6f008790fa6783bc8798d8c803
```

## Working on a set of files from `find` command.  

The `-0` option works nicely with `find -print0` to handle filenames with newline or whitespace characters:

```
$ mkdir testdir

$ touch 'testdir/a b' 'testdir/b c' 'testdir/c d'

$ find testdir -type f -print0 | rust-parallel -0 gzip -f -k

$ ls -l testdir

total 24
-rw-r--r--@ 1 aaron  staff   0 Jul 15 17:12 a b
-rw-r--r--@ 1 aaron  staff  24 Jul 15 17:12 a b.gz
-rw-r--r--@ 1 aaron  staff   0 Jul 15 17:12 b c
-rw-r--r--@ 1 aaron  staff  24 Jul 15 17:12 b c.gz
-rw-r--r--@ 1 aaron  staff   0 Jul 15 17:12 c d
-rw-r--r--@ 1 aaron  staff  24 Jul 15 17:12 c d.gz
```

## Reading multiple inputs.

By default `rust-parallel` reads input from stdin only.  The `-i` option can be used 1 or more times to override this behavior.  `-i -` means read from stdin, `-i ./test` means read from the file `./test`:

```
$ cat >./test <<EOL
foo
bar
baz
EOL

$ head -5 /usr/share/dict/words | rust-parallel -i - -i ./test echo
A
a
foo
baz
aalii
bar
aa
aal
```
## Calling a bash function.

Use `-s` shell mode so that each input line is passed to `/bin/bash -c` as a single argument:

```
$ doit() {
  echo Doing it for $1
  sleep .5
  echo Done with $1
}

$ export -f doit

$ cat >./test <<EOL
doit 1
doit 2
doit 3
EOL

$ cat test | rust-parallel -s
Doing it for 2
Done with 2
Doing it for 3
Done with 3
Doing it for 1
Done with 1
```

## Calling a bash function commands from arguments.

Commands from arguments can also be used to invoke a bash function:

```
$ logargs() {
  echo "logargs got $@"
}

$ export -f logargs

$ rust-parallel -s logargs ::: A B C ::: D E F
logargs got A D
logargs got A E
logargs got A F
logargs got B F
logargs got C D
logargs got B E
logargs got B D
logargs got C E
logargs got C F
```
