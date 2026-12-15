# db2fodc -cpu full에서 CPU 상위 EDU 찾기

**한국어** | [English](./db2fodc-cpu-full-top-edus.en.md)

`db2fodc -cpu full` 결과에는 `db2pd -edus` 출력이 없습니다. 대신 다음 순서로 CPU를 많이 쓴 에이전트를 찾을 수 있습니다.

1. `FODC_Cpu_<timestamp>/FODC_Perf_<timestamp>/` 아래의 `StackTrace.*` 파일을 엽니다.
2. 파일 안에서 아래 문구를 찾습니다.

   ```
   List of 100 top db2agent (db2ag*) EDUs having most CPU usage in an interval of 30 seconds:
   ```

3. 여기 나온 EDU ID로 application snapshot을 찾아, 어떤 애플리케이션과 SQL인지 확인합니다.

## 참고: db2cos_threshold의 vmstat 수집 부분

`db2fodc -cpu`가 호출하는 `sqllib/bin/db2cos_threshold` 스크립트를 보면 OS별로 1초 간격 vmstat을 수집합니다.

```
if [ "$OSN" = "AIX" ] ; then
   vmstat -l -t 1 $duration_sec
elif [ "$OSN" = "Linux" ] ; then
   vmstat -a 1 $duration_sec
elif [ "$OSN" = "HP-UX" ] || [ "$OSN" = "SunOS" ] ; then
   vmstat -S 1 $duration_sec
fi
```
