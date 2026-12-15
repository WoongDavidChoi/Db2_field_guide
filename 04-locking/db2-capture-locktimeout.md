# DB2_CAPTURE_LOCKTIMEOUT (old way but still working)

Content(v11.1 test)

1. table output
2. locktimeout value and db2set value
3. update command
4. db2locktimeout report files

- collect "application snapshot" too. My test didn't collect the holder SQL.

## 1. table output

```
$ db2 "select * from tsttbl"
          1
          4
          5
          6
         10
         10
         10
```

### 2. locktimeout value and db2set value

```
$ db2 get db cfg | grep -i LOCKTIMEOUT
 Lock timeout (sec)                        (LOCKTIMEOUT) = 10
 Lock timeout events                   (MON_LOCKTIMEOUT) = NONE

$ db2set -v -all
DBI1314I  Listing all supported registry variables...
DBI1314I  Listing all supported registry variables...
[i] DB2_CAPTURE_LOCKTIMEOUT=ON
[i] DB2COMM=TCPIP
[g] DB2SYSTEM=host.example.com
```

### 3. update command

```
: open 2 terminals issue the same update one by one. The 2nd will hang and give out SQL0911N RC68.
$ db2 +c "update tsttbl set c1=10 where c1=9"
```

### 4. db2locktimeout report files

```
$ cat db2locktimeout.0.55.2018-10-29-18-57-55

LOCK TIMEOUT REPORT

Date:               29/10/2018
Time:               18:57:55
Instance:           v111_331
Database:           TSTV111
Member ID:          0
```

Lock Information:  

```
   Lock Name:      02000400090000000000000052
   Lock Type:      Basic RECORD lock(DMS/IXM)
   Lock Specifics: (obj={2;4}, rid=d(0;0;9), x0900000000000000)
```

Lock Requestor:  
```
   System Auth ID:          V111_331
   Application Handle:      [0-19]
   Application ID:          *LOCAL.v111_331.181030015734
   Application Name:        db2bp
   Requesting Agent ID:     55
   Coordinator Agent ID:    55
   Coordinator Partition:   0
   Lock timeout Value:      10000 milliseconds
   Lock mode requested:     .NS
   Application Status:      (SQLM_LOCKWAIT)
   Current Operation:       (SQLM_EXECUTE_IMMEDIATE)
   Lock Escalation:         No

   Context of Lock Request:
   Identification:            UOW ID (1); Activity ID (1)
   Activity Information:
      Package Schema:         (NULLID  )
      Package Name:           (SQLC2O27NULLID  )
      Package Version:        ()
      Section Entry Number:   203
      SQL Type:               Dynamic
      Statement Type:         DML, Insert/Update/Delete
      Effective Isolation:    Cursor Stability
      Statement Unicode Flag: No
      Statement:              update tsttbl set c1=9 where c1=10
```

Lock Owner (Representative):  
```
   System Auth ID:          V111_331
   Application Handle:      [0-7]
   Application ID:          *LOCAL.v111_331.181030015716
   Application Name:        db2bp
   Requesting Agent ID:     22
   Coordinator Agent ID:    22
   Coordinator Partition:   0
   Lock mode held:          ..X

   List of Active SQL Statements:  Not available

   List of Inactive SQL Statements from current UOW: Not available
```

## Addition for "Not available SQL Statements" : app snapshot

```
            Application Snapshot

Application handle                         = 7
Application status                         = UOW Waiting
Status change time                         = 01/07/2019 17:52:50.871221
Application code page                      = 1208
Application country/region code            = 1
DUOW correlation token                     = *LOCAL.v111_331.190108015242
Application name                           = db2bp
Application ID                             = *LOCAL.v111_331.190108015242
....
```

Dynamic SQL statement text:  
```
update tsttbl set c1=10 where c1=6
```
