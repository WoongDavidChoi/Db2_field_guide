# LOAD COPY YES IN HADR

<https://www.raghu-on-tech.com/2018/01/24/perform-loads-in-db2-hadr-environment/>  

1. export  
```
[db2inst1@db2hadr1 ~]$ db2 "export to test_del of del select * from largetbl"
SQL3104N  The Export utility is beginning to export data to file "test_del".

SQL3105N  The Export utility has finished exporting "200" rows.
```

Number of rows exported: 200  

2. truncate  
```
[db2inst1@db2hadr1 ~]$ db2 truncate largetbl immediate
DB20000I  The SQL command completed successfully.
```

3. load  
```
[db2inst1@db2hadr1 ~]$ db2 "load from test_del of del messages load_test.msg replace into largetbl copy yes to /shared"

Number of rows read         = 200
Number of rows skipped      = 0
Number of rows loaded       = 200
Number of rows rejected     = 0
Number of rows deleted      = 0
Number of rows committed    = 200
```

4. standby db2diag.log  
```
2025-04-15-22.18.37.976506-420 I1908E415             LEVEL: Event
PID     : 250558               TID : 140468237449088 PROC : db2diag
INSTANCE: db2inst1             NODE : 000
HOSTNAME: host.example.com
FUNCTION: DB2 UDB, RAS/PD component, pdDiagArchiveDiagnosticLog, probe:88
CREATE  : DB2DIAG.LOG ARCHIVE : /home/db2inst1/sqllib/db2dump/DIAG0000/db2diag.log_2025-04-15-22.18.37 : success
IMPACT  : Potential

2025-04-15-22.18.52.985460-420 I2324E511             LEVEL: Warning
PID     : 244928               TID : 139865953920576 PROC : db2sysc 0
INSTANCE: db2inst1             NODE : 000            DB   : HADRDB
APPHDL  : 0-14                 APPID: *LOCAL.DB2.250416045159
HOSTNAME: host.example.com
EDUID   : 564                  EDUNAME: db2agent (HADRDB) 0
FUNCTION: DB2 UDB, database utilities, sqludcpy, probe:620
DATA #1 : String, 65 bytes  
Starting to restore a load copy.  
DB2INST1.LARGETBL.20250415221852

2025-04-15-22.19.03.142614-420 I2836E471             LEVEL: Warning
PID     : 244928               TID : 139865953920576 PROC : db2sysc 0
INSTANCE: db2inst1             NODE : 000            DB   : HADRDB
APPHDL  : 0-14                 APPID: *LOCAL.DB2.250416045159
HOSTNAME: host.example.com
EDUID   : 564                  EDUNAME: db2agent (HADRDB) 0
FUNCTION: DB2 UDB, database utilities, sqludcpy, probe:1294
MESSAGE : Load copy restore completed successfully.
```
