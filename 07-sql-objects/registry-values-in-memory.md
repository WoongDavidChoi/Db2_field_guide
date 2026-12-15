# Applied db2set registry check

```
db2 "SELECT DBPARTITIONNUM, substr(REG_VAR_NAME,1,20) REG_VAR_NAME, substr(REG_VAR_VALUE,1,20) REG_VAR_VALUE, IS_AGGREGATE, substr(AGGREGATE_NAME,1,20) AGGREGATE_NAME, LEVEL from SYSIBMADM.REG_VARIABLES"

[/home2/db2ins32] $ db2 "SELECT DBPARTITIONNUM, substr(REG_VAR_NAME,1,20) REG_VAR>

DBPARTITIONNUM REG_VAR_NAME         REG_VAR_VALUE        IS_AGGREGATE AGGREGATE_NAME       LEVEL
-------------- -------------------- -------------------- ------------ -------------------- -----
             0 DB2ADMINSERVER       db2das2                         0 -                    G
             0 DB2COMM              TCPIP                           0 -                    I
             0 DB2FCMCOMM           TCPIP4                          0 -                    G

  3 record(s) selected.
```
