# High cpu data collection

Here, we have the data collection script for  

### 1. single machine : highcpu.ksh

### 2. multiple machine

#### 2-1. admin node server : highcpu_admin.ksh

#### 2-2. other server : highcpu.ksh

### 1. highcpu.ksh

```
$ cat highcpu.ksh
#/usr/bin/ksh

set -x

#Setting Info
PMRID=testcase
DBNAME=tstv105
INTV=5
IOINTV=15
CNT=3

if [ -d $PMRID ];then
    cd $PMRID
else
    mkdir $PMRID
    cd $PMRID
fi

#OS data
TS=`date +'%Y-%m-%d-%H.%M.%S'`
iostat -d $IOINTV > iostat_d.$TS 2>&1 &
IOD_PID=$!
iostat -D $IOINTV > iostat_D.$TS 2>&1 &
IODD_PID=$!
vmstat -tw $INTV > vmstat.$TS 2>&1 &
VM_PID=$!

#DB2 data
db2 connect to $DBNAME

db2 update monitor switches using bufferpool on sort on timestamp on table on lock on uow on

sleep 30

I=0
while [[ $I -lt CNT ]]
do
    TS=`date +'%Y-%m-%d-%H.%M.%S'`
    ps aux > ps.aux.$TS
    db2pd -alldbp -edus > db2pd.edus.$TS
    db2pd -alldbp -agent > db2pd.agent.$TS
    db2pd -alldbp -latches > db2pd.latches.$TS
    db2pd -alldbp -db $DBNAME -app > db2pd.$DBNAME.app.$TS
    db2pd -alldbp -db $DBNAME -dyn > db2pd.$DBNAME.dyn.$TS
    db2pd -alldbp -db $DBNAME -apinfo > db2pd.apinfo.$TS
    db2 get snapshot for database on $DBNAME > dbsnap.$TS
    db2 get snapshot for applications on $DBNAME > appsnap.$TS
    db2 get snapshot for dynamic sql on $DBNAME > dynsnap.$TS

    tprof -skeul -E -x "sleep 60"
    mv sleep.prof sleep.prof.$TS

    sleep 60
    I=$((I+1))

    echo "[INFO] collecting $I / $CNT data done"
```

done &  

```
TS=`date +'%Y-%m-%d-%H.%M.%S'`
db2trc on -t -f db2trc.$TS.dmp

# problem reproduce
db2 "select 1 from sysibm.sysdummy1"

db2trc off
db2trc fmt db2trc.$TS.dmp db2trc.$TS.fmt
db2trc flw -t db2trc.$TS.dmp db2trc.$TS.flw

db2 terminate
kill $IOD_PID
kill $IODD_PID
kill $VM_PID
```

### 2. highcpu_admin.ksh

```
$ cat highcpu_admin.ksh
#/usr/bin/ksh

set -x

#Setting Info
PMRID=testcase
DBNAME=tstv105
INTV=5
IOINTV=15
CNT=3

if [ -d $PMRID ];then
    cd $PMRID
else
    mkdir $PMRID
    cd $PMRID
fi

#OS data
TS=`date +'%Y-%m-%d-%H.%M.%S'`
iostat -d $IOINTV > iostat_d.$TS 2>&1 &
IOD_PID=$!
iostat -D $IOINTV > iostat_D.$TS 2>&1 &
IODD_PID=$!
vmstat -tw $INTV > vmstat.$TS 2>&1 &
VM_PID=$!

#DB2 data
db2 connect to $DBNAME

db2 update monitor switches using bufferpool on sort on timestamp on table on lock on uow on

sleep 30

I=0

while [[ $I -lt CNT ]]
do
    TS=`date +'%Y-%m-%d-%H.%M.%S'`
    ps aux > ps.aux.$TS
    db2pd -alldbp -edus > db2pd.edus.$TS
    db2pd -alldbp -agent > db2pd.agent.$TS
    db2pd -alldbp -latches > db2pd.latches.$TS
    db2pd -alldbp -db $DBNAME -app > db2pd.$DBNAME.app.$TS
    db2pd -alldbp -db $DBNAME -dyn > db2pd.$DBNAME.dyn.$TS
    db2pd -alldbp -db $DBNAME -apinfo > db2pd.apinfo.$TS
    db2 get snapshot for database on $DBNAME global > dbsnap_global.$TS
    db2 get snapshot for applications on $DBNAME global > appsnap_global.$TS
    db2 get snapshot for dynamic sql on $DBNAME global > dynsnap_global.$TS

    db2 get snapshot for database on $DBNAME > dbsnap.$TS
    db2 get snapshot for applications on $DBNAME > appsnap.$TS
    db2 get snapshot for dynamic sql on $DBNAME > dynsnap.$TS

    tprof -skeul -E -x "sleep 60"
    mv sleep.prof sleep.prof.$TS

    sleep 60
    I=$((I+1))

    echo "[INFO] collecting $I / $CNT data done"
```

done &  

```
TS=`date +'%Y-%m-%d-%H.%M.%S'`
db2trc on -t -f db2trc.$TS.dmp

# problem reproduce
db2 "select 1 from sysibm.sysdummy1"

db2trc off
db2trc fmt db2trc.$TS.dmp db2trc.$TS.fmt
db2trc flw -t db2trc.$TS.dmp db2trc.$TS.flw

db2 terminate
kill $IOD_PID
kill $IODD_PID
kill $VM_PID
```

## Window version

```
$ cat db2_gather_data.cmd

@echo off

rem ===== Beginning of the script ======================================

IF %1.==. GOTO No1

rem IF %2.==. GOTO No1

rem Get the datetime in a format that can go in a filename

db2 connect to %1

db2 update monitor switches using bufferpool on lock on sort on statement on table on timestamp on uow on
```

rem loop start here  

```
set loopcount=10
```

:loop  

```
set _my_datetime=%date%_%time%
set _my_datetime=%_my_datetime: =_%
set _my_datetime=%_my_datetime::=_%
set _my_datetime=%_my_datetime:/=_%
set _my_datetime=%_my_datetime:.=_%

echo %_my_datetime%
```

rem db2 data gathering  

```
db2pd -edus > edu_%_my_datetime%.txt
db2pd -agent > age_%_my_datetime%.txt
db2pd -db %1 -apinfo > apinfo_%_my_datetime%.txt
db2pd -db %1 -appl -trans -lock > appl_trans_lock_%_my_datetime%.txt
db2pd -db %1 -active > active_%_my_datetime%.txt
db2pd -db %1 -dyn > dyn_%_my_datetime%.txt

db2pd -latch > latch_%_my_datetime%.txt
db2pd -stack all

db2pd -db %1 -bufferpool > bufferpool_%_my_datetime%.txt
db2pd -dbptnmem > dbptnmem_%_my_datetime%.txt
db2pd -inst -db %1 -memset > memset_%_my_datetime%.txt
db2pd -inst -db %1 -mempool > mempool_%_my_datetime%.txt

rem db2pd -vmstat 1 5 %2 > vmstat_%_my_datetime%.txt

db2 get snapshot for dbm > dbmsnap_%_my_datetime%.txt
db2 get snapshot for applications on %1 > appsnap_%_my_datetime%.txt
db2 get snapshot for database on %1 > dbsnap_%_my_datetime%.txt
db2 get snapshot for bufferpools on %1 > buffsnap_%_my_datetime%.txt
db2 get snapshot for tablespaces on %1 > tbssnap_%_my_datetime%.txt
db2 get snapshot for tables on %1 > tablesnap_%_my_datetime%.txt
db2 get snapshot for dynamic sql on %1 > dynsnap_%_my_datetime%.txt

db2 "call monreport.currentsql" > mon_sql_%_my_datetime%.txt
db2 "call monreport.lockwait" > mon_lockwait_%_my_datetime%.txt
db2 "export to MON_GET_PKG_CACHE_STMT_%_my_datetime%.ixf of ixf messages MON_GET_PKG_CACHE_STMT_%_my_datetime%.export.msg SELECT * FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL,NULL,NULL,-1))"

set /a loopcount=loopcount-1
if %loopcount%==0 goto exitloop
timeout /t 300 /nobreak
```

goto loop  
:exitloop  

rem endo of loop  

```
db2 terminate
```

goto End1  

```
:No1

rem Echo "usage : %0 dbname hostname"
Echo "usage : %0 dbname"

:End1

rem ===== end of the script ======================================
```

## Window simpler version

```
@echo off

rem ===== Beginning of the script ======================================

IF %1.==. GOTO No1

rem IF %2.==. GOTO No1

rem Get the datetime in a format that can go in a filename

db2 connect to %1

db2 update monitor switches using bufferpool on lock on sort on statement on table on timestamp on uow on
```

rem loop start here  

```
set loopcount=5
```

:loop  

```
set _my_datetime=%date%_%time%
set _my_datetime=%_my_datetime: =_%
set _my_datetime=%_my_datetime::=_%
set _my_datetime=%_my_datetime:/=_%
set _my_datetime=%_my_datetime:.=_%

echo %_my_datetime%
```

rem db2 data gathering  

```
db2pd -edus > edu_%_my_datetime%.txt
db2pd -agent > age_%_my_datetime%.txt
db2pd -eve > eve_%_my_datetime%.txt
db2pd -stack all

db2pd -vmstat 1 10 %2 > vmstat_%_my_datetime%.txt

db2 "call monreport.currentsql" > mon_sql_%_my_datetime%.txt
db2 "call monreport.lockwait" > mon_lockwait_%_my_datetime%.txt
db2 "export to MON_GET_PKG_CACHE_STMT_%_my_datetime%.ixf of ixf messages MON_GET_PKG_CACHE_STMT_%_my_datetime%.export.msg SELECT * FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL,NULL,NULL,-1))"

set /a loopcount=loopcount-1
if %loopcount%==0 goto exitloop
timeout /t 30 /nobreak
```

goto loop  
:exitloop  

rem endo of loop  

```
db2 terminate
```

goto End1  

```
:No1

rem Echo "usage : %0 dbname hostname"
Echo "usage : %0 dbname"

:End1

rem ===== end of the script ======================================
```
