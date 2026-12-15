# Exporting MON_GET Results and Analyzing Them in Another Database

-- Use the same Db2 level for the analysis database as for the database the data was collected from  

```
-- Create mon_get table to insert collected data
$ cat mon_get_pkg_cache_stmt.ddl
CREATE VIEW MON_VIEW AS SELECT * FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL,NULL,NULL,-1));

CREATE TABLE MON_GET_PKG_CACHE_STMT_TABLE LIKE MON_VIEW;
ALTER TABLE MON_GET_PKG_CACHE_STMT_TABLE ADD COLUMN MONITOR_TIME TIMESTAMP;

DROP VIEW MON_VIEW;
```

-- Collect data and export to file  
```
# Usage
if [ $# -ne 1 ]
then
echo "Usage: ./collect_stats.sh <db name>"
```

exit 1  
```
fi

DB=$1

TS=`date '+%Y-%m-%d-%H.%M.%S'`

mkdir MON_GET_PKG_LOB_DIR.$TS
db2 "export to mon_get_pkg_cache_stmt.$TS of ixf lobs to MON_GET_PKG_LOB_DIR.$TS modified by lobsinfile SELECT * FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL,NULL,NULL,-1))"

db2 connect reset
db2 terminate

-- Add timestamp at the end of line of load file and import data to mon_get table
#!/usr/bin/ksh

# Usage
if [ $# -lt 3 ]
then
echo "Usage: ./load2montab.sh <db name> <mon_get table name> <load file name>"
echo "Usage: ./load2montab.sh <db name> <mon_get table name> <load file name> <load lob directory name>"
echo "ex:"
echo "if file name is mon_get_pkg_cache_stmt.2014-08-07-21.17.54"
echo "./load2tab.sh nts_db MON_GET_PKG_CACHE_STMT mon_get_pkg_cache_stmt MON_GET_PKG_LOB_DIR"
```

exit 1  
```
fi

DB=$1
MON_TAB=$2
FILE=$3

if [ $# -eq 4 ]
then
LOB_DIRECTORY=$4
fi

db2 connect to $DB

for f in $FILE.*
do
word_cnum=`echo $f | wc -c`

let word_cnum-=1

#last=`echo $f | cut -c$word_cnum`
first=$(($word_cnum-18))
last=$word_cnum

TS=`echo $f | cut -c$first-$last`
lob_dir="$LOB_DIRECTORY.$TS"

# Append timestamp to each line
#set -x
#load_file="$f.ts"
#set +x
#awk ' { print $0 ,",\"'$TS'\"" } ' $f > $f.ts

# Load into mon_get table
if [ $# -eq 3 ]
then
set -x
#db2 "import from $f of ixf commitcount 2000 insert into $MON_TAB"
db2 "load from $f of ixf insert into $MON_TAB"
db2 "update $MON_TAB set monitor_time = '$TS' where monitor_time is NULL"
set +x
else
set -x
#db2 "import from $f of ixf lobs from $lob_dir modified by lobsinfile forcein commitcount 2000 insert into $MON_TAB"
db2 "load from $f of ixf lobs from $lob_dir modified by lobsinfile insert into $MON_TAB"
db2 "update $MON_TAB set monitor_time = '$TS' where monitor_time is NULL"
set +x
fi

#rm $f.ts
done

db2 connect reset
db2 terminate

(db2inst1@aixhost) /work/test
$ db2 -tvf mon_get.sql
SELECT COUNT(*) FROM MON_GET_PKG_CACHE_STMT

1
```

## 4

```
1 record(s) selected.

SELECT MONITOR_TIME , EXECUTABLE_ID , SUBSTR(NUM_EXECUTIONS,1,6) NUM_EXECUTIONS , SUBSTR(NUM_EXEC_WITH_METRICS, 1, 6) NUM_EXEC_WITH_METRICS , SUBSTR(PREP_TIME, 1, PREP_TIME , SUBSTR(TOTAL_ACT_TIME, 1, 8)OTAL_ACT_TIME , SUBSTR(TOTAL_ACT_WAIT_TIME, 1, TAL_ACT_WAIT_TIME , SUBSTR(TOTAL_CPU_TIME, 1, TOT_CPU_TIME , SUBSTR(STMT_EXEC_TIME, 1, STMT_EC_TIME , SUBSTR(CF_WAIT_TIME, 1, CF_WAITIME FROM MON_GET_PKG_CACHE_STMT ORDER BY MONITOR_TIME

MONITOR_TIME EXECUTABLE_ID NUM_EXECUTIONS NUM_EXEC_WITH_METRICS PREP_TIME TOTAL_ACT_TIME TOTAL_ACT_WAIT_TIME TOTAL_CPU_TIME STMT_EXEC_TIME CF_WAIT_TIME
-------------------------- ------------------------------------------------------------------- -------------- --------------------- --------- -------------- ------------------- -------------- -------------- ------------
```

2014-08-07-21.17.54.000000 x'000000010000000000000000000770AE00000000000220140807201949933547' 1 1 12 131764 103714 55855485 131764 103710  
2014-08-07-21.17.54.000000 x'0000000100000000000000000007754200000000000220140807202904152308' 3 3 71 1022603 902365 19623347 1022603 902364  
2014-08-07-21.20.18.000000 x'000000010000000000000000000770AE00000000000220140807201949933547' 1 1 12 131764 103714 55855485 131764 103710  
2014-08-07-21.20.18.000000 x'0000000100000000000000000007754200000000000220140807202904152308' 4 4 71 1147872 1000580 25146401 1147872 1000579  

```
4 record(s) selected.
```
