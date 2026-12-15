# db2pd -lock / -wlock / -eve comparison

Findings:  
1. db2pd -eve has the both output of -lock and -wlock  
2. use "Locks:" keyword for -lock output  
3. use "Locks being waited on :" keyword for -wlock output  

```
(v111_331@host1) /home/v111_331
$ cat db2pd.wlock.out.2

Database Member 0 -- Database TSTA -- Active -- Up 0 days 00:13:56 -- Date 2021-07-14-18.15.11.908762  

Locks being waited on :  

AppHandl [nod-index] TranHdl    Lockname                   Type       Mode Conv Sts CoorEDU    AppName  AuthID   AppID
7        [000-00007] 223        030004000B0000000000000052 RowLock    ..X       G   22         db2bp    V111_331 *LOCAL.v111_331.210715010115
19       [000-00019] 214        030004000B0000000000000052 RowLock    .NS       W   55         db2bp    V111_331 *LOCAL.v111_331.210715010442

(v111_331@host1) /home/v111_331
$ cat db2pd.lock.out.2

Database Member 0 -- Database TSTA -- Active -- Up 0 days 00:14:03 -- Date 2021-07-14-18.15.18.171035  

Locks:  

Address            TranHdl    Lockname                   Type           Mode Sts Owner      Dur HoldCount  Att        ReleaseFlg rrIID
0x00007F3856715300 223        030004000B0000000000000052 RowLock        ..X  G   223        1   0          0x00200020 0x40000000 0
0x00007F3856726380 214        030004000B0000000000000052 RowLock        .NS  W   223        0   0          0x00000000 0x00000000 0
0x00007F3856726500 214        41414141415347684FF84D22C1 PlanLock       ..S  G   223        1   0          0x00000000 0x40000000 0
0x00007F385671FF00 223        41414141415347684FF84D22C1 PlanLock       ..S  G   223        1   0          0x00000000 0x40000000 0
0x00007F3856726480 214        01000000020000000100A019D6 VarLock        ..S  G   223        1   0          0x00000000 0x40000000 0
0x00007F3856712E80 223        03000400000000000000000054 TableLock      .IX  G   223        1   0          0x00203000 0x40000000 0
0x00007F3856725E80 214        03000400000000000000000054 TableLock      .IX  G   223        1   0          0x00202000 0x40000000 0
```
