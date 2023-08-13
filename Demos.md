## Demos for rust-parallel 1.7.1
There are 2 major ways to use rust-parallel:
1. Run commands from arguments using `:::` syntax to separate argument groups similar to GNU parallel.
1. Reading commands from stdin and/or input files similar to xargs.

Demos of command from arguments are first as it is simpler to understand:
1. [Commands from arguments](#commands-from-arguments)
1. [Small demo of echo commands](#small-demo-of-echo-commands)
1. [Debug logging](#debug-logging)
1. [Timeout](#timeout)
1. [Progress bar](#progress-bar)
1. [Specifying command and initial arguments on command line](#specifying-command-and-initial-arguments-on-command-line)
1. [Using awk to form complete commands](#using-awk-to-form-complete-commands)
1. [Using as part of a shell pipeline](#using-as-part-of-a-shell-pipeline)
1. [Working on a set of files from find command](#working-on-a-set-of-files-from-find-command)
1. [Reading multiple inputs](#reading-multiple-inputs)
1. [Regular Expression](#regular-expression)
1. [Bash Function](#bash-function)

## Commands from arguments.

The `:::` separator can be used to run the [Cartesian Product](https://en.wikipedia.org/wiki/Cartesian_product) of command line arguments.  This is similar to the `:::` behavior in GNU Parallel.

```
$ rust-parallel echo ::: A B ::: C D ::: E F G
A C E
A C F
A D E
A C G
B C F
A D F
B C E
A D G
B C G
B D E
B D F
B D G

$ rust-parallel echo hello ::: larry curly moe
hello larry
hello moe
hello curly

# run gzip -k on all *.html files in current directory
$ rust-parallel gzip -k ::: *.html
```

## Small demo of echo commands.

Using command line arguments we can run 5 echo commands.

With `-j5` all commands run in parallel, with `-j1` commands run sequentially.

```
$ rust-parallel -j5 echo ::: hi there how are you
hi
are
there
you
how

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
are
how
there
hi
you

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
2023-08-13T15:43:29.080450Z DEBUG try_main: rust_parallel::command_line_args: command_line_args = CommandLineArgs { discard_output: None, input_file: [], jobs: 8, null_separator: false, progress_bar: false, regex: None, shell: false, timeout_seconds: None, channel_capacity: 16, disable_path_cache: false, shell_path: "/bin/bash", command_and_initial_arguments: ["echo", ":::", "hi", "there", "how", "are", "you"] }

$ RUST_LOG=debug rust-parallel echo ::: hi there how are you | grep command_line_args:1
2023-08-13T15:43:29.085412Z DEBUG Command::run{cmd="/bin/echo" args=["there"] line=command_line_args:1}: rust_parallel::command: begin run
2023-08-13T15:43:29.085562Z DEBUG Command::run{cmd="/bin/echo" args=["there"] line=command_line_args:1 child_pid=30087}: rust_parallel::command: spawned child process, awaiting completion
2023-08-13T15:43:29.086369Z DEBUG Command::run{cmd="/bin/echo" args=["there"] line=command_line_args:1 child_pid=30087}: rust_parallel::command: command exit status = exit status: 0
2023-08-13T15:43:29.086402Z DEBUG Command::run{cmd="/bin/echo" args=["there"] line=command_line_args:1 child_pid=30087}: rust_parallel::command: end run
```
## Timeout.

The `-t` option can be used to specify a command timeout in seconds:

```
$ rust-parallel -t 0.5 sleep ::: 0 3 5
2023-08-13T15:43:29.592158Z  WARN rust_parallel::command: child process error command: cmd="/bin/sleep",args=["3"],line=command_line_args:1 error: timeout: deadline has elapsed
2023-08-13T15:43:29.592161Z  WARN rust_parallel::command: child process error command: cmd="/bin/sleep",args=["5"],line=command_line_args:2 error: timeout: deadline has elapsed
```
## Progress bar.

The `-p` option can be used to enable a graphical progress bar.

This is best used for commands which are running for at least a few seconds, and which do not produce output to stdout or stderr.

In the below command `-d all` is used to discard all output from commands run:
```
$ rust-parallel -d all -p sleep ::: 1 2 3
⠤ [00:00:01] Commands Done/Total:  1/3  █████████░░░░░░░░░░░░░░░░░░ ETA 00:00:02
```
## Specifying command and initial arguments on command line:

Here `md5 -s` will be prepended to each input line to form a command like `md5 -s aal`

```
$ head -100 /usr/share/dict/words | rust-parallel md5 -s | head -10
MD5 ("A") = 7fc56270e7a70fa81a5935b72eacbe29
MD5 ("aalii") = 0a1ea2a8d75d02ae052f8222e36927a5
MD5 ("Aani") = e9b22dd6213c3d29648e8ad7a8642f2f
MD5 ("a") = 0cc175b9c0f1b6a831c399e269772661
MD5 ("aam") = 35c2d90f7c06b623fe763d0a4e5b7ed9
MD5 ("aardvark") = 88571e5d5e13a4a60f82cea7802f6255
MD5 ("aa") = 4124bc0a9335c27f086f24ba207a4912
MD5 ("aal") = ff45e881572ca2c987460932660d320c
MD5 ("aardwolf") = 66a4a1a2b442e8d218e8e99100069877
MD5 ("Aaronical") = 870e7a1e963151873a3262952c1d6164
```

## Using `awk` to form complete commands:

```
$ head -100 /usr/share/dict/words | awk '{printf "md5 -s %s\n", $1}' | rust-parallel | head -10
MD5 ("a") = 0cc175b9c0f1b6a831c399e269772661
MD5 ("A") = 7fc56270e7a70fa81a5935b72eacbe29
MD5 ("Aani") = e9b22dd6213c3d29648e8ad7a8642f2f
MD5 ("aalii") = 0a1ea2a8d75d02ae052f8222e36927a5
MD5 ("aa") = 4124bc0a9335c27f086f24ba207a4912
MD5 ("aam") = 35c2d90f7c06b623fe763d0a4e5b7ed9
MD5 ("aardvark") = 88571e5d5e13a4a60f82cea7802f6255
MD5 ("aal") = ff45e881572ca2c987460932660d320c
MD5 ("aardwolf") = 66a4a1a2b442e8d218e8e99100069877
MD5 ("Aaron") = 1c0a11cc4ddc0dbd3fa4d77232a4e22e
```

## Using as part of a shell pipeline.  

stdout and stderr from each command run are copied to stdout/stderr of the rust-parallel process.

```
$ head -100 /usr/share/dict/words | rust-parallel md5 -s | grep -i abba
MD5 ("Abba") = 5fa1e1f6e07a6fea3f2bb098e90a8de2
MD5 ("abbacomes") = 76640eb0c929bc97d016731bfbe9a4f8
MD5 ("Abbadide") = 7add1d6f008790fa6783bc8798d8c803
MD5 ("abbacy") = 08aeac72800adc98d2aba540b6195921
```

## Working on a set of files from `find` command.  

The `-0` option works nicely with `find -print0` to handle filenames with newline or whitespace characters:

```
$ mkdir testdir

$ touch 'testdir/a b' 'testdir/b c' 'testdir/c d'

$ find testdir -type f -print0 | rust-parallel -0 gzip -f -k

$ ls -l testdir

total 24
-rw-r--r--@ 1 aaron  staff   0 Aug 13 10:43 a b
-rw-r--r--@ 1 aaron  staff  24 Aug 13 10:43 a b.gz
-rw-r--r--@ 1 aaron  staff   0 Aug 13 10:43 b c
-rw-r--r--@ 1 aaron  staff  24 Aug 13 10:43 b c.gz
-rw-r--r--@ 1 aaron  staff   0 Aug 13 10:43 c d
-rw-r--r--@ 1 aaron  staff  24 Aug 13 10:43 c d.gz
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
aal
baz
foo
bar
aalii
aa
```

## Regular Expression

Regular expressions can be specified by the `-r` or `--regex` command line argument.

If specified named or numbered capture groups of inputs are expanded with data values from the current input before the command is executed.

In these examples using command line arguments `{url}` and `{filename}` are named capture groups.  `{0}` is a numbered capture group.

```
$ rust-parallel -r '(?P<url>.*),(?P<filename>.*)' echo got url={url} filename={filename} ::: URL1,filename1  URL2,filename2
got url=URL1 filename=filename1
got url=URL2 filename=filename2

$ rust-parallel -r '(?P<url>.*) (?P<filename>.*)' echo got url={url} filename={filename} full input={0} ::: URL1 URL2 ::: filename1 filename2
got url=URL1 filename=filename1 full input=URL1 filename1
got url=URL1 filename=filename2 full input=URL1 filename2
got url=URL2 filename=filename2 full input=URL2 filename2
got url=URL2 filename=filename1 full input=URL2 filename1
```
Suppose we have an input CSV file of http method and URL, this could be used to make parallel calls with `curl`:
```
$ cat >./test <<EOL
GET,http://example.com/endpoint1
PUT,http://example.com/endpoint2
POST,http://example.com/endpoint3
EOL

$ cat test | rust-parallel -r '(?P<method>.*),(?P<url>.*)' curl -X {method} {url}
```
In the next example input file arguments `{0}` `{1}` `{2}` `{3}` are numbered capture groups, and the input is a csv file:
```
$ cat >./test <<EOL
foo,bar,baz
foo2,bar2,baz2
foo3,bar3,baz3
EOL

$ cat test | rust-parallel -r '(.*),(.*),(.*)' echo got arg1={1} arg2={2} arg3={3} full input={0}
got arg1=foo arg2=bar arg3=baz full input=foo,bar,baz
got arg1=foo2 arg2=bar2 arg3=baz2 full input=foo2,bar2,baz2
got arg1=foo3 arg2=bar3 arg3=baz3 full input=foo3,bar3,baz3
```
## Bash Function

Use `-s` shell mode to invoke an arbitrary bash function.

Similar to normal commands bash functions can be called using stdin, input files, or from command line arguments.
### Function Setup

Define a bash fuction `logargs` that logs all arguments and make visible with `export -f`:

```
$ logargs() {
  echo "logargs got $@"
}

$ export -f logargs
```
### Demo of command line arguments:

```
$ rust-parallel -s logargs ::: A B C ::: D E F
logargs got B F
logargs got A E
logargs got A F
logargs got A D
logargs got C D
logargs got B D
logargs got B E
logargs got C E
logargs got C F
```
### Demo of function and command line arguments from stdin:
```
$ cat >./test <<EOL
logargs hello alice
logargs hello bob
logargs hello charlie
EOL

$ cat test | rust-parallel -s
logargs got hello bob
logargs got hello alice
logargs got hello charlie
```

### Demo of function and initial arguments on command line, additional arguments from stdin:
```
$ cat >./test <<EOL
alice
bob
charlie
EOL

$ cat test | rust-parallel -s logargs hello
logargs got hello alice
logargs got hello bob
logargs got hello charlie
```

