# Mini Shell

A Unix shell with job control, built while working through 
*Computer Systems: A Programmer's Perspective* (CSAPP, Ch. 8).

## What it does

- Executes foreground and background processes (`&` operator)
- Built-in commands: `jobs`, `fg`, `bg`, `quit`
- Job control: suspend (`Ctrl-Z`), resume, terminate (`Ctrl-C`)
- Signals forwarded to the entire process group, not just the process
- Race-free job list management via signal masking around `fork()`
- `SIGCHLD` handler reaps zombies and handles all termination cases:
  normal exit, failed exec, signal termination, and stop

## Implementation notes

`waitfg` blocks using `sigsuspend` rather than busy-waiting.
Signal masks are set before `fork()` and restored in the child
to prevent races between job list updates and signal delivery.

## Build
```bash
make
./tsh
```

Tested on Mac. Should work on any POSIX-compliant system.