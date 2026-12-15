# Windows 성능 데이터 수집

**한국어** | [English](./windows-perf-data-collection.en.md)

Windows에서 CPU 사용률이 높거나 성능이 나쁠 때 Db2 support에 보낼 데이터를 모으는 방법입니다.
참고 technote: <https://www.ibm.com/support/pages/node/1284136>

## 1. 1분 간격으로 세 번 수집

관리자 권한 Db2 명령 창에서 실행합니다. 파일 이름에 날짜와 시간이 들어가도록 `%DATE%`, `%TIME%`를 씁니다.

```
db2 connect to <dbname>

typeperf -sc 15 -si 1 "\process(*)\% User Time" "\thread(*)\% User Time" -f BIN -o typeperf_"%DATE:/=_%_%TIME::=-%".blg
db2pd -eve > db2pd_eve_"%DATE:/=_%_%TIME::=-%".out
db2pd -stack all
db2 -tvf db2mon.sql > db2mon_"%DATE:/=_%_%TIME::=-%".out
```

위 네 줄을 1분 간격으로 세 번 반복합니다.

- `typeperf`: 프로세스별, 스레드별 CPU 사용률 (`.blg`는 Windows 성능 모니터로 엽니다)
- `db2pd -eve`: EDU, 에이전트, 애플리케이션 정보
- `db2pd -stack all`: 모든 EDU의 스택
- `db2mon.sql`: Db2 내부 지표 (`sqllib/samples/perf`에 있음. 자세한 내용은 [db2mon.md](db2mon.md))

## 2. 스택 파일 포맷

`db2pd -stack all`은 현재 디렉터리가 아니라 **DIAGPATH**에 파일을 만듭니다. Windows에서는 바이너리 형식(`<PID>.<TID>.stack.bin`)이라 `db2xprt`로 포맷해야 읽을 수 있습니다.

```
db2xprt 4194320.000.stack.bin 4194320.000.stack.fmt
```

나머지 출력 파일은 명령을 실행한 현재 디렉터리에 생깁니다. DIAGPATH 위치는 `db2 get dbm cfg | find "DIAGPATH"`로 확인합니다.
