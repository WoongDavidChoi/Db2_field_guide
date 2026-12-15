# db2relocatedb - move db files

## db2relocatedb to move whole database files including automatic storage path
```
v97_09a@host2:~> db2 connect to tstv97

   Database Connection Information

 Database server        = DB2/LINUXX8664 9.7.9
 SQL authorization ID   = V97_09A
 Local database alias   = TSTV97

v97_09a@host2:~> db2 "select dbpartitionnum, substr(type,1,20) as type, substr(path,1,100) as path from sysibmadm.dbpaths"

DBPARTITIONNUM TYPE                 PATH
-------------- -------------------- ----------------------------------------------------------------------------------------------------
             0 LOGPATH              /home/v97_09a/v97_09a/NODE0000/SQL00001/SQLOGDIR/
             0 DB_STORAGE_PATH      /home/v97_09a/
             0 LOCAL_DB_DIRECTORY   /home/v97_09a/v97_09a/NODE0000/sqldbdir/
             0 DBPATH               /home/v97_09a/v97_09a/NODE0000/SQL00001/

  4 record(s) selected.

v97_09a@host2:~> db2 terminate
DB20000I  The TERMINATE command completed successfully.
v97_09a@host2:~> cat reloc.cfg
DB_NAME=TSTV97
DB_PATH=/home/v97_09a,/tmp/newpath
STORAGE_PATH=/home/v97_09a,/tmp/newpath
INSTANCE=v97_09a
NODENUM=0
v97_09a@host2:~> cp -rf /home/v97_09a/v97_09a /tmp/newpath/v97_09a
v97_09a@host2:~> db2relocatedb -f reloc.cfg

Files and control structures were changed successfully.  
Database was catalogued successfully.  

DBT1000I  The tool completed successfully.
v97_09a@host2:~> db2stop; db2start
04/27/2017 04:36:38     0   0   SQL1064N  DB2STOP processing was successful.
SQL1064N  DB2STOP processing was successful.
04/27/2017 04:36:39     0   0   SQL1063N  DB2START processing was successful.
SQL1063N  DB2START processing was successful.
v97_09a@host2:~> db2 connect to tstv97

   Database Connection Information

 Database server        = DB2/LINUXX8664 9.7.9
 SQL authorization ID   = V97_09A
 Local database alias   = TSTV97

v97_09a@host2:~> db2 "select dbpartitionnum, substr(type,1,20) as type, substr(path,1,100) as path from sysibmadm.dbpaths"

DBPARTITIONNUM TYPE                 PATH
-------------- -------------------- ----------------------------------------------------------------------------------------------------
             0 LOGPATH              /tmp/newpath/v97_09a/NODE0000/SQL00001/SQLOGDIR/
             0 DB_STORAGE_PATH      /tmp/newpath/
             0 LOCAL_DB_DIRECTORY   /tmp/newpath/v97_09a/NODE0000/sqldbdir/
             0 DBPATH               /tmp/newpath/v97_09a/NODE0000/SQL00001/

  4 record(s) selected.
```

## How to change the Database Name using db2relocatedb command?
<https://www.ibm.com/support/pages/how-change-database-name-using-db2relocatedb-command>
