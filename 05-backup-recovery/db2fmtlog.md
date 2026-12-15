# db2fmtlog

create test table and check actual log record entry/actual data existence.

```
: actual data does not exist!
db2 create table tsttbl1 "(c1 char(5))"
db2 "insert into tsttbl1 values 'wcho1'"
db2 "insert into tsttbl1 values 'wcho2'"
db2 "insert into tsttbl1 values 'wcho3'"
db2 "insert into tsttbl1 values 'wcho4'"
db2 "insert into tsttbl1 values 'wcho5'"

$ db2 "select substr(TABSCHEMA,1,15) as TABSCHEMA, substr(TBSPACE,1,15) as TBSSPACE, TBSPACEID, substr(TABNAME,1,15) as TABNAME, TABLEID from syscat.tables" | grep db2inst1
DB2INST1          USERSPACE1              2 TSTTBL1               4

$ db2fmtlog 0 > db2fmtlog.0


$ grep wcho1 db2fmtlog.0
<nothing is returned>

$ cat db2fmtlog.0
|------|------------------------------------------------------------------------
| LREC |  7196  0003DC91  000000000113  N:DOM:CREATE_OBJECT_DP  2:4
|------|------------------------------------------------------------------------
| LREC |                     Record LSO = 40761483
|      |                            LFS = 7196
|      |                            LSN = 000000000003DC91
|      |                    Record Size = 0x006C = 108
|      |                    Record Type = 0x4E = Normal
|      |               Log Header Flags = 0x2001
|      |                     Record TID = 000000000113
|      |               Back Pointer LSO = 40761271
|      |                Originator Code = 0x04 = Data Object Manager
|      |                    Function ID = 0x65 = 101 : CREATE_OBJECT_DP
|      |                         PoolID = 2 ObjectID = 4
|      |                  Parent PoolID = 2 Parent ObjectID = 4
|      |                    Object Type = 0x00 = 0
|      |                          Flags = 0x00

...
|------|------------------------------------------------------------------------
| LREC |  7207  0003DCDC  000000000114  N:DMS:INSREC_DP         2:4          RID=0x040000000000,phyRecLn=14,freeSp=2876
|------|------------------------------------------------------------------------
| LREC |                     Record LSO = 40766558
|      |                            LFS = 7207
|      |                            LSN = 000000000003DCDC
|      |                    Record Size = 0x004A = 74
|      |                    Record Type = 0x4E = Normal
|      |               Log Header Flags = 0x0000
|      |                     Record TID = 000000000114
|      |               Back Pointer LSO = 0
|      |                Originator Code = 0x01 = Data File Manager
|      |                    Function ID = 0xA2 = 162 : INSREC_DP
|      |                         PoolID = 2 ObjectID = 4
|      |                            RID = x040000000000 Pool Page = 0 Slot = 4
|      |                     lrIUDflags = 0x0000
|      |                 physicalRecLen = 14
|      |                        free_sp = 2876
|      |                         recoff = 2886
|      |                       oRecType = NORMAL
|      |                     oTotRecLen = 14
|      |               TRHEAD Rec Type  =  FIXEDVAR
|      |     # Bytes In Fix Length Data = 6
|------|------------------------------------------------------------------------
| LREC |  7207  0003DCDD  000000000114  Commit SE                         2018-06-16-04.23.49 GMT
|------|------------------------------------------------------------------------
| LREC |                     Record LSO = 40766632
|      |                            LFS = 7207
|      |                            LSN = 000000000003DCDD
|      |                    Record Size = 0x0030 = 48
|      |                    Record Type = 0x84 = Commit SE
|      |               Log Header Flags = 0x2000
|      |                     Record TID = 000000000114
|      |               Back Pointer LSO = 40766558
|      |                     Time Stamp = 0x5B2490D5 = 1529123029 = 2018-06-16-04.23.49 GMT
|      |                    Nanoseconds = 1
```
