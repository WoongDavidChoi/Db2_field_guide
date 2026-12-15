# Collecting the Plans of Every SQL Statement Inside a Procedure or Function

[한국어](./routine-sql-explain.md) | **English**

SQL inside an SQL PL procedure or function is bound into a package when the routine is created.
If explain is turned on at that point, you can see the plan of every statement in the routine with db2exfmt.

## 1. Turn on the explain options

```
db2stop force
db2set DB2_SQLROUTINE_PREPOPTS="EXPLAIN ALL EXPLSNAP ALL"
db2start

db2 connect to sample
db2 "CALL SYSPROC.SET_ROUTINE_OPTS('EXPLAIN ALL')"
```

> Note: if this db2set is in place before you create the sample database with `db2sampl`, you get an error. Set it after the database is created.

Create the explain tables first if they do not exist.

```
db2 -tf $HOME/sqllib/misc/EXPLAIN.DDL
```

## 2. Create the routine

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

## 3. Find the routine's package name

```
db2 "select deps.bschema SCHEMA, procs.routinename ROUTINE, deps.bname PACKAGE, procs.valid VALID
     from sysibm.sysdependencies deps, sysibm.sysroutines procs
     where deps.dtype = 'F'        -- 'P' for a procedure
       and deps.btype = 'K'
       and procs.specificname  = deps.dname
       and procs.routineschema = deps.dschema
     order by 1,2"

SCHEMA     ROUTINE    PACKAGE      VALID
---------- ---------- ------------ -----
DB2INST1   SP_TEST    P1530506853
```

## 4. Run db2exfmt on the package

```
db2exfmt -d sample -e db2inst1 -s db2inst1 -w -1 -n P1530506853 -g -# 0 -o db2exfmt.out
```

Each SQL statement in the routine appears as its own section.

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

For a quicker way to find just a routine's package name, see [../07-sql-objects/routine-package-name.md](../07-sql-objects/routine-package-name.md).
