# Finding the Application That Uses the Most Temporary Table Space

<https://www.youtube.com/watch?v=j7qkMDadPBE>  
<https://www.ibm.com/support/pages/how-find-application-uses-temporary-tablespace>  

From the uploaded data, I found that a certain SQL is using TEMPSPACE1.  

### 1. Checked TEMPSPACE1 is using 416.8GB. - ref 1

### 2. From the tcbstat apphandle 964 is using that tablespace ID(1) - ref 2

### 3. Checked AnchID(692) and StmtID(7) with Apphandle 964 - ref 3

### 4. Found out the SQL with those ID info - ref 4

## ref 1

```
27314697 * 16384 = 447523995648 = 416.8 GB
$ egrep "Address|Tmp" tbspc.log.4
Address            Id    Type Content PageSz ExtentSz Auto Prefetch BufID BufIDDisk FSC NumCntrs MaxStripe  LastConsecPg RSE  Name
0x00007FFE312AAEE0 1     SMS  SysTmp  16384  32       Yes  768      1     1         On  4        0          31           No   TEMPSPACE1
0x00007FFE312D23C0 6     SMS  SysTmp  32768  32       Yes  768      3     3         On  4        0          31           No   LGTMPTSP
0x00007FFE3136A3C0 9     SMS  UsrTmp  16384  32       Yes  768      1     1         On  4        0          31           No   TSMTEMP
0x00007FFE31477560 29    SMS  UsrTmp  16384  4        Yes  96       1     1         On  4        0          3            No   SYSTOOLSTMPSPACE

Address            Id    TotalPgs   UsablePgs  UsedPgs    PndFreePgs FreePgs    HWM        Max HWM    State      MinRecTime NQuiescers PathsDropped TrackmodState
0x00007FFE312AAEE0 1     27314697   27314697   27314697   0          0          -          -          0x00000000 0          0          No           Dirty
0x00007FFE312D23C0 6     4          4          4          0          0          -          -          0x00000000 1465406803 0          No           Dirty
0x00007FFE3136A3C0 9     4          4          4          0          0          -          -          0x00000000 1465406807 0          No           Clean
0x00007FFE31477560 29    4          4          4          0          0          -          -          0x00000000 1465406832 0          No           Dirty
...
```

## ref 2

```
$ egrep "Address|Temp" tcbstats.log.4
Address            TbspaceID TableID PartID MasterTbs MasterTab TableName          SchemaNm ObjClass DataSize   LfSize     LobSize    XMLSize
0x00007FFE407C2DD8 1         2       n/a    1         2         TEMP (00001,00002) <964><TS Temp     84553      0          0          0
0x00007FFE407C3B58 1         3       n/a    1         3         TEMP (00001,00003) <964><TS Temp     84524      0          0          0
0x00007FFE407C48D8 1         4       n/a    1         4         TEMP (00001,00004) <964><TS Temp     86520      0          0          0
0x00007FFE407AEED8 1         5       n/a    1         5         TEMP (00001,00005) <964><TS Temp     86047      0          0          0
0x00007FFE407AFC58 1         6       n/a    1         6         TEMP (00001,00006) <964><TS Temp     84649      0          0          0
0x00007FFE407B09D8 1         7       n/a    1         7         TEMP (00001,00007) <964><TS Temp     84519      0          0          0
0x00007FFE407B1758 1         8       n/a    1         8         TEMP (00001,00008) <964><TS Temp     84407      0          0          0
0x00007FFE407B24D8 1         9       n/a    1         9         TEMP (00001,00009) <964><TS Temp     84056      0          0          0
0x00007FFE407B3258 1         10      n/a    1         10        TEMP (00001,00010) <964><TS Temp     85853      0          0          0
0x00007FFE407B3FD8 1         11      n/a    1         11        TEMP (00001,00011) <964><TS Temp     84607      0          0          0
0x00007FFE407B4D58 1         12      n/a    1         12        TEMP (00001,00012) <964><TS Temp     83977      0          0          0
0x00007FFE407B5AD8 1         13      n/a    1         13        TEMP (00001,00013) <964><TS Temp     84456      0          0          0
0x00007FFE407D5558 1         14      n/a    1         14        TEMP (00001,00014) <964><TS Temp     83961      0          0          0
0x00007FFE407D62D8 1         15      n/a    1         15        TEMP (00001,00015) <964><TS Temp     84394      0          0          0
0x00007FFE407D7DD8 1         17      n/a    1         17        TEMP (00001,00017) <964><TS Temp     83841      0          0          0
0x00007FFE407D8B58 1         18      n/a    1         18        TEMP (00001,00018) <964><TS Temp     84424      0          0          0
0x00007FFE407D98D8 1         19      n/a    1         19        TEMP (00001,00019) <964><TS Temp     84088      0          0          0
0x00007FFE407DA658 1         20      n/a    1         20        TEMP (00001,00020) <964><TS Temp     84144      0          0          0
0x00007FFE407DB3D8 1         21      n/a    1         21        TEMP (00001,00021) <964><TS Temp     84244      0          0          0
0x00007FFE407DC158 1         22      n/a    1         22        TEMP (00001,00022) <964><TS Temp     84705      0          0          0
0x00007FFE407DCED8 1         23      n/a    1         23        TEMP (00001,00023) <964><TS Temp     84120      0          0          0
0x00007FFE407DDC58 1         24      n/a    1         24        TEMP (00001,00024) <964><TS Temp     84019      0          0          0
0x00007FFE407DE9D8 1         25      n/a    1         25        TEMP (00001,00025) <964><TS Temp     84193      0          0          0
0x00007FFE407DF758 1         26      n/a    1         26        TEMP (00001,00026) <964><TS Temp     84405      0          0          0
0x00007FFE407E2C58 1         27      n/a    1         27        TEMP (00001,00027) <964><TS Temp     84461      0          0          0
0x00007FFE407E39D8 1         28      n/a    1         28        TEMP (00001,00028) <964><TS Temp     84282      0          0          0
0x00007FFE407E4758 1         29      n/a    1         29        TEMP (00001,00029) <964><TS Temp     84090      0          0          0
0x00007FFE407E54D8 1         30      n/a    1         30        TEMP (00001,00030) <964><TS Temp     83929      0          0          0
0x00007FFE407E6258 1         31      n/a    1         31        TEMP (00001,00031) <964><TS Temp     85095      0          0          0
0x00007FFE407E6FD8 1         32      n/a    1         32        TEMP (00001,00032) <964><TS Temp     84393      0          0          0
0x00007FFE407E7D58 1         33      n/a    1         33        TEMP (00001,00033) <964><TS Temp     85454      0          0          0
0x00007FFE407F12D8 1         34      n/a    1         34        TEMP (00001,00034) <964><TS Temp     85014      0          0          0
0x00007FFE407F2058 1         35      n/a    1         35        TEMP (00001,00035) <964><TS Temp     85161      0          0          0
0x00007FFE407EE958 1         36      n/a    1         36        TEMP (00001,00036) <964><TS Temp     84135      0          0          0
0x00007FFE407EF6D8 1         37      n/a    1         37        TEMP (00001,00037) <964><TS Temp     1905493    0          0          0
0x00007FFE407E8AD8 1         38      n/a    1         38        TEMP (00001,00038) <964><TS Temp     84216      0          0          0
0x00007FFE407EDBD8 1         40      n/a    1         40        TEMP (00001,00040) <964><TS Temp     84868      0          0          0
0x00007FFE407EA5D8 1         41      n/a    1         41        TEMP (00001,00041) <964><TS Temp     84619      0          0          0
0x00007FFE407EB358 1         42      n/a    1         42        TEMP (00001,00042) <964><TS Temp     84581      0          0          0
0x00007FFE407EC0D8 1         43      n/a    1         43        TEMP (00001,00043) <964><TS Temp     84387      0          0          0
0x00007FFE407F9B58 1         44      n/a    1         44        TEMP (00001,00044) <964><TS Temp     84915      0          0          0
0x00007FFE40868058 1         46      n/a    1         46        TEMP (00001,00046) <964><TS Temp     22293416   0          0          0
0x00007FFE407F3A58 1         47      n/a    1         47        TEMP (00001,00047) <964><TS Temp     84346      0          0          0
```

## ref 3

```
$ egrep "Address|964" app.log.4
Address            AppHandl [nod-index] NumAgents  CoorEDUID  Status                  C-AnchID C-StmtUID  L-AnchID L-StmtUID  Appid                                                            WorkloadID  WorkloadOccID CollectActData          CollectActPartition     CollectSectionActuals
0x0000000205680080 964      [000-00964] 1          311        UOW-Executing           692      7          601      1          *LOCAL.tsminst1.170205220534                                     1           863           N                       C                       N
Address            AppHandl [nod-index] ClientIPAddress                          EncryptionLvl SystemAuthID
0x0000000205680080 964      [000-00964] n/a                                      None          TSMINST1
Address            AppHandl [nod-index] TrustedContext                                                                                                                   ConnTrustType                RoleInherited
0x0000000205680080 964      [000-00964] n/a                                                                                                                              non trusted                  n/a
Address            AppHandl [nod-index] Status          Autonomous Routine Handl [nod-index] Status
Address            AppHandl [nod-index] Status          Anonymous Block Handl [nod-index] Status
```

## ref 4

```
0x00007FFE37AA1980 692    7          1          1          1          1          SELECT SUM( CAST( sdac.length as bigint ) ) FROM TSMDB1.sd_replicated_chunks sdrc LEFT JOIN TSMDB1.sd_recon_order sdro ON ( sdrc.chunkid=sdro.chunkid ) LEFT JOIN TSMDB1.sd_all_chunks sdac ON ( sdrc.chunkid=sdac.chunkid ) WHERE sdrc.poolid=? AND sdro.chunkid IS NULL AND sdac.chunkid IS NOT NULL AND ( BITAND(sdrc.flags, 2) = 2) FOR READ ONLY WITH UR -- 270
```
