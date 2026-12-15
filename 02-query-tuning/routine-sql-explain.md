# 프로시저/함수 안의 SQL plan 모두 수집하기

**한국어** | [English](./routine-sql-explain.en.md)

SQL PL 프로시저나 함수 안의 SQL은 루틴이 만들어질 때 패키지로 bind됩니다.
이때 explain 옵션을 켜 두면 루틴 안의 모든 SQL plan을 db2exfmt로 볼 수 있습니다.

## 1. explain 옵션 켜기

```
db2stop force
db2set DB2_SQLROUTINE_PREPOPTS="EXPLAIN ALL EXPLSNAP ALL"
db2start

db2 connect to sample
db2 "CALL SYSPROC.SET_ROUTINE_OPTS('EXPLAIN ALL')"
```

> 주의: 이 db2set을 먼저 설정한 상태에서 `db2sampl`로 샘플 DB를 만들면 에러가 납니다. DB를 만든 뒤에 설정하세요.

explain 테이블이 없다면 먼저 만듭니다.

```
db2 -tf $HOME/sqllib/misc/EXPLAIN.DDL
```

## 2. 루틴 만들기

```
$ cat func.db2
create function sp_test(v_empno char(8))
returns decimal(9)
begin
    declare v_salary decimal(9);
    declare v_increase decimal(9);

    select salary into v_salary
    from   employee
    where  empno = v_empno;

    select 100000 into v_increase from sysibm.sysdummy1;

    return v_salary + v_increase;
end
@

$ db2 -td@ -f func.db2
DB20000I  The SQL command completed successfully.
```

## 3. 루틴의 패키지 이름 찾기

```
db2 "select deps.bschema SCHEMA, procs.routinename ROUTINE, deps.bname PACKAGE, procs.valid VALID
     from sysibm.sysdependencies deps, sysibm.sysroutines procs
     where deps.dtype = 'F'        -- 프로시저라면 'P'
       and deps.btype = 'K'
       and procs.specificname  = deps.dname
       and procs.routineschema = deps.dschema
     order by 1,2"

SCHEMA     ROUTINE    PACKAGE      VALID
---------- ---------- ------------ -----
DB2INST1   SP_TEST    P1530506853
```

## 4. 패키지 이름으로 db2exfmt

```
db2exfmt -d sample -e db2inst1 -s db2inst1 -w -1 -n P1530506853 -g -# 0 -o db2exfmt.out
```

루틴 안의 SQL이 각각 하나의 섹션으로 나옵니다.

```
---------------- STATEMENT 8  SECTION 1 ----------------
Original Statement:
------------------
select SALARY into :HV00009 :HI00009
from EMPLOYEE
where EMPNO = :HV00008 :HI00008
...
---------------- STATEMENT 12  SECTION 2 ----------------
Original Statement:
------------------
select 100000 into :HV00010 :HI00010
from SYSIBM.SYSDUMMY1
```

루틴의 패키지 이름만 빠르게 찾는 다른 방법은 [../07-sql-objects/routine-package-name.md](../07-sql-objects/routine-package-name.md)를 참고하세요.
