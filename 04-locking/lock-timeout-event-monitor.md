# Locking event monitor Scratchpad & Test Cases

## TECHNOTE LOCKTIMEOUT

OLD WAY
db2set DB2_CAPTURE_LOCKTIMEOUT=ON

TECHNOTE LOCKTIMEOUT
<http://www-01.ibm.com/support/docview.wss?uid=swg21322231>  

As of v97 / v98 / v101 or v105  

From version v97 to v105, the new approaches are introduced by CREATE EVENT MONITOR FOR LOCKING.  
This event monitor will collect the locking-related such as lock wait, lock timeout and deadlocks.  
To acquire information of lock timeout event(SQLCODE -911 RC 68), it is required to set the collection environment,  
```
rerun the workload which causes timeout and then format the data to readable form.
```

### 1. set collection environment

```
 - After finishing the following steps, data will be piled up in the event monitor table. The workload in which the timeout occurs should be known before this setting.
 a. CREATE EVENT MONITOR <evmonname> FOR LOCKING WRITE TO UNFORMATTED EVENT TABLE
 b. SET EVENT MONITOR <evmonname> STATE 1
 c. ALTER WORKLOAD <workloadname> COLLECT LOCK TIMEOUT DATA WITH HISTORY
 d. UPDATE db cfg for <dbname> using mon_locktimeout hist_and_values
```

### 2. rerun the timeout workload which causes timeout

### 3. format data to readable form

```
 - To format data, one of the following three tools can be used.
 .  db2evmonfmt tool for reading event monitor data
   http://www-01.ibm.com/support/knowledgecenter/SSEPGG_9.7.0/com.ibm.db2.luw.admin.mon.doc/doc/c0053977.html?lang=en

 . EVMON_FORMAT_UE_TO_TABLES procedure - move an XML document to relational tables
   http://www-01.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.sql.rtn.doc/doc/r0054910.html?cp=SSEPGG_10.5.0%2F3-6-1-3-10-0&lang=en

 . EVMON_FORMAT_UE_TO_XML table function - convert unformatted events to XML
   http://www-01.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.sql.rtn.doc/doc/r0054909.html?cp=SSEPGG_10.5.0%2F3-6-1-3-10-1&lang=en
```

For more detail and restriction in each step, please refer to the following link(for v105)  
Collecting lock event data and generating reports  
<http://www-01.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.admin.mon.doc/doc/t0055093.html?lang=en>  


## Scratch pad
### 1. Data collection setting
```
db2 "CREATE EVENT MONITOR lockevmon FOR LOCKING WRITE TO UNFORMATTED EVENT TABLE"
db2 "SET EVENT MONITOR lockevmon STATE 1"
db2 "ALTER WORKLOAD SYSDEFAULTUSERWORKLOAD COLLECT LOCK TIMEOUT DATA NONE"
db2 "ALTER WORKLOAD SYSDEFAULTUSERWORKLOAD COLLECT LOCK TIMEOUT DATA WITH HISTORY"
db2 update db cfg for tstv97 using mon_locktimeout hist_and_values
```

### 2. lockwait reproduction
```
: /data1/db2inst1/locktst
2-1. run lockholder.ksh
2-2. open another window and be ready for issue lockrequester.ksh
2-3. once you see sleep 20, issue the lockrequester.ksh
2-4. you might see -911 error with reason code 68.
```


###  3. Format the data
```
/home/db2inst1/sqllib/java/jdk64/bin/java db2evmonfmt -d tstv97 -ue LOCKEVMON -ftext -hours 1 -type LOCKTIMEOUT

- the java TYPE 2 connection should be establlished. if you see db2jcct problem, then export the LIBPATH
export LIBPATH=/home/db2inst1/sqllib/lib64:$LIBPATH
```

### 4. Turn down all settings
```
(db2inst1@aixhost) /home/db2inst1/sqllib/db2dump
$ db2 "ALTER WORKLOAD SYSDEFAULTUSERWORKLOAD COLLECT LOCK TIMEOUT DATA NONE"
DB20000I  The SQL command completed successfully.
(db2inst1@aixhost) /home/db2inst1/sqllib/db2dump
$ db2 update db cfg for tstv97 using mon_locktimeout none
DB20000I  The UPDATE DATABASE CONFIGURATION command completed successfully.
(db2inst1@aixhost) /home/db2inst1/sqllib/db2dump
$ db2 set event monitor lockevmon state 0
DB20000I  The SQL command completed successfully.
(db2inst1@aixhost) /home/db2inst1/sqllib/db2dump
$ db2 drop event monitor lockevmon
DB20000I  The SQL command completed successfully.





Formatted data sample
(db2inst1@aixhost) /home/db2inst1/sqllib/samples/java/jdbc
$ onfmt -d tstv97 -ue LOCKEVMON -ftext -hours 1 -type LOCKTIMEOUT                             <
SELECT evmon.xmlreport FROM TABLE ( EVMON_FORMAT_UE_TO_XML( 'LOG_TO_FILE',FOR EACH ROW OF ( SELECT * FROM LOCKEVMON  WHERE EVENT_TIMESTAMP >= CURRENT_TIMESTAMP - 1 hours AND EVENT_TYPE = ? ORDER BY EVENT_ID, EVENT_TIMESTAMP, EVENT_TYPE, MEMBER ))) AS evmon



-------------------------------------------------------
Event ID               : 2
Event Type             : LOCKTIMEOUT
Event Timestamp        : 2015-04-10-04.05.29.883708
Partition of detection : 0
-------------------------------------------------------

Participant No 1 requesting lock
----------------------------------
Lock Name            : 0x00020006000000000000000452
Lock wait start time : 2015-04-10-04.05.14.871732
Lock wait end time   : 2015-04-10-04.05.29.883708
Lock Type            : ROW
Lock Specifics       : ROWID=4,DATA_PARTITION_ID=0,PAGEID=0
Lock Attributes      : 00000000
Lock mode requested  : Update
Lock mode held       : Exclusive
Lock Count           : 1
Lock Hold Count      : 0
Lock rrIID           : 0
Lock Status          : Waiting
Lock release flags   : 40000000
Tablespace TID       : 2
Tablespace Name      : USERSPACE1
Table FID            : 6
Table Schema         : DB2INST1
Table Name           : LOCKTST1


Attributes            Requester                       Owner
--------------------- ------------------------------  ------------------------------
Participant No        1                               2
Application Handle    0124                            0100
Application ID        *LOCAL.db2inst1.150410080536      *LOCAL.db2inst1.150410080512
Application Name      db2bp                           db2bp
Authentication ID     DB2INST1                          DB2INST1
Requesting AgentID    12731                           13198
Coordinating AgentID  12731                           13198
Agent Status          UOW Executing                   UOW Waiting
Application Action    No action                       No action
Lock timeout value    15                              0
Lock wait value       5000                            0
Workload ID           1                               1
Workload Name         SYSDEFAULTUSERWORKLOAD          SYSDEFAULTUSERWORKLOAD
Service subclass ID   13                              13
Service subclass      SYSDEFAULTSUBCLASS              SYSDEFAULTSUBCLASS
Current Request       Execute Immediate               Execute Immediate
TEntry state          1                               2
TEntry flags1         00000000                        00000000
TEntry flags2         00000200                        00000200
Lock escalation       no                              no
Client userid
Client wrkstnname
Client applname
Client acctng


Current Activities of Participant No 1
----------------------------------------
Activity ID        : 1
Uow ID             : 2
Package Name       : SQLC2H23
Package Schema     : NULLID
Package Version    :
Package Token      : AAAAABBc
Package Sectno     : 203
Reopt value        : none
Incremental Bind   : no
Eff isolation      : CS
Eff degree         : 0
Eff locktimeout    : 15
Stmt first use     : 2015-04-10-04.05.14.871692
Stmt last use      : 2015-04-10-04.05.14.871692
Stmt unicode       : no
Stmt query ID      : 0
Stmt nesting level : 0
Stmt invocation ID : 0
Stmt source ID     : 0
Stmt pkgcache ID   : 4348051456
Stmt type          : Dynamic
Stmt operation     : DML, Insert/Update/Delete
Stmt text          : update locktst1 set c2='locktst11' where c1=1



Past Activities of Participant No 1
-------------------------------------
Activities not available


Current Activities of Participant No 2
----------------------------------------
Activities not available


Past Activities of Participant No 2
-------------------------------------
Past Activities wrapped: no

Activity ID        : 1
Uow ID             : 5
Package Name       : SQLC2H23
Package Schema     : NULLID
Package Version    :
Package Token      : AAAAABBc
Package Sectno     : 203
Reopt value        : none
Incremental Bind   : no
Eff isolation      : CS
Eff degree         : 0
Eff locktimeout    : 15
Stmt first use     : 2015-04-10-04.05.13.117223
Stmt last use      : 2015-04-10-04.05.13.117223
Stmt unicode       : no
Stmt query ID      : 0
Stmt nesting level : 0
Stmt invocation ID : 0
Stmt source ID     : 0
Stmt pkgcache ID   : 4348051456
Stmt type          : Dynamic
Stmt operation     : DML, Insert/Update/Delete
Stmt text          : update locktst1 set c2='locktst11' where c1=1




-------------------------------------------------------
Event ID               : 3
Event Type             : LOCKTIMEOUT
Event Timestamp        : 2015-04-10-03.26.18.321939
Partition of detection : 0
-------------------------------------------------------

Participant No 1 requesting lock
----------------------------------
Lock Name            : 0x00020006000000000000000452
Lock wait start time : 2015-04-10-03.26.03.309356
Lock wait end time   : 2015-04-10-03.26.18.321939
Lock Type            : ROW
Lock Specifics       : ROWID=4,DATA_PARTITION_ID=0,PAGEID=0
Lock Attributes      : 00000000
Lock mode requested  : Update
Lock mode held       : Exclusive
Lock Count           : 1
Lock Hold Count      : 0
Lock rrIID           : 0
Lock Status          : Waiting
Lock release flags   : 40000000
Tablespace TID       : 2
Tablespace Name      : USERSPACE1
Table FID            : 6
Table Schema         : DB2INST1
Table Name           : LOCKTST1


Attributes            Requester                       Owner
--------------------- ------------------------------  ------------------------------
Participant No        1                               2
Application Handle    0131                            0129
Application ID        *LOCAL.db2inst1.150410072603      *LOCAL.db2inst1.150410072600
Application Name      db2bp                           db2bp
Authentication ID     DB2INST1                          DB2INST1
Requesting AgentID    13200                           12174
Coordinating AgentID  13200                           12174
Agent Status          UOW Executing                   UOW Waiting
Application Action    No action                       No action
Lock timeout value    15                              0
Lock wait value       5000                            0
Workload ID           1                               1
Workload Name         SYSDEFAULTUSERWORKLOAD          SYSDEFAULTUSERWORKLOAD
Service subclass ID   13                              13
Service subclass      SYSDEFAULTSUBCLASS              SYSDEFAULTSUBCLASS
Current Request       Execute Immediate               Execute Immediate
TEntry state          1                               2
TEntry flags1         00000000                        00000000
TEntry flags2         00000200                        00000200
Lock escalation       no                              no
Client userid
Client wrkstnname
Client applname
Client acctng


Current Activities of Participant No 1
----------------------------------------
Activity ID        : 1
Uow ID             : 2
Package Name       : SQLC2H23
Package Schema     : NULLID
Package Version    :
Package Token      : AAAAABBc
Package Sectno     : 203
Reopt value        : none
Incremental Bind   : no
Eff isolation      : CS
Eff degree         : 0
Eff locktimeout    : 15
Stmt first use     : 2015-04-10-03.26.03.309328
Stmt last use      : 2015-04-10-03.26.03.309328
Stmt unicode       : no
Stmt query ID      : 0
Stmt nesting level : 0
Stmt invocation ID : 0
Stmt source ID     : 0
Stmt pkgcache ID   : 4348051456
Stmt type          : Dynamic
Stmt operation     : DML, Insert/Update/Delete
Stmt text          : update locktst1 set c2='locktst11' where c1=1



Past Activities of Participant No 1
-------------------------------------
Activities not available


Current Activities of Participant No 2
----------------------------------------
Activities not available


Past Activities of Participant No 2
-------------------------------------
Past Activities wrapped: no

Activity ID        : 1
Uow ID             : 4
Package Name       : SQLC2H23
Package Schema     : NULLID
Package Version    :
Package Token      : AAAAABBc
Package Sectno     : 203
Reopt value        : none
Incremental Bind   : no
Eff isolation      : CS
Eff degree         : 0
Eff locktimeout    : 15
Stmt first use     : 2015-04-10-03.26.01.331120
Stmt last use      : 2015-04-10-03.26.01.331120
Stmt unicode       : no
Stmt query ID      : 0
Stmt nesting level : 0
Stmt invocation ID : 0
Stmt source ID     : 0
Stmt pkgcache ID   : 4348051456
Stmt type          : Dynamic
Stmt operation     : DML, Insert/Update/Delete
Stmt text          : update locktst1 set c2='locktst11' where c1=1




-------------------------------------------------------
Event ID               : 4
Event Type             : LOCKTIMEOUT
Event Timestamp        : 2015-04-10-04.06.21.879674
Partition of detection : 0
-------------------------------------------------------

Participant No 1 requesting lock
----------------------------------
Lock Name            : 0x00020006000000000000000452
Lock wait start time : 2015-04-10-04.06.06.848541
Lock wait end time   : 2015-04-10-04.06.21.879674
Lock Type            : ROW
Lock Specifics       : ROWID=4,DATA_PARTITION_ID=0,PAGEID=0
Lock Attributes      : 00000000
Lock mode requested  : Update
Lock mode held       : Exclusive
Lock Count           : 1
Lock Hold Count      : 0
Lock rrIID           : 0
Lock Status          : Waiting
Lock release flags   : 40000000
Tablespace TID       : 2
Tablespace Name      : USERSPACE1
Table FID            : 6
Table Schema         : DB2INST1
Table Name           : LOCKTST1


Attributes            Requester                       Owner
--------------------- ------------------------------  ------------------------------
Participant No        1                               2
Application Handle    0149                            0125
Application ID        *LOCAL.db2inst1.150410080628      *LOCAL.db2inst1.150410080604
Application Name      db2bp                           db2bp
Authentication ID     DB2INST1                          DB2INST1
Requesting AgentID    13543                           12474
Coordinating AgentID  13543                           12474
Agent Status          UOW Executing                   UOW Waiting
Application Action    No action                       No action
Lock timeout value    15                              0 (this is a bit curious)
Lock wait value       5000                            0
Workload ID           1                               1
Workload Name         SYSDEFAULTUSERWORKLOAD          SYSDEFAULTUSERWORKLOAD
Service subclass ID   13                              13
Service subclass      SYSDEFAULTSUBCLASS              SYSDEFAULTSUBCLASS
Current Request       Execute Immediate               Execute Immediate
TEntry state          1                               2
TEntry flags1         00000000                        00000000
TEntry flags2         00000200                        00000200
Lock escalation       no                              no
Client userid
Client wrkstnname
Client applname
Client acctng


Current Activities of Participant No 1
----------------------------------------
Activity ID        : 1
Uow ID             : 2
Package Name       : SQLC2H23
Package Schema     : NULLID
Package Version    :
Package Token      : AAAAABBc
Package Sectno     : 203
Reopt value        : none
Incremental Bind   : no
Eff isolation      : CS
Eff degree         : 0
Eff locktimeout    : 15
Stmt first use     : 2015-04-10-04.06.06.848511
Stmt last use      : 2015-04-10-04.06.06.848511
Stmt unicode       : no
Stmt query ID      : 0
Stmt nesting level : 0
Stmt invocation ID : 0
Stmt source ID     : 0
Stmt pkgcache ID   : 4300341248
Stmt type          : Dynamic
Stmt operation     : DML, Insert/Update/Delete
Stmt text          : update locktst1 set c2='locktst1111' where c1=1



Past Activities of Participant No 1
-------------------------------------
Activities not available


Current Activities of Participant No 2
----------------------------------------
Activities not available


Past Activities of Participant No 2
-------------------------------------
Past Activities wrapped: no

Activity ID        : 1
Uow ID             : 5
Package Name       : SQLC2H23
Package Schema     : NULLID
Package Version    :
Package Token      : AAAAABBc
Package Sectno     : 203
Reopt value        : none
Incremental Bind   : no
Eff isolation      : CS
Eff degree         : 0
Eff locktimeout    : 15
Stmt first use     : 2015-04-10-04.06.04.819831
Stmt last use      : 2015-04-10-04.06.04.819831
Stmt unicode       : no
Stmt query ID      : 0
Stmt nesting level : 0
Stmt invocation ID : 0
Stmt source ID     : 0
Stmt pkgcache ID   : 4348051456
Stmt type          : Dynamic
Stmt operation     : DML, Insert/Update/Delete
Stmt text          : update locktst1 set c2='locktst11' where c1=1
```
