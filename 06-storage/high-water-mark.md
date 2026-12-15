# Lower High water mark

## reorg and high water mark

Before reorg  
```
Tablespace ID                        = 2
Name                                 = USERSPACE1
Type                                 = Database managed space
Contents                             = All permanent data. Large table space.
State                                = 0x0000
   Detailed explanation:
     Normal
Total pages                          = 8192
Useable pages                        = 8160
Used pages                           = 2048
Free pages                           = 6112
High water mark (pages)              = 2112
Page size (bytes)                    = 4096
Extent size (pages)                  = 32
Prefetch size (pages)                = 192
Number of containers                 = 1
```

After reorg  
```
Tablespace ID                        = 2
Name                                 = USERSPACE1
Type                                 = Database managed space
Contents                             = All permanent data. Large table space.
State                                = 0x0000
   Detailed explanation:
     Normal
Total pages                          = 8192
Useable pages                        = 8160
Used pages                           = 2048
Free pages                           = 6112
High water mark (pages)              = 2176
Page size (bytes)                    = 4096
Extent size (pages)                  = 32
Prefetch size (pages)                = 192
Number of containers                 = 1

(db2inst1@aixhost) /work/test
$ db2 alter tablespace userspace1 LOWER HIGH WATER MARK
DB20000I  The SQL command completed successfully.
```

after LWHM  
```
Tablespace ID                        = 2
Name                                 = USERSPACE1
Type                                 = Database managed space
Contents                             = All permanent data. Large table space.
State                                = 0x0000
   Detailed explanation:
     Normal
Total pages                          = 8192
Useable pages                        = 8160
Used pages                           = 2048
Free pages                           = 6112
High water mark (pages)              = 2048
Page size (bytes)                    = 4096
Extent size (pages)                  = 32
Prefetch size (pages)                = 192
Number of containers                 = 1
```

After reorg  
```
Tablespace ID                        = 2
Name                                 = USERSPACE1
Type                                 = Database managed space
Contents                             = All permanent data. Large table space.
State                                = 0x0000
   Detailed explanation:
     Normal
Total pages                          = 8192
Useable pages                        = 8160
Used pages                           = 2048
Free pages                           = 6112
High water mark (pages)              = 2176
Page size (bytes)                    = 4096
Extent size (pages)                  = 32
Prefetch size (pages)                = 192
Number of containers                 = 1
```

After db2dart LHWM  
```
Tablespace ID                        = 2
Name                                 = USERSPACE1
Type                                 = Database managed space
Contents                             = All permanent data. Large table space.
State                                = 0x0000
   Detailed explanation:
     Normal
Total pages                          = 8192
Useable pages                        = 8160
Used pages                           = 2048
Free pages                           = 6112
High water mark (pages)              = 2176
Page size (bytes)                    = 4096
Extent size (pages)                  = 32
Prefetch size (pages)                = 192
Number of containers                 = 1

db2dart doesn't work at this time.
```

### 1. First make sure you are dealing with reclaimable storage. Execute the following to list out which tablespaces have reclaimable storage enabled:

```
db2 "SELECT varchar(tbsp_name, 30) as tbsp_name, tbsp_type, RECLAIMABLE_SPACE_ENABLED FROM TABLE(MON_GET_TABLESPACE('',-2))"
```

### 2. For all tablespaces with reclaimable storage enabled, run the following to reclaim as much space as you can for the table and tablespace(s) in question:  

```
db2 -v "CONNECT TO <database_name>"
db2 -v "REORG TABLE <table name> LONGLOBDATA"
db2 -v "ALTER TABLESPACE <tablespace name> LOWER HIGH WATER MARK"
db2 -v "ALTER TABLESPACE <tablespace name> REDUCE MAX"
```

The sequence of these steps is important. Adding "LONGLOBDATA" to your REORG command is also important if you have LONG and/or LOB data.  

<https://www.ibm.com/support/pages/steps-reclaim-all-available-space-reclaimable-storage-dms-automatic-storage-tablespace>
