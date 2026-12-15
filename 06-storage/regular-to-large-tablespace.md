# Converting a regular DB2 DMS tablespace to LARGE  

<http://www-01.ibm.com/support/docview.wss?uid=swg21408954>  
<http://www-01.ibm.com/support/docview.wss?uid=swg21985920>  

Case messages  
```
alter tablespace tbspace_name CONVERT TO LARGE;

2017-08-12-03.07.24.793000+600 E6366782F708         LEVEL: Warning
PID     : 6728                 TID : 13088          PROC : db2syscs.exe
INSTANCE: DB2                  NODE : 000           DB   : MYDB
APPHDL  : 0-45932              APPID: x.x.x.x.50734.170811170046
AUTHID  : APPUSER             HOSTNAME: dbhost
EDUID   : 13088                EDUNAME: db2agent (MYDB)
FUNCTION: DB2 UDB, buffer pool services, sqlbPrepareToGrowLastRange, probe:160
MESSAGE : ADM6099W  Table space "IDXTBSP32" (ID "8") has reached the maxiumum 
          size ("549755813888" bytes) for a tablespace of this type and page 
          size.  To add more storage to the database, add a new table space.
```

<https://www.ibm.com/docs/en/db2/11.1?topic=messages-adm6000-adm7999#adm6099w>  

```
v97_06@host1:~/tbs> db2 "alter tablespace TS3 convert to large"
SQL1237W Table space "TS3" is being converted from REGULAR to LARGE. Indexes
on tables in this table space must be reorganized or rebuilt to support large
RIDs. SQLSTATE=01686
```