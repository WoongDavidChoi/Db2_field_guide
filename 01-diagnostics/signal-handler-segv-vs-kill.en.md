# A Real SEGV vs. kill -11 (Db2 Signal Handler)

[한국어](./signal-handler-segv-vs-kill.md) | **English**

It is tempting to think that sending `kill -11` (SIGSEGV) to a Db2 process behaves "as if a real SEGV happened". It does not.

## A normal process vs. Db2

**1. SEGV in a normal process without a signal handler**

```
inst 1
inst 2
inst 3  <- SEGV
core dump
```

**2. A real SEGV in Db2**

```
inst 1
inst 2
inst 3  <- SEGV
  -> Db2 signal handler is called (writes diagnostics, then resets the handler to the default)
inst 3  <- the same instruction runs again, so it traps again
core dump  (this time handled by the default handler)
```

The signal handler is registered with `SA_RESTART`, so when it returns, the faulting instruction is executed again and traps at the same place. That is why the core shows the real failing location.

**3. kill -11 sent to Db2**

```
inst 1
inst 2
inst 3
  <- kill -11 arrives
  -> Db2 signal handler is called (resets the handler to the default)
inst 3  <- nothing is wrong with the instruction itself, so execution just continues
...
```

A signal sent from outside is not caused by the instruction, so running it again does not trap. In other words, `kill -11` cannot reproduce a "real SEGV".

## Checking a process's signal handlers (Solaris psig)

`psig <pid>` shows which signals are caught and with which options (Solaris; on Linux, look at the SigCgt bits in `/proc/<pid>/status`).

```
$ psig <db2sysc pid>
HUP     ignored
INT     caught  ...  SIGINFO
ILL     caught  ...  RESTART,SIGINFO
TRAP    caught  ...  RESTART,SIGINFO
ABRT    caught  ...  RESTART,SIGINFO
FPE     caught  ...  RESTART,SIGINFO
KILL    default
BUS     caught  ...  RESTART,SIGINFO
SEGV    caught  ...  RESTART,ONSTACK,SIGINFO
SYS     caught  ...  RESTART,SIGINFO
PIPE    caught  ...  RESTART,SIGINFO
USR1    caught  ...  RESTART,SIGINFO
USR2    caught  ...  RESTART,SIGINFO
TERM    ignored
```

Program-error signals such as SEGV, BUS and ILL are caught with the `RESTART` option. That is what causes the behaviour in case 2 above.
