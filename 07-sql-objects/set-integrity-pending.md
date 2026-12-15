# Set integrity pending 재현

**한국어** | [English](./set-integrity-pending.en.md)

```
set Integrity pending
```

- 여러 개의 table들이 연관되어 있는데, (e.g foreign key, MQT, check constraint...) 그것들의 integrity(고결성?)가 정확히 정리되지 않아서 생기는 pending 상태

- 기본적으로 parent table이 pending 상태가 되면 child table들도 같이 pending 상태가 됩니다.

example code  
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
