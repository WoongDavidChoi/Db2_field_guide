# Checking Database Paths and DIAGPATH

1. DBPATH, TBSP and log path  
```
db2 "SELECT * FROM SYSIBMADM.DBPATHS"
```

2. db2diag path  
```
unix   :db2 get dbm cfg | grep -i diag
windows: db2 get dbm cfg | find "DIAGPATH"
```

## e.g.

```
C:\ProgramData\IBM\DB2\DB2COPY1\DB2\DIAG0000>db2 get dbm cfg | find "DIAGPATH"
 Diagnostic data directory path               (DIAGPATH) = C:\PROGRAMDATA\IBM\DB2\DB2COPY1\DB2\ $m
 Current member resolved DIAGPATH                        = C:\PROGRAMDATA\IBM\DB2\DB2COPY1\DB2\DIAG0000\
 Alternate diagnostic data directory path (ALT_DIAGPATH) =
 Current member resolved ALT_DIAGPATH                    =
```
