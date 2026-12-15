# Deadlock technote Scratchpad & Test Cases

TECHNOTE DEADLOCK
<http://www-01.ibm.com/support/docview.wss?uid=swg21321787>  

1. db2 "select EVMONNAME from syscat.EVENTMONITORS"
2. db2evmon -db <dbname> -evm <deadlock EVMONNAME from the 1st query> > db2evmon.<EVMONNAME>.`date +'%Y-%m-%d-%H.%M.%S'`
(e.g. db2evmon -db sample -evm DB2DETAILDEADLOCK > db2evm.DB2DETAILDEADLOCK.`date +'%Y-%m-%d-%H.%M.%S'`)


### 1. Reproduction scenario

In any session  

```
db2 connect to tstv97
db2 "create table deadlocktst1 (c1 int, c2 char(10))"
db2 "create table deadlocktst2 (c1 int, c2 char(10))"
db2 "insert into deadlocktst1 values (1, 'test1')"
db2 "insert into deadlocktst1 values (2, 'test2')"
db2 "insert into deadlocktst2 values (1, 'test1')"
db2 "insert into deadlocktst2 values (2, 'test2')"
```

In A session  
```
db2 +c "update deadlocktst1 set c1=3 where c1=1"
```

In B session  
```
db2 +c "update deadlocktst2 set c1=3 where c1=1"
```

In A session  
```
db2 +c "update deadlocktst2 set c1=4 where c1=2"
>>>>> There is no way to know how that row (c1 c2) will be changed, so this session hits the lock during the scan.
```

In B session  
```
db2 +c "update deadlocktst1 set c1=4 where c1=2"
```

And either A, B session, the following error message will be shown.  
```
$ db2 +c "update deadlocktst1 set c1=4 where c1=2"
DB21034E  The command was processed as an SQL statement because it was not a
valid Command Line Processor command.  During SQL processing it returned:
SQL0911N  The current transaction has been rolled back because of a deadlock
or timeout.  Reason code "2".  SQLSTATE=40001
>>>>> deadlock
```

### 2. field script

#### 2-1. DB2DETAILDEADLOCK Event monitor

```
db2 "select EVMONNAME from syscat.EVENTMONITORS"
db2evmon -db tstv97 -evm DB2DETAILDEADLOCK
```

#### 2-2. CREATE EVENT MONITOR <evmonname> FOR LOCKING

2-2-1. set collection environment  
```
db2 "CREATE EVENT MONITOR lockevmon FOR LOCKING WRITE TO UNFORMATTED EVENT TABLE "
db2 "SET EVENT MONITOR lockevmon STATE 1"
db2 "ALTER WORKLOAD SYSDEFAULTUSERWORKLOAD COLLECT DEADLOCK DATA WITH HISTORY"
db2 "update db cfg for tstv97 using mon_deadlock hist_and_values"
```

2-2-2. rerun the timeout workload which causes timeout  
A session  
```
(db2inst1@aixhost) /data1/db2inst1/locktst
$ db2 +c "update deadlocktst1 set c1=3 where c1=1"
DB20000I  The SQL command completed successfully.
(db2inst1@aixhost) /data1/db2inst1/locktst
$ db2 +c "update deadlocktst2 set c1=4 where c1=2"
DB20000I  The SQL command completed successfully.
```

B session  
```
(db2inst1@aixhost) /data1/db2inst1/locktst
$ db2 +c "update deadlocktst2 set c1=3 where c1=1"
DB20000I  The SQL command completed successfully.
(db2inst1@aixhost) /data1/db2inst1/locktst
$ db2 +c "update deadlocktst1 set c1=4 where c1=2"
DB21034E  The command was processed as an SQL statement because it was not a
valid Command Line Processor command.  During SQL processing it returned:
SQL0911N  The current transaction has been rolled back because of a deadlock
or timeout.  Reason code "2".  SQLSTATE=40001
```

2-2-3. format data to readable form  
```
 - To format data, one of the following three tools can be used.
 .  db2evmonfmt tool for reading event monitor data
   http://www-01.ibm.com/support/knowledgecenter/SSEPGG_9.7.0/com.ibm.db2.luw.admin.mon.doc/doc/c0053977.html?lang=en

cd $HOME/sqllib/samples/java/jdbc
$HOME/sqllib/java/jdk64/bin/javac db2evmonfmt.java
(if db2jcct error : export LIBPATH=/home/db2inst1/sqllib/lib64:$LIBPATH)
$HOME/sqllib/java/jdk64/bin/java db2evmonfmt -d tstv97 -ue lockevmon -ftext -hours 1 -type DEADLOCK

 . EVMON_FORMAT_UE_TO_TABLES procedure - move an XML document to relational tables
   http://www-01.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.sql.rtn.doc/doc/r0054910.html?cp=SSEPGG_10.5.0%2F3-6-1-3-10-0&lang=en

 . EVMON_FORMAT_UE_TO_XML table function - convert unformatted events to XML
   http://www-01.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.sql.rtn.doc/doc/r0054909.html?cp=SSEPGG_10.5.0%2F3-6-1-3-10-1&lang=en
```

### 3. Technote description

From version v97 to v105, the new approaches are introduced by CREATE EVENT MONITOR FOR LOCKING.  
This event monitor will collect the locking-related such as lock wait, lock timeout and deadlocks.  
To acquire information of deadlock event(SQLCODE -911 RC 2), it is required to set the collection environment,  
```
rerun the workload which causes deadlock and then format the data to readable form.
```

### 1. set collection environment

```
 - After finishing the following steps, data will be piled up in the event monitor table. The workload in which the deadlock occurs should be known before this setting.
 a. CREATE EVENT MONITOR <evmonname> FOR LOCKING WRITE TO UNFORMATTED EVENT TABLE
 b. SET EVENT MONITOR <evmonname> STATE 1
 c. ALTER WORKLOAD <workloadname> COLLECT DEADLOCK DATA WITH HISTORY
 d. update db cfg for <dbname> using mon_deadlock hist_and_values
```

### 2. rerun the timeout workload which causes timeout

### 3. format data to readable form
To format data, one of the following three tools can be used.

 . db2evmonfmt tool for reading event monitor data.  
   http://www-01.ibm.com/support/knowledgecenter/SSEPGG_9.7.0/com.ibm.db2.luw.admin.mon.doc/doc/c0053977.html?lang=en

 . EVMON_FORMAT_UE_TO_TABLES procedure - move an XML document to relational tables
   http://www-01.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.sql.rtn.doc/doc/r0054910.html?cp=SSEPGG_10.5.0%2F3-6-1-3-10-0&lang=en

 . EVMON_FORMAT_UE_TO_XML table function - convert unformatted events to XML
   http://www-01.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.sql.rtn.doc/doc/r0054909.html?cp=SSEPGG_10.5.0%2F3-6-1-3-10-1&lang=en


## Old way: still not deprecated - more simple and user friendly: db2evmon

```
db2evmon -db <dbname> -evm DB2DETAILDEADLOCK > db2evmon.db.<dbname>.evm.DB2DETAILDEADLOCK

db2evmon -db tstv111 -evm DB2DETAILDEADLOCK > db2evmon.db.tstv111.evm.DB2DETAILDEADLOCK

one tip! - deadlock is not written in db2diag.log.
```

deadlock message example:  

```
2025-03-03-13.02.18.591186-300 E635685A1377         LEVEL: Warning
PID     : 12714158             TID : 141880         PROC : db2sysc 0
INSTANCE: db2inst1              NODE : 000           DB   : MYDB
APPHDL  : 0-52605              APPID: x.x.x.x.52506.250303175845
UOWID   : 9442                 ACTID: 5
AUTHID  : DB2INST1              HOSTNAME: dbhost
EDUID   : 141880               EDUNAME: db2agent (MYDB) 0
FUNCTION: DB2 UDB, database monitor, sqmLockEvents::collectLockEvent, probe:437
MESSAGE : ADM5506W  The current unit of work was involved in an unresolved
          contention for use of an object. The type of the event is:
          "Deadlock". The identifier of the lock on which this event happened
          is: "00920108000002A264F3000152". The timestamp of the event is:
          "2025-03-03-13.02.18.590990". The identifier of the member at which
          the event happened, and the identifier of the event is: "675". The
          affected application is named "db2jcc_application" The application is
          associated with the workload named "SYSDEFAULTUSERWORKLOAD". The
          application identifier is: "x.x.x.x.52506.250303175845". The
          identifier of the member on which the application is running is: "0".
          The role that this application plays with respect to this lock is:
          "Victim".
```
