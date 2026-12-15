# 코어 덤프 활성화와 FODC 덤프 경로 설정

**한국어** | [English](./core-dump-setup.en.md)

Db2가 trap으로 죽었을 때 분석 가능한 코어 파일을 남기려면 OS와 Db2 양쪽 설정이 모두 맞아야 합니다.
아래는 IBM technote 내용을 실무 순서대로 요약한 것입니다. 원문: [How are coredumps enabled if requested by DB2 Support?](http://www-01.ibm.com/support/docview.wss?uid=swg21499458)

## 1. OS 설정

### AIX: full core 켜기 (root)

```
chdev -l sys0 -a fullcore=true
lsattr -D -c sys -a fullcore -H
```

### 인스턴스 소유자의 core 크기 제한을 unlimited로

```
ulimit -c unlimited
ulimit -aS    # soft limit 확인
ulimit -aH    # hard limit 확인
```

- hard limit은 AIX에서는 root로 `/etc/security/limits`, Linux에서는 `/etc/security/limits.conf`에서 바꿉니다.
- `.profile`에도 넣어 두어야 재로그인 후에도 유지됩니다.
- db2fmp의 ulimit은 인스턴스를 기동한 사용자에게서 상속됩니다. root로 기동하는 환경이라면 root 쪽 설정도 확인합니다.

## 2. Db2 설정

### 덤프 경로(DUMPDIR) 지정

```
# 영구 설정 (인스턴스 재기동 필요)
db2set DB2FODC=DUMPDIR=<path>
db2stop
db2start

# 즉시 적용 (인스턴스 재기동 전까지만 유효)
db2pdcfg -fodc DUMPDIR=<path>
```

### core 크기 제한과 현재 설정 확인

```
db2set DB2FODC="CORELIMIT=unlimited"
db2stop; db2start

db2pdcfg -fodc
#  Dump directory for large objects (DUMPDIR)= /home/db2inst1/sqllib/db2dump
#  Dump Core files (DUMPCORE)= AUTO
#  Current hard core file size limit = Unlimited
#  Current soft core file size limit = Unlimited
```

### 상황별 옵션

- **db2fmp crash 분석**: `db2set DB2_ROUTINE_DUMPCORE=ON` 후 재기동
- **db2wdog crash 분석**: db2wdog은 root로 기동되므로 core가 DUMPDIR이 아니라 `/core`에 생깁니다. 공간이 부족하면 큰 파일시스템으로 심볼릭 링크를 걸어 둡니다.

```
ln -s /tmp/core /core     # /tmp/core는 디렉터리가 아니라 파일 이름
```

## 3. 코어 수집 (AIX)

```
snapcore -d /tmp <core 파일 경로> <core를 만든 실행 파일>
# 예: snapcore -d /tmp ~/sqllib/db2dump/<pid>.000.core/core ~/sqllib/adm/db2sysc
# db2fmp crash라면 실행 파일은 ~/sqllib/adm/db2fmp
```

`/tmp`에 `snapcore_*.pax`가 생깁니다. `db2support /tmp -d <dbname> -g -s`로 만든 db2support.zip과 함께 전달합니다.

snapcore가 왜 필요한지는 [aix-snapcore.md](aix-snapcore.md)에 정리했습니다.
