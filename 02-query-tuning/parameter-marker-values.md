# 실행된 SQL의 parameter marker 값 찾기

**한국어** | [English](./parameter-marker-values.en.md)

parameter marker(`?`)를 쓰는 SQL이 느릴 때, 실제로 어떤 값이 들어왔는지 알아야 같은 조건으로 재현할 수 있습니다.
패키지 캐시에는 **가장 오래 걸린 실행의 입력 값**이 남아 있습니다.

참고 technote: <https://www.ibm.com/support/pages/node/6198433>

## 1. STMTID 찾기

패키지 캐시의 항목은 시간이 지나면 밀려나므로, SQL이 실행된 직후에 확인하는 것이 좋습니다.

```
$ db2 "select executable_id, STMTID, planid, varchar(STMT_TEXT,50) as STMT_TEXT
       FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL,NULL,NULL,-1))
       WHERE STMT_TEXT like '%FROM employee e%'"

EXECUTABLE_ID                                                       STMTID               PLANID               STMT_TEXT
...
x'0100000000000000900100000000000000000000020020210303005853159978' -72936601112178188   -2668015987404168112 SELECT e.empno, e.lastname, d.deptna
```

여기서 STMTID는 `-72936601112178188`입니다. db2mon 리포트의 상위 SQL 목록에서도 STMTID를 얻을 수 있습니다.

## 2. STMTID로 parameter marker 값 확인

```
$ db2 "select executable_id, STMTID, PLANID, STMT_TEXT,
              XMLPARSE(DOCUMENT max_coord_stmt_exec_time_args) max_coord_stmt_exec_time_args
       FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL,NULL,NULL,-1))
       WHERE STMTID='-72936601112178188'"
```

결과의 XML (보기 좋게 줄을 나눔):

```
<max_coord_stmt_exec_time_args xmlns="http://www.ibm.com/xmlns/prod/db2/mon" release="11010202">
  <max_coord_stmt_exec_time_arg>
    <stmt_value_index>1</stmt_value_index>
    <stmt_value_isreopt id="0">no</stmt_value_isreopt>
    <stmt_value_isnull id="0">no</stmt_value_isnull>
    <stmt_value_type>CHAR</stmt_value_type>
    <stmt_value_data>000060</stmt_value_data>
  </max_coord_stmt_exec_time_arg>
  <max_coord_stmt_exec_time_arg>
    <stmt_value_index>2</stmt_value_index>
    <stmt_value_isreopt id="0">no</stmt_value_isreopt>
    <stmt_value_isnull id="0">no</stmt_value_isnull>
    <stmt_value_type>DECIMAL</stmt_value_type>
    <stmt_value_data>+0050000.00</stmt_value_data>
  </max_coord_stmt_exec_time_arg>
</max_coord_stmt_exec_time_args>
```

| 항목 | 의미 |
| --- | --- |
| `stmt_value_index` | 몇 번째 parameter marker인지 |
| `stmt_value_type` | 데이터 타입 |
| `stmt_value_data` | 값 |

예제에서는 첫 번째 값이 CHAR `'000060'`, 두 번째 값이 DECIMAL `50000`입니다.

## 3. 같은 값으로 재현하기 (db2batch)

리터럴을 넣은 SQL과 parameter marker SQL은 plan이 다를 수 있으므로, parameter marker 그대로 값을 넣어 실행하는 편이 정확합니다. db2batch의 `--#PARAM`을 씁니다.

```
$ cat db2batch.param.in
--#BGBLK 1
--#PARAM '000060'
--#PARAM 50000
SELECT e.empno,
       e.lastname,
       d.deptname
FROM employee e,
     department d
WHERE e.workdept = d.deptno
  AND d.mgrno = ?
  AND e.salary > ?;
--#EOBLK

$ db2batch -d sample -f db2batch.param.in -i complete -o r 0 p 5 -r db2batch_param.out
```

- `--#BGBLK 1`: 블록을 1번 반복
- `--#PARAM`: parameter marker 순서대로 한 줄에 하나씩
