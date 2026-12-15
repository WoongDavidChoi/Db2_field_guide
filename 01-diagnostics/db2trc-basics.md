# db2trc 기본 사용법

## full db2trc

```
db2trc on -t -f db2trc.dmp

db2 connect to <dbname>

db2trc off
db2trc fmt db2trc.dmp db2trc.fmt
db2trc flw -t db2trc.dmp db2trc.flw
```

## memory db2trc

<https://www.ibm.com/support/pages/how-set-large-trace-buffer-db2-luw>  

```
db2set DB2TRC_DEF_BUFFSIZE=1g
db2stop/db2start

db2trc on -t -i 1g

# problem SQL or command execution

db2trc dump db2trc.dmp
db2trc off
db2trc fmt db2trc.dmp db2trc.fmt
db2trc flw -t db2trc.dmp db2trc.flw
```

- MAX buffer size is 1GB. If it's bigger, DBI1301E returns.

## apphdl db2trc

```
$ trc.ksh
db2 connect to <dbname>

applid=`db2 -x "select application_id() from sysibm.sysdummy1"`
applhd=`db2 list applications | grep $applid | awk '{print $3 }'`

db2trc on -t -apphdl $applhd -f db2trc.dmp

# problem SQL

db2trc off
db2trc fmt db2trc.dmp db2trc.fmt
db2trc flw -t db2trc.dmp db2trc.flw
db2 terminate
```

## db2trc with sleep, delay

### 1. Turn on db2trc with -debug so that processing is suspended for two minutes:

```
db2trc on -f db2trc.dmp -m DBAPPEXT_UTIL,SQLE,SQLO,SQLOMEM,SQLER,SQLR,SQLRI,SQLJS -debug "DB2.DBAPPEXT_UTIL.adminListDbPaths.1337" -sleep 120
```

### 2. Then issue this query which will suspend for two minutes because of the db2trc command above:

```
db2 "select * from sysibmadm.dbpaths"
```

### 3. While that query is suspended issue the following db2pd commands to gather various diagnostics:

```
db2pd -dump all -alldbs -applications -agents -edus > out.db2pd.apps
db2pd -db <dbname> -listcb > out.db2pd.listcb
db2pd -memsets -mempools > out.db2pd.memsets
db2pd -memblocks > out.db2pd.memblocks
db2pd -db <dbname> -memblocks > out.db2pd.memblocks.db
```

### 4. Once that query returns (with failure because of the dbpath issue), turn off trace:

```
db2trc off

5. Then provide the db2trc.dmp file, the out.db2pd.* diagnostics files and the contents of the DB2DUMP directory (especially the *.dump.bin and *.stack.txt files - but we really want everything in the directory)
```

## cftrc

for cnt in 1 2  
```
do
echo "==> Turning on member trace : round $cnt "
db2trc on -t -i 1024M
echo "==> Turning on cf trace : round $cnt"
db2trc cf on
echo "==> Waiting for 10 seconds : round $cnt"
sleep 10
echo "==> cf dump : round $cnt"
db2trc cf dmp cftrc.dmp.$cnt
db2trc stop
echo "==> member dump : round $cnt"
db2trc dmp db2trc.dmp.$cnt
db2trc cf off
db2trc off
db2pd -inst -alldbs > db2pd.out.$cnt
done
```

## reference

Error report: when we use bigger value than 1G for DB2TRC_DEF_BUFFSIZE  
```
$ db2set db2set DB2TRC_DEF_BUFFSIZE=1.1G
$ db2set db2set DB2TRC_DEF_BUFFSIZE=2G

DBI1301E  The registry variable was not updated because an invalid value
      was specified.
```

## db2trc -perfcount

```
#!/usr/bin/ksh

db2 connect to tstv105

db2trc on -perfcount -t

db2 +c "select * from TABLE(mon_get_database(-1))"
sleep 5
db2 commit

db2trc dmp db2trc.perf.dmp
db2trc off
db2trc perffmt db2trc.perf.dmp db2trc.perf.fmt

db2 terminate

db2trc flw -t trc.dmp trc.flw
```
