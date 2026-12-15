# Lockname 해석

**한국어** | [English](./lockname-decoding.en.md)

db2diag.log, deadlock event monitor, `db2pd -locks` 등에는 lock이 16진수 lockname으로만 나옵니다.
lockname을 읽으면 어떤 테이블의 어떤 행에 걸린 lock인지 알 수 있습니다.

## 1. 구조 (row lock 기준)

```
0002 000E 0000 000005C0 0004 52
tbsp tbl  part page#    slot type
```

| 부분 | 크기 | 예 | 의미 |
| --- | --- | --- | --- |
| tablespace ID | 2바이트 | `0002` | 테이블스페이스 ID |
| table ID | 2바이트 | `000E` | 테이블(오브젝트) ID |
| RID | 8바이트 | `0000 000005C0 0004` | 파티션 ID(2) + 페이지 번호(4) + 슬롯 번호(2) |
| lock type | 1바이트 | `52` | `52`='R' row lock, `54`='T' table lock, `43`='C' catalog cache lock 등 |

위 예는 테이블스페이스 2, 테이블 14(0x0E), 페이지 0x5C0, 슬롯 4의 row lock입니다.

> 11.5에서 확인해 보면 RID 부분의 배치가 위 그림과 다르게 나오는 경우가 있습니다(아래 예처럼 행 번호가 앞쪽에 옴). 버전에 따라 직접 계산하기보다 아래 2번의 함수로 확인하는 것이 안전합니다.

## 2. MON_FORMAT_LOCK_NAME으로 해석하기

직접 계산하지 않아도 Db2가 lockname을 풀어 줍니다.

```
$ db2 "SELECT SUBSTR(NAME,1,20) AS NAME, SUBSTR(VALUE,1,50) AS VALUE
       FROM TABLE(MON_FORMAT_LOCK_NAME('02000600050000000000000052')) AS LOCK"

NAME                 VALUE
-------------------- ------------------------------
LOCK_OBJECT_TYPE     ROW
ROWID                5
DATA_PARTITION_ID    0
PAGEID               0
TBSP_NAME            USERSPACE1
TABSCHEMA            DB2INST1
TABNAME              DTST

  7 record(s) selected.
```

## 3. 예: deadlock event monitor 출력에서

```
  Lock Name       : 0x02000600050000000000000052
  Table of lock waited on      : DTST
  Schema of lock waited on     : DB2INST1
  Tablespace of lock waited on : USERSPACE1
  Type of lock: Row
  Mode of lock: X   - Exclusive
  Mode application requested on lock: X   - Exclusive
  Lock object name: 5
  Deadlocked Statement:
    Text     : update dtst set c2=? where c1=?
  List of Locks:
      Lock Name                   : 0x02000600040000000000000052
      Object Type                 : Row
      Mode                        : X   - Exclusive

      Lock Name                   : 0x02000600000000000000000054
      Object Type                 : Table
      Mode                        : IX  - Intent Exclusive
```

- `...52`로 끝나는 것은 row lock, `...54`로 끝나는 것은 table lock입니다.
- 같은 테이블(`0200 0600`)에 row lock X와 table lock IX가 함께 잡혀 있는 전형적인 모습입니다.
- `Lock object name`(5)이 MON_FORMAT_LOCK_NAME의 ROWID와 같습니다.
