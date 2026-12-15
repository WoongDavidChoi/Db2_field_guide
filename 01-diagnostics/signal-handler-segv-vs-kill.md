# 실제 SEGV와 kill -11의 차이 (Db2 시그널 핸들러)

**한국어** | [English](./signal-handler-segv-vs-kill.en.md)

`kill -11`(SIGSEGV)을 Db2 프로세스에 보내면 "실제로 SEGV가 난 것처럼" 처리되리라 생각하기 쉽지만, 동작이 다릅니다.

## 일반 프로세스 vs Db2

**1. 시그널 핸들러가 없는 일반 프로세스에서 SEGV**

```
inst 1
inst 2
inst 3  <- SEGV
core dump
```

**2. Db2에서 실제 SEGV**

```
inst 1
inst 2
inst 3  <- SEGV
  -> Db2 시그널 핸들러 호출 (진단 정보를 남기고 핸들러를 기본값으로 되돌림)
inst 3  <- 같은 명령을 다시 실행하므로 또 SEGV
core dump  (이번에는 기본 핸들러가 처리)
```

시그널 핸들러가 `SA_RESTART`로 등록되어 있어서, 핸들러가 끝나면 문제의 명령이 다시 실행되고 같은 위치에서 다시 trap이 납니다. 그래서 코어에는 실제 문제 위치가 남습니다.

**3. Db2에 kill -11**

```
inst 1
inst 2
inst 3
  <- kill -11 도착
  -> Db2 시그널 핸들러 호출 (핸들러를 기본값으로 되돌림)
inst 3  <- 명령 자체에는 문제가 없으므로 그냥 계속 실행
...
```

외부에서 보낸 시그널은 명령 실행 때문에 생긴 것이 아니므로, 다시 실행해도 trap이 나지 않습니다. 따라서 `kill -11`로는 "실제 SEGV 상황"을 재현할 수 없습니다.

## 프로세스의 시그널 핸들러 확인 (Solaris psig)

어떤 시그널을 어떤 옵션으로 잡고 있는지는 `psig <pid>`로 볼 수 있습니다 (Solaris; Linux에서는 `/proc/<pid>/status`의 SigCgt 비트로 확인).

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

SEGV, BUS, ILL 등 프로그램 오류 계열 시그널이 `RESTART` 옵션으로 잡혀 있는 것을 확인할 수 있습니다. 위 2번의 동작이 이 때문입니다.
