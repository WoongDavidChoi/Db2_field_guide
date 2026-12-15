# Comparing DB2_EVALUNCOMMITTED Behavior

### 1. Normal behavior

Session 1  
```
(db2inst1@galileo) /home/db2inst1
$ db2 "select * from org"

DEPTNUMB DEPTNAME       MANAGER DIVISION   LOCATION
-------- -------------- ------- ---------- -------------
      10 Head Office        160 Corporate  New York
      15 New England         50 Eastern    Boston
      20 Mid Atlantic        10 Eastern    Washington
      38 South Atlantic      30 Eastern    Atlanta
      42 Great Lakes        100 Midwest    Chicago
      51 Plains             140 Midwest    Dallas
      66 Pacific            270 Western    San Francisco
      84 Mountain           290 Western    Denver

  8 record(s) selected.

(db2inst1@galileo) /home/db2inst1
$ db2 +c "update org set deptnumb=5 where manager=160"
DB20000I  The SQL command completed successfully.
```

Session 2  
```
(db2inst1@galileo) /home/db2inst1
$ db2 "select * from org where deptnumb >= 10 with RS"
<hang>
>>> because row lock is held due to update in session 1
```

### 2. termination and set DB2_EVALUNCOMMITTED=YES

```
db2 rollback
db2 terminate
db2 force application all
db2set DB2_EVALUNCOMMITTED=YES
db2stop; ipclean; ipclean; ipclean; db2start;
```

### 3. different behavior

Session 1  
```
(db2inst1@galileo) /home/db2inst1
$ db2 "select * from org"

DEPTNUMB DEPTNAME       MANAGER DIVISION   LOCATION
-------- -------------- ------- ---------- -------------
      10 Head Office        160 Corporate  New York
      15 New England         50 Eastern    Boston
      20 Mid Atlantic        10 Eastern    Washington
      38 South Atlantic      30 Eastern    Atlanta
      42 Great Lakes        100 Midwest    Chicago
      51 Plains             140 Midwest    Dallas
      66 Pacific            270 Western    San Francisco
      84 Mountain           290 Western    Denver

  8 record(s) selected.

(db2inst1@galileo) /home/db2inst1
$ db2 +c "update org set deptnumb=5 where manager=160"
DB20000I  The SQL command completed successfully.
```

Session 2  
```
(db2inst1@galileo) /home/db2inst1
$ db2 "select * from org where deptnumb >= 10 with RS"

DEPTNUMB DEPTNAME       MANAGER DIVISION   LOCATION
-------- -------------- ------- ---------- -------------
      15 New England         50 Eastern    Boston
      20 Mid Atlantic        10 Eastern    Washington
      38 South Atlantic      30 Eastern    Atlanta
      42 Great Lakes        100 Midwest    Chicago
      51 Plains             140 Midwest    Dallas
      66 Pacific            270 Western    San Francisco
      84 Mountain           290 Western    Denver

  7 record(s) selected.

>>> Even though there is lock in session 1, the data is retrived.
```

The important thing is that this select is based on uncommited data.  
This means it is NOT previous committed data(10), BUT current uncommitted data(5).  
```
(Since the first record is not read since DEPTNUMB is 5)
```

<http://pic.dhe.ibm.com/infocenter/db2luw/v9r7/topic/com.ibm.db2.luw.admin.perf.doc/doc/c0011218.html>
