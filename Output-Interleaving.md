No parallel execution command would be complete without a long discussion of output interleaving.  :)

# What does the competition do?

## `xargs`

From the [xargs man page](https://man7.org/linux/man-pages/man1/xargs.1.html), when run with the `-P` option to enable parallel processes:

```
     Please note that it is up to the called processes to
     properly manage parallel access to shared resources.  For
     example, if more than one of them tries to print to
     stdout, the output will be produced in an indeterminate
     order (and very likely mixed up) unless the processes
     collaborate in some way to prevent this.  Using some kind
     of locking scheme is one way to prevent such problems.  In
     general, using a locking scheme will help ensure correct
     output but reduce performance. 
```

## `gnu parallel`


# What does rust-parallel do?