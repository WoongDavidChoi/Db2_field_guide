# Explain: db2exfmt와 패키지 캐시에서 access plan 얻기

**한국어** | [English](./explain-and-access-plan.en.md)

## 1. Explain 테이블 만들기 (한 번만)

```
db2 connect to <dbname>
db2 -tf $HOME/sqllib/misc/EXPLAIN.DDL
```

## 2. SQL을 직접 explain하기

SQL을 실행하지 않고 plan만 만들려면 explain mode를 `EXPLAIN`으로 둡니다.

```
db2 set current explain mode explain
# 여기서 분석할 SQL 실행 (실제로 실행되지는 않고 plan만 저장됨)
db2 set current explain mode no

db2exfmt -d <dbname> -g TIFC -w -1 -n % -s % -# 0 -o <name>.db2exfmt
```

explain 테이블이 특정 스키마에 있다면 `-e <schema>`를 붙입니다.

```
db2exfmt -d <dbname> -e <schemaname> -g TIFC -w -1 -n % -s % -# 0 -o <name>.db2exfmt
```

## 3. 이미 실행된 SQL의 plan을 패키지 캐시에서 꺼내기 (EXPLAIN_FROM_SECTION)

문제가 된 SQL이 이미 실행되었다면, 다시 explain하는 것보다 **실제로 실행된 섹션**의 plan을 보는 것이 정확합니다. 패키지 캐시에 남아 있는 동안만 가능합니다.

### 3-1. executable_id 찾기

SQL 텍스트의 고유한 일부로 검색합니다. 대소문자를 구분합니다.

```
$ db2 "select * from employee"

$ db2 "SELECT INSERT_TIMESTAMP, executable_id, VARCHAR(STMT_TEXT, 200) AS TEXT
       FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL, NULL, NULL, -1)) AS T
       WHERE stmt_text LIKE '%select%employee'"

INSERT_TIMESTAMP           EXECUTABLE_ID                                                       TEXT
-------------------------- ------------------------------------------------------------------- ----------------------
2019-01-05-02.22.01.217841 x'0100000000000000010000000000000000000000020020190105022201217842' select * from employee
```

db2mon 리포트에도 상위 SQL의 executable_id와 stmtid가 나오므로 거기서 가져와도 됩니다.

### 3-2. EXPLAIN_FROM_SECTION 호출

```
$ db2 "call EXPLAIN_FROM_SECTION(x'0100000000000000010000000000000000000000020020190105022201217842', 'M', NULL, 0, 'DB2INST1', ?, ?, ?, ?, ?)"

  Value of output parameters
  --------------------------
  Parameter Name  : EXPLAIN_SCHEMA
  Parameter Value : DB2INST1

  Parameter Name  : EXPLAIN_REQUESTER
  Parameter Value : DB2INST1

  Parameter Name  : EXPLAIN_TIME
  Parameter Value : 2019-01-05-02.25.17.842069

  Parameter Name  : SOURCE_NAME
  Parameter Value : SQLC2O27

  Parameter Name  : SOURCE_SCHEMA
  Parameter Value : NULLID

  Return Status = 0
```

- 두 번째 인자 `'M'`은 메모리(패키지 캐시)에서 섹션을 찾으라는 뜻입니다.
- 다섯 번째 인자는 explain 테이블이 있는 스키마입니다.

### 3-3. db2exfmt로 포맷

```
db2exfmt -d sample -g TIC -w -1 -n % -s % -# 0 -o exfmt_from_section.out
```

## 참고

- [Investigating query performance using Explain information obtained from a section](https://www.ibm.com/docs/en/db2/11.5?topic=gcsei-example-investigating-query-performance-using-explain-information-obtained-from-section)
- 실행 시점의 실제 행 수(actuals)까지 보려면 [section-actuals.md](section-actuals.md)
