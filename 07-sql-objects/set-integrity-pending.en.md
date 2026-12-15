# Reproducing Set Integrity Pending

[한국어](./set-integrity-pending.md) | **English**

**Set integrity pending** is the state a table is put in when the integrity of related tables (foreign keys, MQTs, check constraints, ...) has not been verified yet.

- If a parent table goes into set integrity pending, its child tables go into the pending state too.
- The script below loads rows into a child table with `SET INTEGRITY PENDING CASCADE DEFERRED`, checks the state in SYSCAT.TABLES, and then releases it with `SET INTEGRITY ... IMMEDIATE UNCHECKED`.

Example script  
```
#!/usr/bin/ksh

DBNAME="tstv105"

set -x
db2 connect to $DBNAME

db2 "create table parent (c1 int not null, c2 char(10), constraint pk_c1 primary key(c1))"

# make child.del file to load data to child

db2 "insert into parent values (1, 'test1')"
db2 "insert into parent values (2, 'test2')"
db2 "export to child.del of del select * from parent"
db2 "delete from parent"

db2 "insert into parent values (3, 'test3')"
db2 "insert into parent values (4, 'test4')"

db2 "create table child (c1 int, c2 char(10), CONSTRAINT fk_c1 FOREIGN KEY(C1) REFERENCES PARENT ON DELETE RESTRICT)"
db2 load from child.del of del insert into child SET INTEGRITY PENDING CASCADE deferred
db2 "select * from child"

db2 "SELECT varchar(TABNAME,30) TABNAME, STATUS, ACCESS_MODE,
    SUBSTR(CONST_CHECKED,1,1) AS FK_CHECKED,
    SUBSTR(CONST_CHECKED,2,1) AS CC_CHECKED,
    SUBSTR(CONST_CHECKED,5,1) AS MQT_CHECKED,
    SUBSTR(CONST_CHECKED,6,1) AS GC_CHECKED,
    SUBSTR(CONST_CHECKED,7,1) AS STG_CHECKED,
    SUBSTR(CONST_CHECKED,8,1) AS DP_CHECKED
    FROM SYSCAT.TABLES
    WHERE TABNAME = 'CHILD'"

# this will break the dependency between parent and child.
# then, child will have the rows which dose not exist in parent.
db2 set integrity for child all immediate unchecked

db2 "SELECT varchar(TABNAME,30) TABNAME, STATUS, ACCESS_MODE,
    SUBSTR(CONST_CHECKED,1,1) AS FK_CHECKED,
    SUBSTR(CONST_CHECKED,2,1) AS CC_CHECKED,
    SUBSTR(CONST_CHECKED,5,1) AS MQT_CHECKED,
    SUBSTR(CONST_CHECKED,6,1) AS GC_CHECKED,
    SUBSTR(CONST_CHECKED,7,1) AS STG_CHECKED,
    SUBSTR(CONST_CHECKED,8,1) AS DP_CHECKED
    FROM SYSCAT.TABLES
    WHERE TABNAME = 'CHILD'"

db2 "select * from child"

db2 terminate
```
