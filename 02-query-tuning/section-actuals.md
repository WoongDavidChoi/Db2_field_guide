# Section actuals 수집

**한국어** | [English](./section-actuals.en.md)

db2exfmt의 일반 explain은 **추정치**만 보여 줍니다. 실제로 각 연산자에서 몇 건이 나왔는지(actuals)를 보려면 activity event monitor로 섹션과 실행 통계를 같이 수집합니다.
통계가 실제 데이터와 맞지 않아 plan이 잘못 선택되는 경우를 찾을 때 유용합니다.

## 1. workload와 activity event monitor 만들기

대상 애플리케이션 이름으로 workload를 만들고, 섹션과 값까지 수집하도록 설정합니다. 아래는 CLP(`db2bp`)에서 실행한 SQL을 대상으로 한 예입니다.

```
db2 "create workload myworkload applname ('db2bp') collect activity data with details, section and values"
db2 "create event monitor actevmon for activities write to table"
db2 "set event monitor actevmon state 1"
```

## 2. 문제 SQL 실행

```
# 여기서 문제 SQL 실행
```

## 3. 수집 종료와 정리

```
db2 "set event monitor actevmon state 0"
db2 drop event monitor actevmon
db2 alter workload myworkload disable
db2 drop workload myworkload
```

## 4. 결과 테이블 export

event monitor가 만든 다섯 개 테이블을 export해서 보관하거나 분석에 씁니다.

```
$ db2 list tables
Table/View                      Schema          Type
------------------------------- --------------- -----
ACTIVITYMETRICS_ACTEVMON        DB2INST1        T
ACTIVITYSTMT_ACTEVMON           DB2INST1        T
ACTIVITYVALS_ACTEVMON           DB2INST1        T
ACTIVITY_ACTEVMON               DB2INST1        T
CONTROL_ACTEVMON                DB2INST1        T

db2 "export to ACTIVITYMETRICS_ACTEVMON.del of del select * from ACTIVITYMETRICS_ACTEVMON"
db2 "export to ACTIVITYSTMT_ACTEVMON.del of del select * from ACTIVITYSTMT_ACTEVMON"
db2 "export to ACTIVITYVALS_ACTEVMON.del of del select * from ACTIVITYVALS_ACTEVMON"
db2 "export to ACTIVITY_ACTEVMON.del of del select * from ACTIVITY_ACTEVMON"
db2 "export to CONTROL_ACTEVMON.del of del select * from CONTROL_ACTEVMON"
```

다 쓴 테이블은 지웁니다.

```
db2 drop table ACTIVITYMETRICS_ACTEVMON
db2 drop table ACTIVITYSTMT_ACTEVMON
db2 drop table ACTIVITYVALS_ACTEVMON
db2 drop table ACTIVITY_ACTEVMON
db2 drop table CONTROL_ACTEVMON
```

## 5. actuals가 들어간 plan 보기

수집된 activity로 `EXPLAIN_FROM_ACTIVITY`를 호출하고 db2exfmt로 포맷하면, 연산자마다 추정 행 수와 실제 행 수가 함께 나옵니다. 쿼리 하나만 빠르게 보려면 `db2caem` 도구도 같은 일을 해 줍니다.

```
db2caem -d <dbname> -st "<SQL 문장>"
```

> DPF 환경에서는 coordinator 파티션(보통 0번)에서 수집하면 됩니다.
