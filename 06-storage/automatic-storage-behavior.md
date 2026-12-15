# Automatic storage behaviour (stripe set)

### 1. When tbsp hit the space limit

a. extending existing containers or  
b. adding a new stripe set of containers.  
> By #b, one stogroup path may have more than one container files in the same path.

Once all of the space in a table space is consumed, the database manager automatically grows the size of the table space by extending existing containers or by adding a new stripe set of containers.  

### 2. New container will not be used right away after adding the path in the sto group
Storage for automatic table spaces is managed at the storage group level; that is, you add storage to the database's storage groups, rather than to table spaces as you do with DMS table spaces. When you add storage to a storage group used by the table space, the automatic storage feature will create new containers as needed to accommodate data. However, table spaces that already exist will not start consuming storage on the new paths immediately.


## 3. Rebalance will use the new container

#### 3-1. Before rebalance

```
$ db2 "alter stogroup TST_SG add '/TMP/case/testcase/path2'"
DB20000I  The SQL command completed successfully.

(v111_331@host1) /TMP/case/testcase
$ db2pd -d tsta -storagegroups


Database Member 0 -- Database TSTA -- Active -- Up 0 days 00:01:39 -- Date 2020-02-17-22.31.26.590353  

Storage Group Configuration:  

Address            SGID  Default  DataTag    Name
0x00007F9B0AC2DEC0 0     Yes      0          IBMSTOGROUP
0x00007F9B10FFDDA0 1     No       0          TST_SG


Storage Group Statistics:  

Address            SGID  State      Numpaths  NumDropPen
0x00007F9B0AC2DEC0 0     0x00000000 1         0
0x00007F9B10FFDDA0 1     0x00000000 3         0


Storage Group Paths:  

Address            SGID  PathID    PathState    PathName
0x00007F9B11022000 0     0         InUse        /home/v111_331
0x00007F9B11044000 1     1024      InUse        /home/v111_331/v111_331/NODE0000/SQL00001
0x00007F9B11046000 1     1025      InUse        /TMP/case/testcase/path1
0x00007F9B1B089000 1     1026      NotInUse     /TMP/case/testcase/path2

$ db2pd -d tsta -tablespaces


Database Member 0 -- Database TSTA -- Active -- Up 0 days 00:02:10 -- Date 2020-02-17-22.31.57.773866  

Tablespace Configuration:  

Address            Id    Type Content PageSz ExtentSz Auto Prefetch BufID BufIDDisk FSC NumCntrs MaxStripe  LastConsecPg RSE  Name
0x00007F9B11B21D40 0     DMS  Regular 4096   4        Yes  4        1     1         Def 1        0          3            Yes  SYSCATSPACE
0x00007F9B11B2F100 1     SMS  SysTmp  4096   32       Yes  32       1     1         On  1        0          31           No   TEMPSPACE1
0x00007F9B11B3C4C0 2     DMS  Large   4096   32       Yes  32       1     1         Def 1        0          31           Yes  USERSPACE1
0x00007F9B11B49880 3     DMS  Large   4096   32       Yes  64       1     1         Def 2        0          31           Yes  TST_TBSP
0x00007F9B11B56C40 4     DMS  Large   4096   4        Yes  4        1     1         Def 1        0          3            Yes  SYSTOOLSPACE


Tablespace Statistics:  

Address            Id    TotalPgs   UsablePgs  UsedPgs    PndFreePgs FreePgs    HWM        Max HWM    State      MinRecTime NQuiescers PathsDropped TrackmodState
0x00007F9B11B21D40 0     32768      32764      28748      0          4016       28748      28748      0x00000000 0          0          No           n/a
0x00007F9B11B2F100 1     1          1          1          0          0          -          -          0x00000000 0          0          No           n/a
0x00007F9B11B3C4C0 2     8192       8160       96         0          8064       96         96         0x00000000 0          0          No           n/a
0x00007F9B11B49880 3     16384      16320      160        0          16160      160        160        0x00000000 0          0          No           n/a
0x00007F9B11B56C40 4     8192       8188       152        0          8036       152        152        0x00000000 0          0          No           n/a


Tablespace Autoresize Statistics:  

Address            Id    AS  AR  InitSize             IncSize              IIP MaxSize              LastResize                 LRF
0x00007F9B11B21D40 0     Yes Yes 33554432             -1                   No  None                 None                       No
0x00007F9B11B2F100 1     Yes No  0                    0                    No  0                    None                       No
0x00007F9B11B3C4C0 2     Yes Yes 33554432             -1                   No  None                 None                       No
0x00007F9B11B49880 3     Yes Yes 33554432             -1                   No  None                 None                       No
0x00007F9B11B56C40 4     Yes Yes 33554432             -1                   No  None                 None                       No


Tablespace Storage Statistics:  

Address            Id    DataTag  Rebalance SGID  SourceSGID
0x00007F9B11B21D40 0     0        No        0     -
0x00007F9B11B2F100 1     0        No        0     -
0x00007F9B11B3C4C0 2     -1       No        0     -
0x00007F9B11B49880 3     -1       No        1     -
0x00007F9B11B56C40 4     -1       No        0     -


Containers:  

Address            TspId ContainNum Type    TotalPgs   UseablePgs PathID     StripeSet  Container
0x00007F9B11B1ADA0 0     0          File    32768      32764      0          0          /home/v111_331/v111_331/NODE0000/TSTA/T0000000/C0000000.CAT
0x00007F9B11B64000 1     0          Path    1          1          0          0          /home/v111_331/v111_331/NODE0000/TSTA/T0000001/C0000000.TMP
0x00007F9B11B05B80 2     0          File    8192       8160       0          0          /home/v111_331/v111_331/NODE0000/TSTA/T0000002/C0000000.LRG
0x00007F9B11B06B20 3     0          File    8192       8160       1024       0          /home/v111_331/v111_331/NODE0000/SQL00001/v111_331/NODE0000/TSTA/T0000003/C0000000.LRG
0x00007F9B11B06D50 3     1          File    8192       8160       1025       0          /TMP/case/testcase/path1/v111_331/NODE0000/TSTA/T0000003/C0000001.LRG
0x00007F9B11B0A060 4     0          File    8192       8188       0          0          /home/v111_331/v111_331/NODE0000/TSTA/T0000004/C0000000.LRG
```

#### 3-2. After rebalance

```
$ db2 alter tablespace tst_tbsp rebalance
DB20000I  The SQL command completed successfully.

$ db2pd -d tsta -storagegroups


Database Member 0 -- Database TSTA -- Active -- Up 0 days 00:04:21 -- Date 2020-02-17-22.34.08.950000  

Storage Group Configuration:  

Address            SGID  Default  DataTag    Name
0x00007F9B0AC2DEC0 0     Yes      0          IBMSTOGROUP
0x00007F9B10FFDDA0 1     No       0          TST_SG


Storage Group Statistics:  

Address            SGID  State      Numpaths  NumDropPen
0x00007F9B0AC2DEC0 0     0x00000000 1         0
0x00007F9B10FFDDA0 1     0x00000000 3         0


Storage Group Paths:  

Address            SGID  PathID    PathState    PathName
0x00007F9B11022000 0     0         InUse        /home/v111_331
0x00007F9B11044000 1     1024      InUse        /home/v111_331/v111_331/NODE0000/SQL00001
0x00007F9B11046000 1     1025      InUse        /TMP/case/testcase/path1
0x00007F9B1B089000 1     1026      InUse        /TMP/case/testcase/path2

$ db2pd -d tsta -tablespaces


Database Member 0 -- Database TSTA -- Active -- Up 0 days 00:04:47 -- Date 2020-02-17-22.34.34.069518  

Tablespace Configuration:  

Address            Id    Type Content PageSz ExtentSz Auto Prefetch BufID BufIDDisk FSC NumCntrs MaxStripe  LastConsecPg RSE  Name
0x00007F9B11B21D40 0     DMS  Regular 4096   4        Yes  4        1     1         Def 1        0          3            Yes  SYSCATSPACE
0x00007F9B11B2F100 1     SMS  SysTmp  4096   32       Yes  32       1     1         On  1        0          31           No   TEMPSPACE1
0x00007F9B11B3C4C0 2     DMS  Large   4096   32       Yes  32       1     1         Def 1        0          31           Yes  USERSPACE1
0x00007F9B11B49880 3     DMS  Large   4096   32       Yes  96       1     1         Def 3        0          31           Yes  TST_TBSP
0x00007F9B11B56C40 4     DMS  Large   4096   4        Yes  4        1     1         Def 1        0          3            Yes  SYSTOOLSPACE


Tablespace Statistics:  

Address            Id    TotalPgs   UsablePgs  UsedPgs    PndFreePgs FreePgs    HWM        Max HWM    State      MinRecTime NQuiescers PathsDropped TrackmodState
0x00007F9B11B21D40 0     32768      32764      28748      0          4016       28748      28748      0x00000000 0          0          No           n/a
0x00007F9B11B2F100 1     1          1          1          0          0          -          -          0x00000000 0          0          No           n/a
0x00007F9B11B3C4C0 2     8192       8160       96         0          8064       96         96         0x00000000 0          0          No           n/a
0x00007F9B11B49880 3     24576      24480      160        0          24320      160        160        0x00000000 0          0          No           n/a
0x00007F9B11B56C40 4     8192       8188       152        0          8036       152        152        0x00000000 0          0          No           n/a


Tablespace Autoresize Statistics:  

Address            Id    AS  AR  InitSize             IncSize              IIP MaxSize              LastResize                 LRF
0x00007F9B11B21D40 0     Yes Yes 33554432             -1                   No  None                 None                       No
0x00007F9B11B2F100 1     Yes No  0                    0                    No  0                    None                       No
0x00007F9B11B3C4C0 2     Yes Yes 33554432             -1                   No  None                 None                       No
0x00007F9B11B49880 3     Yes Yes 33554432             -1                   No  None                 None                       No
0x00007F9B11B56C40 4     Yes Yes 33554432             -1                   No  None                 None                       No


Tablespace Storage Statistics:  

Address            Id    DataTag  Rebalance SGID  SourceSGID
0x00007F9B11B21D40 0     0        No        0     -
0x00007F9B11B2F100 1     0        No        0     -
0x00007F9B11B3C4C0 2     -1       No        0     -
0x00007F9B11B49880 3     -1       No        1     -
0x00007F9B11B56C40 4     -1       No        0     -


Containers:  

Address            TspId ContainNum Type    TotalPgs   UseablePgs PathID     StripeSet  Container
0x00007F9B11B1ADA0 0     0          File    32768      32764      0          0          /home/v111_331/v111_331/NODE0000/TSTA/T0000000/C0000000.CAT
0x00007F9B11B64000 1     0          Path    1          1          0          0          /home/v111_331/v111_331/NODE0000/TSTA/T0000001/C0000000.TMP
0x00007F9B11B05B80 2     0          File    8192       8160       0          0          /home/v111_331/v111_331/NODE0000/TSTA/T0000002/C0000000.LRG
0x00007F9B1B08BD00 3     0          File    8192       8160       1024       0          /home/v111_331/v111_331/NODE0000/SQL00001/v111_331/NODE0000/TSTA/T0000003/C0000000.LRG
0x00007F9B1B08BF30 3     1          File    8192       8160       1025       0          /TMP/case/testcase/path1/v111_331/NODE0000/TSTA/T0000003/C0000001.LRG
0x00007F9B1B08C160 3     2          File    8192       8160       1026       0          /TMP/case/testcase/path2/v111_331/NODE0000/TSTA/T0000003/C0000002.LRG
0x00007F9B11B0A060 4     0          File    8192       8188       0          0          /home/v111_331/v111_331/NODE0000/TSTA/T0000004/C0000000.LRG
```

### 4. add container is not working with automatic storage - SQL20318N

```
$ db2 "alter tablespace TST_TBSP add (file '/TMP/case/testcase/path2/newfile' 10)"
DB21034E The command was processed as an SQL statement because it was not a
valid Command Line Processor command. During SQL processing it returned:
SQL20318N The ALTER TABLESPACE statement failed because the change is not
allowed for the type of table space. Table space name: "TST_TBSP". Table space
type: "AUTOMATIC STORAGE". Incompatible clause: "ADD". SQLSTATE=42858
```

## referrence

How automatic storage table spaces manage storage expansion  
<https://www.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.admin.dbobj.doc/doc/c0054960.html>  

Scenario: Adding a storage path and rebalancing automatic storage table spaces
<https://www.ibm.com/support/knowledgecenter/SSEPGG_11.1.0/com.ibm.db2.luw.admin.dbobj.doc/doc/r0054955.html>
