# rust-parallel Manual (version 1.26.0)

## Contents

1. [Command line options](#command-line-options)
1. [Input](#input)
   1. [Commands from arguments](#commands-from-arguments)
   1. [Automatic variables](#automatic-variables)
   1. [Commands from stdin](#commands-from-stdin)
   1. [Initial arguments on the command line](#initial-arguments-on-the-command-line)
   1. [Multiple input sources](#multiple-input-sources)
   1. [Pipe mode](#pipe-mode)
1. [Regular expressions](#regular-expressions)
   1. [Named capture groups](#named-capture-groups)
   1. [Numbered capture groups](#numbered-capture-groups)
   1. [Special characters](#special-characters)
1. [Execution](#execution)
   1. [Parallelism](#parallelism)
   1. [Output order](#output-order)
   1. [Timeout](#timeout)
   1. [Error handling](#error-handling)
   1. [Path cache](#path-cache)
1. [Shell mode](#shell-mode)
   1. [Shell commands](#shell-commands)
   1. [Bash functions](#bash-functions)
   1. [Shell quoting](#shell-quoting)
1. [Diagnostics](#diagnostics)
   1. [Dry run](#dry-run)
   1. [Debug logging](#debug-logging)
   1. [Progress bar](#progress-bar)

## Command line options

Run `rust-parallel --help` to list all options:

```
$ rust-parallel --help
Execute commands in parallel

By Aaron Riekenberg <aaron.riekenberg@gmail.com>

https://github.com/aaronriekenberg/rust-parallel
https://crates.io/crates/rust-parallel

Usage: rust-parallel [OPTIONS] [COMMAND_AND_INITIAL_ARGUMENTS]...

Arguments:
  [COMMAND_AND_INITIAL_ARGUMENTS]...
          Optional command and initial arguments.
          
          If this contains 1 or more ::: delimiters the cartesian product of arguments from all groups are run.

Options:
  -d, --discard-output <DISCARD_OUTPUT>
          Discard output for commands

          Possible values:
          - stdout: Redirect stdout for commands to /dev/null
          - stderr: Redirect stderr for commands to /dev/null
          - all:    Redirect stdout and stderr for commands to /dev/null

  -i, --input-file <INPUT_FILE>
          Input file or - for stdin.  Defaults to stdin if no inputs are specified

  -j, --jobs <JOBS>
          Maximum number of commands to run in parallel, defaults to num cpus. Accepts an integer (e.g. 4) or a percentage of available CPUs (e.g. 200%)
          
          [default: 8]

  -0, --null-separator
          Use null separator for reading input files instead of newline

  -p, --progress-bar
          Display progress bar

      --progress-bar-style <PROGRESS_BAR_STYLE>
          Progress bar style

  -r, --regex <REGEX>
          Apply regex pattern to inputs

  -s, --shell
          Use shell mode for running commands.
          
          Each command line is passed to "<shell-path> <shell-argument>" as a single argument.

      --shell-quote
          Use shell quoting for command arguments.
          
          Each command line is passed to "<shell-path> <shell-argument>" as a single argument with shell quoting applied to each argument.

  -t, --timeout-seconds <TIMEOUT_SECONDS>
          Timeout seconds for running commands.  Defaults to infinite timeout if not specified

      --channel-capacity <CHANNEL_CAPACITY>
          Input and output channel capacity, defaults to num cpus * 2
          
          [default: 16]

      --disable-path-cache
          Disable command path cache

      --dry-run
          Dry run mode
          
          Do not actually run commands just log.

      --exit-on-error
          Exit on error mode
          
          Exit immediately when a command fails.

      --no-run-if-empty
          Do not run commands for empty buffered input lines

  -k, --keep-order
          Keep output in the same order as input

      --pipe
          Use pipe input mode

      --block-size <BLOCK_SIZE>
          Block size for pipe input mode, defaults to 1MiB
          
          [default: 1MiB]

      --shell-path <SHELL_PATH>
          Path to shell to use for shell mode
          
          [default: bash]

      --shell-argument <SHELL_ARGUMENT>
          Argument to shell for shell mode
          
          [default: -c]

  -h, --help
          Print help (see a summary with '-h')

  -V, --version
          Print version
```

## Input

`rust-parallel` can read commands or arguments from the command line, from stdin, or from files.

### Commands from arguments

The `:::` separator runs the [Cartesian product](https://en.wikipedia.org/wiki/Cartesian_product) of the argument groups that follow it, similar to `:::` in GNU Parallel.

```
$ rust-parallel echo ::: A B ::: C D ::: E F G
A C E
B C F
A D E
A C G
A C F
A D G
A D F
B C E
B D E
B C G
B D G
B D F

$ rust-parallel echo hello ::: larry curly moe
hello moe
hello larry
hello curly

# run gzip -k on all *.html files in the current directory
$ rust-parallel gzip -k ::: *.html
```

### Automatic variables

When commands come from arguments, numbered variables `{0}`, `{1}`, and so on are available, one per argument group:

* `{0}` is the entire input line. `{}` is a synonym for `{0}`.
* `{1}`, `{2}`, ... are the individual argument groups.

Variables may be repeated and combined to build more complex command lines:

```
$ rust-parallel echo entireline={} group0={0} group1={1} group2={2} group3={3} group2again={2} ::: A B ::: C D ::: E F G
entireline=A C E group0=A C E group1=A group2=C group3=E group2again=C
entireline=A C G group0=A C G group1=A group2=C group3=G group2again=C
entireline=A C F group0=A C F group1=A group2=C group3=F group2again=C
entireline=A D F group0=A D F group1=A group2=D group3=F group2again=D
entireline=A D G group0=A D G group1=A group2=D group3=G group2again=D
entireline=A D E group0=A D E group1=A group2=D group3=E group2again=D
entireline=B C F group0=B C F group1=B group2=C group3=F group2again=C
entireline=B C E group0=B C E group1=B group2=C group3=E group2again=C
entireline=B D E group0=B D E group1=B group2=D group3=E group2again=D
entireline=B C G group0=B C G group1=B group2=C group3=G group2again=C
entireline=B D G group0=B D G group1=B group2=D group3=G group2again=D
entireline=B D F group0=B D F group1=B group2=D group3=F group2again=D
```

Internally these variables are implemented with an auto-generated [regular expression](#regular-expressions). A regular expression specified manually overrides the generated one.

Each numbered variable also has path forms, modeled on GNU Parallel replacement strings:

| Form   | Meaning                                    |
| ------ | ------------------------------------------ |
| `{1.}`  | Last path component without its extension  |
| `{1/}`  | Basename                                   |
| `{1//}` | Directory part                             |
| `{1/.}` | Basename without its extension             |

For `{0}` the number may be omitted: `{.}`, `{/}`, `{//}`, `{/.}`. The path forms also work with a manually specified [regular expression](#regular-expressions).

```
$ rust-parallel -k echo {} {.} {/} {//} {/.} ::: dir/file.tar.gz other/notes.txt
dir/file.tar.gz dir/file.tar file.tar.gz dir file.tar
other/notes.txt other/notes notes.txt other notes
```

### Commands from stdin

With no command given, each line of stdin is run as a complete command:

```
$ cat >./test <<EOL
echo hi
echo there
echo how
echo are
echo you
EOL

$ cat test | rust-parallel
how
hi
there
you
are
```

### Initial arguments on the command line

If a command and initial arguments are given, they are prepended to each input line. Here `md5 -s` is combined with each word to form commands such as `md5 -s aal`:

```
$ head -100 /usr/share/dict/words | rust-parallel md5 -s | head -10
7fc56270e7a70fa81a5935b72eacbe29
88571e5d5e13a4a60f82cea7802f6255
0cc175b9c0f1b6a831c399e269772661
ff45e881572ca2c987460932660d320c
0a1ea2a8d75d02ae052f8222e36927a5
4124bc0a9335c27f086f24ba207a4912
35c2d90f7c06b623fe763d0a4e5b7ed9
1c0a11cc4ddc0dbd3fa4d77232a4e22e
e9b22dd6213c3d29648e8ad7a8642f2f
870e7a1e963151873a3262952c1d6164
```

If the command contains `{}` or a path form such as `{.}`, the whole line replaces it as one argument instead:

```
$ echo "dir/my file.txt" | rust-parallel echo {} {.}
dir/my file.txt dir/my file
```

### Multiple input sources

By default `rust-parallel` reads from stdin only. Use `-i` one or more times to choose the inputs:

* `-i -` reads from stdin.
* `-i ./test` reads from the file `./test`.

```
$ cat >./test <<EOL
foo
bar
baz
EOL

$ head -5 /usr/share/dict/words | rust-parallel -i - -i ./test echo
a
aa
A
foo
aal
bar
baz
aalii
```

### Pipe mode

The `--pipe` option enables pipe mode. Stdin is split into blocks, and each block is passed via stdin to a separate instance of the command. Instances run in parallel.

* The default block size is 1 MiB. Change it with `--block-size`.
* Blocks are split on newline boundaries by default. Use `-0`/`--null-separator` to split on null bytes instead.

Run `wc -l` on each block:

```
$ cat /usr/share/dict/words | rust-parallel --pipe wc -l
   99857
   98763
   37356
```

The same, with a smaller block size of 500 KiB:

```
$ cat /usr/share/dict/words | rust-parallel --pipe --block-size=500KiB wc -l
   49400
   48066
   48406
   48237
   41867
```

## Regular expressions

Use `-r`/`--regex` to parse each input line with a regular expression.

[Named or numbered capture groups](https://docs.rs/regex/latest/regex/#grouping-and-flags) are expanded with values from the current input before the command runs.

### Named capture groups

In these examples `{url}` and `{filename}` are named capture groups, and `{}` is the entire input line.

```
$ rust-parallel -r '(?P<url>.*),(?P<filename>.*)' echo got url={url} filename={filename} ::: URL1,filename1 URL2,filename2
got url=URL1 filename=filename1
got url=URL2 filename=filename2

$ rust-parallel -r '(?P<url>.*) (?P<filename>.*)' echo got url={url} filename={filename} full input={} ::: URL1 URL2 ::: filename1 filename2
got url=URL1 filename=filename1 full input=URL1 filename1
got url=URL2 filename=filename1 full input=URL2 filename1
got url=URL2 filename=filename2 full input=URL2 filename2
got url=URL1 filename=filename2 full input=URL1 filename2
```

### Numbered capture groups

Here `{1}`, `{2}`, and `{3}` are numbered capture groups and `{}` is the entire input line. The input is a CSV file:

```
$ cat >./test <<EOL
foo,bar,baz
foo2,bar2,baz2
foo3,bar3,baz3
EOL

$ cat test | rust-parallel -r '(.*),(.*),(.*)' echo got arg1={1} arg2={2} arg3={3} full input={}
got arg1=foo arg2=bar arg3=baz full input=foo,bar,baz
got arg1=foo2 arg2=bar2 arg3=baz2 full input=foo2,bar2,baz2
got arg1=foo3 arg2=bar3 arg3=baz3 full input=foo3,bar3,baz3
```

### Special characters

Capture groups are replaced as exact strings, regardless of the surrounding characters. This means groups can be nested inside other `{` and `}` characters, for example when building JSON:

```
$ cat >./test <<EOL
1,2,3
4,5,6
7,8,9
EOL

$ cat test | rust-parallel -r '(.*),(.*),(.*)' echo '{"one":{1},"two":{2},"nested_object":{"three":{3}}}'
{"one":4,"two":5,"nested_object":{"three":6}}
{"one":1,"two":2,"nested_object":{"three":3}}
{"one":7,"two":8,"nested_object":{"three":9}}
```

## Execution

### Parallelism

By default the number of simultaneous jobs equals the number of CPUs detected at run time. Override it with `-j`/`--jobs`:

* `-j5` runs up to 5 jobs at once. All the echo commands below run in parallel.
* `-j1` runs jobs sequentially.
* A `%` suffix is relative to the CPU count: `-j200%` runs twice as many jobs as CPUs and `-j50%` runs half as many. The result is always at least 1.

```
$ rust-parallel -j5 echo ::: hi there how are you
there
hi
how
you
are

$ rust-parallel -j1 echo ::: hi there how are you
hi
there
how
are
you

$ rust-parallel -j200% echo ::: hi there how are you
hi
are
you
there
how
```

### Output order

By default output is displayed as each command completes, which may differ from the input order.

With `-k`/`--keep-order`, output is displayed in input order regardless of when commands complete.

```
$ rust-parallel -k echo ::: hi there how are you
hi
there
how
are
you

$ rust-parallel -j1 -k echo ::: hi there how are you
hi
there
how
are
you
```

### Timeout

Use `-t`/`--timeout-seconds` to set a per-command timeout in seconds. A timeout counts as a command failure (see [error handling](#error-handling)).

```
$ rust-parallel -t 0.5 sleep ::: 0 3 5
2026-12-24T10:30:07.068655Z ERROR rust_parallel::command: child process error command: cmd="/bin/sleep",args=["3"],stdin=None,line=command_line_args:2 error: timeout: deadline has elapsed
2026-12-24T10:30:07.068660Z ERROR rust_parallel::command: child process error command: cmd="/bin/sleep",args=["5"],stdin=None,line=command_line_args:3 error: timeout: deadline has elapsed
2026-12-24T10:30:07.069213Z ERROR rust_parallel: fatal error in main: command failures: commands_run=3 total_failures=2 spawn_errors=0 timeouts=2 io_errors=0 exit_status_errors=0

$ echo $?
1
```

### Error handling

The following are command failures and are logged as errors:

* Spawn error
* Timeout
* I/O error
* Non-zero exit status

By default all commands run even if some fail. When `rust-parallel` finishes, if any command failed it logs failure metrics and exits with status 1.

Below, `cat` is run on the non-existent files `A`, `B`, and `C`, so each command exits with status 1:

```
$ rust-parallel cat ::: A B C
cat: C: No such file or directory
2026-12-24T10:30:07.089860Z ERROR rust_parallel::output::task: command failed: cmd="/bin/cat",args=["C"],stdin=None,line=command_line_args:3 exit_status=1
cat: B: No such file or directory
2026-12-24T10:30:07.090039Z ERROR rust_parallel::output::task: command failed: cmd="/bin/cat",args=["B"],stdin=None,line=command_line_args:2 exit_status=1
cat: A: No such file or directory
2026-12-24T10:30:07.090164Z ERROR rust_parallel::output::task: command failed: cmd="/bin/cat",args=["A"],stdin=None,line=command_line_args:1 exit_status=1
2026-12-24T10:30:07.090249Z ERROR rust_parallel: fatal error in main: command failures: commands_run=3 total_failures=3 spawn_errors=0 timeouts=0 io_errors=0 exit_status_errors=3

$ echo $?
1
```

Use `--exit-on-error` to stop after the first failure. `rust-parallel` waits for in-progress commands to finish, then exits with status 1.

```
$ head -100 /usr/share/dict/words | rust-parallel --exit-on-error cat
cat: a: No such file or directory
2026-12-24T10:30:07.103642Z ERROR rust_parallel::output::task: command failed: cmd="/bin/cat",args=["a"],stdin=None,line=stdin:2 exit_status=1
cat: aam: No such file or directory
2026-12-24T10:30:07.103831Z ERROR rust_parallel::output::task: command failed: cmd="/bin/cat",args=["aam"],stdin=None,line=stdin:6 exit_status=1
cat: aa: No such file or directory
2026-12-24T10:30:07.103985Z ERROR rust_parallel::output::task: command failed: cmd="/bin/cat",args=["aa"],stdin=None,line=stdin:3 exit_status=1
cat: aal: No such file or directory
2026-12-24T10:30:07.104127Z ERROR rust_parallel::output::task: command failed: cmd="/bin/cat",args=["aal"],stdin=None,line=stdin:4 exit_status=1
cat: aalii: No such file or directory
2026-12-24T10:30:07.104298Z ERROR rust_parallel::output::task: command failed: cmd="/bin/cat",args=["aalii"],stdin=None,line=stdin:5 exit_status=1
cat: A: No such file or directory
2026-12-24T10:30:07.104422Z ERROR rust_parallel::output::task: command failed: cmd="/bin/cat",args=["A"],stdin=None,line=stdin:1 exit_status=1
cat: aardvark: No such file or directory
2026-12-24T10:30:07.104523Z ERROR rust_parallel::output::task: command failed: cmd="/bin/cat",args=["aardvark"],stdin=None,line=stdin:8 exit_status=1
cat: Aani: No such file or directory
2026-12-24T10:30:07.104613Z ERROR rust_parallel::output::task: command failed: cmd="/bin/cat",args=["Aani"],stdin=None,line=stdin:7 exit_status=1
2026-12-24T10:30:07.104666Z ERROR rust_parallel: fatal error in main: command failures: commands_run=8 total_failures=8 spawn_errors=0 timeouts=0 io_errors=0 exit_status_errors=8

$ echo $?
1
```

### Path cache

As commands run, their full paths are resolved with [which](https://github.com/harryfei/which-rs). Resolved paths are cached to avoid repeated lookups, which is generally [good for performance](https://github.com/aaronriekenberg/rust-parallel/wiki/Benchmarks).

Disable the cache with `--disable-path-cache`.

## Shell mode

Use `-s` to run commands through the shell.

### Shell commands

Separate multiple statements with `;`. Environment variables, `$` expansion, nested commands, and other shell features are available:

```
$ rust-parallel -s -r '(?P<arg1>.*) (?P<arg2>.*)' 'FOO={arg1}; BAR={arg2}; echo "FOO = ${FOO}, BAR = ${BAR}, shell pid = $$, date = $(date)"' ::: A B ::: CAT DOG
FOO = B, BAR = DOG, shell pid = 39547, date = Thu Dec 24 04:30:07 CST 2026
FOO = B, BAR = CAT, shell pid = 39546, date = Thu Dec 24 04:30:07 CST 2026
FOO = A, BAR = CAT, shell pid = 39544, date = Thu Dec 24 04:30:07 CST 2026
FOO = A, BAR = DOG, shell pid = 39545, date = Thu Dec 24 04:30:07 CST 2026
```

### Bash functions

Shell mode can invoke any exported bash function. As with normal commands, functions can be called with arguments from stdin, input files, or the command line.

Define a function `logargs` that logs its arguments, and make it visible with `export -f`:

```
$ logargs() {
  echo "logargs got $@"
}

$ export -f logargs
```

Arguments from the command line:

```
$ rust-parallel -s logargs ::: A B C ::: D E F
logargs got B D
logargs got A E
logargs got B E
logargs got A F
logargs got B F
logargs got C D
logargs got A D
logargs got C E
logargs got C F
```

Function and arguments from stdin:

```
$ cat >./test <<EOL
logargs hello alice
logargs hello bob
logargs hello charlie
EOL

$ cat test | rust-parallel -s
logargs got hello alice
logargs got hello bob
logargs got hello charlie
```

Function and initial arguments on the command line, with additional arguments from stdin:

```
$ cat >./test <<EOL
alice
bob
charlie
EOL

$ cat test | rust-parallel -s logargs hello
logargs got hello charlie
logargs got hello bob
logargs got hello alice
```

### Shell quoting

In shell mode, `--shell-quote` escapes each argument before it is passed to the shell. Characters such as `$`, backticks, and single or double quotes are then treated as literal text.

Without `--shell-quote`, such characters are interpreted by the shell, which can cause unexpected behavior or command injection.

Consider a bash function that prints each of its arguments:

```
$ demonstrate_shell_quote() {
  for arg in "$@"; do
    echo "arg: $arg"
  done
}

$ export -f demonstrate_shell_quote
```

With `--shell-quote`, special characters are escaped and arrive intact:

```
$ cat >./test <<'EOL'
hello$world
foo`cmd`
bar'baz'
EOL

$ cat test | rust-parallel -s --shell-quote demonstrate_shell_quote
arg: foo`cmd`
arg: bar'baz'
arg: hello$world
```

Without `--shell-quote`, the shell interprets the special characters and errors result:

```
$ cat test | rust-parallel -s demonstrate_shell_quote
arg: hello
arg: barbaz
arg: foo
/opt/homebrew/bin/bash: line 1: cmd: command not found
```

## Diagnostics

### Dry run

Use `--dry-run` to print the commands that would run, as info-level logs, without running them. This is useful for testing a job before running it.

```
$ rust-parallel --dry-run echo ::: hi there how are you
2026-12-24T10:30:07.207831Z  INFO rust_parallel::command: cmd="/bin/echo",args=["hi"],stdin=None,line=command_line_args:1
2026-12-24T10:30:07.207859Z  INFO rust_parallel::command: cmd="/bin/echo",args=["there"],stdin=None,line=command_line_args:2
2026-12-24T10:30:07.207869Z  INFO rust_parallel::command: cmd="/bin/echo",args=["how"],stdin=None,line=command_line_args:3
2026-12-24T10:30:07.207877Z  INFO rust_parallel::command: cmd="/bin/echo",args=["are"],stdin=None,line=command_line_args:4
2026-12-24T10:30:07.207886Z  INFO rust_parallel::command: cmd="/bin/echo",args=["you"],stdin=None,line=command_line_args:5
```

### Debug logging

Set `RUST_LOG=debug` to log structured details about the command line arguments and the commands being run. Enabling it while working through the examples in this manual is recommended.

```
$ RUST_LOG=debug rust-parallel echo ::: hi there how are you | grep command_line_args | head -1
2026-12-24T10:30:07.211949Z DEBUG try_main: rust_parallel::command_line_args: command_line_args = CommandLineArgs { discard_output: None, input_file: [], jobs: 8, null_separator: false, progress_bar: false, progress_bar_style: None, regex: None, shell: false, shell_quote: false, timeout_seconds: None, channel_capacity: 16, disable_path_cache: false, dry_run: false, exit_on_error: false, no_run_if_empty: false, keep_order: false, pipe: false, block_size: 1048576, shell_path: "bash", shell_argument: "-c", command_and_initial_arguments: ["echo", ":::", "hi", "there", "how", "are", "you"] }

$ RUST_LOG=debug rust-parallel echo ::: hi there how are you | grep 'command_line_args:1'
2026-12-24T10:30:07.219598Z DEBUG Command::run{cmd="/bin/echo" args=["hi"] line=command_line_args:1 stdin=None}: rust_parallel::command: begin run
2026-12-24T10:30:07.219807Z DEBUG Command::run{cmd="/bin/echo" args=["hi"] line=command_line_args:1 stdin=None child_pid=39601}: rust_parallel::command: spawned child process, awaiting completion
2026-12-24T10:30:07.220822Z DEBUG Command::run{cmd="/bin/echo" args=["hi"] line=command_line_args:1 stdin=None child_pid=39601}: rust_parallel::command: command exit status = exit status: 0
2026-12-24T10:30:07.220836Z DEBUG Command::run{cmd="/bin/echo" args=["hi"] line=command_line_args:1 stdin=None child_pid=39601}: rust_parallel::command: end run
```

In [pipe mode](#pipe-mode), debug logs also show the stdin line ranges and block size of each command:

```
$ cat /usr/share/dict/words | RUST_LOG=debug rust-parallel --pipe wc -l | grep spawned
2026-12-24T10:30:07.266582Z DEBUG Command::run{cmd="/usr/bin/wc" args=["-l"] line=stdin:1-99857 stdin=1.0 MiB child_pid=39609}: rust_parallel::command: spawned child process, awaiting completion
2026-12-24T10:30:07.305390Z DEBUG Command::run{cmd="/usr/bin/wc" args=["-l"] line=stdin:99858-198620 stdin=1.0 MiB child_pid=39610}: rust_parallel::command: spawned child process, awaiting completion
2026-12-24T10:30:07.320349Z DEBUG Command::run{cmd="/usr/bin/wc" args=["-l"] line=stdin:198621-235976 stdin=387.4 KiB child_pid=39611}: rust_parallel::command: spawned child process, awaiting completion
```

### Progress bar

Use `-p`/`--progress-bar` to show a graphical progress bar.

It works best for commands that run for at least a few seconds and write nothing to stdout or stderr. Use `-d all` to discard all command output.

Choose a style with the `PROGRESS_STYLE` environment variable. The default is `light_bg`.

| Style      | Best for                           | Appearance                         |
| ---------- | ---------------------------------- | ---------------------------------- |
| `light_bg` | Light terminal backgrounds         | Colors, spinner, steady tick       |
| `dark_bg`  | Dark terminal backgrounds          | Colors, spinner, steady tick       |
| `simple`   | Simple or non-ANSI terminals, jobs | No colors, spinner, or steady tick |

`light_bg`:

![light_bg](https://github.com/aaronriekenberg/rust-parallel/blob/main/screenshots/light_background_progress_bar.png)

`dark_bg`:

![dark_bg](https://github.com/aaronriekenberg/rust-parallel/blob/main/screenshots/dark_background_progress_bar.png)

`simple`:

![simple](https://github.com/aaronriekenberg/rust-parallel/blob/main/screenshots/simple_progress_bar.png)
