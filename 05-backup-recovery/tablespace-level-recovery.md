# Table Space-Level Restore and Rollforward Scenarios

Scenario  
Setting  

### 1. create db and make archive logging

```
db2 create database tstv111
mkdir /tmp/logarch
db2 "update db cfg for tstv111 using LOGARCHMETH1 DISK:/tmp/logarch"
db2 "backup database tstv111 to /dev/null"
```

### 2. create 2 tbsp and 2 tables

```
db2 connect to tstv111
db2 create tablespace TBSPA
db2 create tablespace TBSPB
db2 "create table TBLA (c1 int, c2 char(10)) in TBSPA"
db2 "create table TBLB (c1 int, c2 char(10)) in TBSPB"
```

### 3. online backup

```
mkdir /tmp/backup
db2 "backup database tstv111 online to /tmp/backup"
```

### 4. insert 20 rows into both tables.

```
db2 connect to tstv111
I=0
while [[ $I -lt 20 ]]
do
    db2 +c "insert into TBLA values ($I, 'TBLA')"
    db2 +c "insert into TBLB values ($I, 'TBLB')"
    I=$((I+1))
done
```

### 5. commit : db2 commit

### 6. insert 10 rows into TBLB table only and assume that TBSPA crashed during this time.

```
while [[ $I -lt 40 ]]
do
    db2 +c "insert into TBLB values ($I, 'TBLB')"
    I=$((I+1))
done
```

### 7. commit : db2 commit

```
ISSUE : TBSPA just corrupted and under RF pending or Restore pending
ANSWER : RESTORE and RF TBSPA until PIT!
```

### 1. when is the TBSPA crashed?

#### 1-1. we don't know : try PIT (end of logs reported some errors - ref 1)

#### 1-2. certain point of time (e.g. 201711231113 GMT) : use the timestamp

### 2. check commit timestamp before that.

```
time stamp check from history and log formatting(ref 2, 3)
```

online backup Start Time: 20171122 081552 local(GMT+11)  
```
online backup End Time  : 20171122 081558 local(GMT+11)
commit                  : 20171121 212806 GMT
                        : 20171122 082806 local
                        : 20171121 215354 GMT
                        : 20171122 085354 local
                        : 20171121 231111 GMT
                        : 20171122 101111 local
```

### 3. restore tbsp until that PIT step by step.

```
db2 "restore database tstv111 tablespace (TBSPA) online from /tmp/backup/"
db2 "rollforward database tstv111 to 2017-11-21-23.11.13 tablespace (TBSPA)"
db2 "rollforward database tstv111 QUERY STATUS tablespace (TBSPA)"
db2 "rollforward database tstv111 complete tablespace (TBSPA)"
```

some snippets -------------------------------------------  

```
v111_11@host1:/home/v111_11> db2 "restore database tstv111 tablespace (TBSPA) online from /tmp/backup/"
DB20000I  The RESTORE DATABASE command completed successfully.

v111_11@host1:/home/v111_11> db2 connect to tstv111

   Database Connection Information

 Database server        = DB2/LINUXX8664 11.1.1.1
 SQL authorization ID   = V111_11
 Local database alias   = TSTV111

v111_11@host1:/home/v111_11> db2 list tablespaces show detail

           Tablespaces for Current Database
...
 Tablespace ID                        = 3
 Name                                 = TBSPA
 Type                                 = Database managed space
 Contents                             = All permanent data. Large table space.
 State                                = 0x0080
   Detailed explanation:
     Roll forward pending
 Total pages                          = 8192
 Useable pages                        = 8160
 Used pages                           = 160
 Free pages                           = 8000
 High water mark (pages)              = 160
 Page size (bytes)                    = 4096
 Extent size (pages)                  = 32
 Prefetch size (pages)                = 32
 Number of containers                 = 1
 Minimum recovery time                = 2017-11-21-21.08.01.000000

v111_11@host1:/home/v111_11> db2 "rollforward database tstv111 to 2017-11-21-21.28.06 tablespace (TBSPA)"

                                 Rollforward Status

 Input database alias                   = tstv111
 Number of members have returned status = 1

 Member ID                              = 0
 Rollforward status                     = TBS working
 Next log file to be read               = S0000006.LOG
 Log files processed                    =  -
 Last committed transaction             = 2017-11-21-21.28.06.000000 UTC

DB20000I  The ROLLFORWARD command completed successfully.

v111_11@host1:/home/v111_11> db2 list tablespaces show detail

           Tablespaces for Current Database

 Tablespace ID                        = 3
 Name                                 = TBSPA
 Type                                 = Database managed space
 Contents                             = All permanent data. Large table space.
 State                                = 0x0040
   Detailed explanation:
     Roll forward in progress
...

v111_11@host1:/home/v111_11> db2 "rollforward database tstv111 QUERY STATUS tablespace (TBSPA)"

                                 Rollforward Status

 Input database alias                   = tstv111
 Number of members have returned status = 1

 Member ID                              = 0
 Rollforward status                     = TBS working
 Next log file to be read               = S0000006.LOG
 Log files processed                    =  -
 Last committed transaction             = 1970-01-01-00.00.00.000000 UTC

v111_11@host1:/home/v111_11> db2 "rollforward database tstv111 QUERY STATUS"
                                 Rollforward Status

 Input database alias                   = tstv111
 Number of members have returned status = 1

 Member ID                              = 0
 Rollforward status                     = TBS working
 Next log file to be read               = S0000006.LOG
 Log files processed                    =  -
 Last committed transaction             = 1970-01-01-00.00.00.000000 UTC

v111_11@host1:/home/v111_11> db2 "rollforward database tstv111 complete tablespace (TBSPA)"

                                 Rollforward Status

 Input database alias                   = tstv111
 Number of members have returned status = 1

 Member ID                              = 0
 Rollforward status                     = not pending
 Next log file to be read               =
 Log files processed                    =  -
 Last committed transaction             = 2017-11-21-21.28.06.000000 UTC

DB20000I  The ROLLFORWARD command completed successfully.
v111_11@host1:/home/v111_11>
```

## ref 1

```
v111_11@host1:/home/v111_11> db2 "rollforward database tstv111 to end of logs tablespace (TBSPA)"
SQL1272N  Table space level roll-forward recovery for database "TSTV111" has
stopped before completion on members or nodes "0".
>>>>> root cause is not clear yet.
```

## ref 2

```
    Record 3         Log Page Offset = 0145 = 325
                     Log File Offset = 00002145 = 8517
                          Record LSO = 69879254
                          Record PSO = 70222149 (00000000042F8145)
                                 LSN = 000000000003F40C
                                 LFS = 4902
                         Record Size = 0030 = 48
                         Record Type = 84 = Commit SE
                    Log Header Flags = 2000
                          Record TID = 0000000001C0
                    Back Pointer LSO = 69879150
                          Time Stamp = 5A149A66 = 1511299686    2017-11-21-21.28.06 GMT
                         Nanoseconds = 1

    Record 241       Log Page Offset = 093A = 2362
                     Log File Offset = 0000F93A = 63802
                          Record LSO = 69934279
                          Record PSO = 70277434 (000000000430593A)
                                 LSN = 000000000003F4FA
                                 LFS = 5002
                         Record Size = 0030 = 48
                         Record Type = 84 = Commit SE
                    Log Header Flags = 2000
                          Record TID = 00000000029D
                    Back Pointer LSO = 69933804
                          Time Stamp = 5A14A072 = 1511301234    2017-11-21-21.53.54 GMT
                         Nanoseconds = 3

    Record 25817     Log Page Offset = 0EAB = 3755
                     Log File Offset = 003F3EAB = 4144811
                          Record LSO = 73995368
                          Record PSO = 74358443 (00000000046E9EAB)
                                 LSN = 00000000000458E2
                                 LFS = 5231
                         Record Size = 0030 = 48
                         Record Type = 84 = Commit SE
                    Log Header Flags = 2000
                          Record TID = 0000000006BE
                    Back Pointer LSO = 73995148
                          Time Stamp = 5A14B28F = 1511305871    2017-11-21-23.11.11 GMT
                         Nanoseconds = 3
```

## ref 3

```
db2 list history all for tstv111
...
 Op Obj Timestamp+Sequence Type Dev Earliest Log Current Log  Backup ID
 -- --- ------------------ ---- --- ------------ ------------ --------------
  X  D  20171122081558      1    D  S0000003.LOG C0000000
```

## Comment:

```
 Start Time: 20171122081558
   End Time: 20171122082343
     Status: A
```

```
  EID: 9 Location: /tmp/logarch/v111_11/TSTV111/NODE0000/LOGSTREAM0000/C0000000/S0000003.LOG

 Op Obj Timestamp+Sequence Type Dev Earliest Log Current Log  Backup ID
 -- --- ------------------ ---- --- ------------ ------------ --------------
  X  D  20171122081558      1    D  S0000004.LOG C0000000
```

## Comment:

```
 Start Time: 20171122081558
   End Time: 20171122082343
     Status: A
```

```
  EID: 10 Location: /tmp/logarch/v111_11/TSTV111/NODE0000/LOGSTREAM0000/C0000000/S0000004.LOG

 Op Obj Timestamp+Sequence Type Dev Earliest Log Current Log  Backup ID
 -- --- ------------------ ---- --- ------------ ------------ --------------
  B  D  20171122081552001   N    D  S0000003.LOG S0000003.LOG
```

## Contains 5 tablespace(s):

```
 00001 SYSCATSPACE
 00002 USERSPACE1
 00003 TBSPA
 00004 TBSPB
 00005 SYSTOOLSPACE
```

## Comment: DB2 BACKUP TSTV111 ONLINE

```
 Start Time: 20171122081552
   End Time: 20171122081558
     Status: A
```

## EID: 11 Location: /tmp/backup

```
 Op Obj Timestamp+Sequence Type Dev Earliest Log Current Log  Backup ID
 -- --- ------------------ ---- --- ------------ ------------ --------------
  X  D  20171122082344      1    D  S0000005.LOG C0000000
```

## Comment:

```
 Start Time: 20171122082344
   End Time: 20171122082349
     Status: A
```

```
  EID: 12 Location: /tmp/logarch/v111_11/TSTV111/NODE0000/LOGSTREAM0000/C0000000/S0000005.LOG

 Op Obj Timestamp+Sequence Type Dev Earliest Log Current Log  Backup ID
 -- --- ------------------ ---- --- ------------ ------------ --------------
  X  D  20171122082806      P    D  S0000006.LOG C0000000
```

## Comment:

```
 Start Time: 20171122082806
   End Time:
     Status: A
```

```
  EID: 13 Location: /home/v111_11/v111_11/NODE0000/SQL00001/LOGSTREAM0000/S0000006.LOG
```
