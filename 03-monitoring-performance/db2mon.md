# Collecting and Interpreting Performance Data with db2mon

## db2mon study - 20210602

### 1. db2mon is already installed in v11.1.3.3 or higher: sqllib/samples/perf

```
$HOME/sqllib/samples/perf/db2mon.sh <dbname> > db2mon.`date +'%Y-%m-%d-%H.%M.%S'`
```

### 2. Analysis

<https://www.ibm.com/docs/en/db2/11.5?topic=tuning-collecting-reporting-performance-monitor-data>  

2-1. Use the "Throughput metrics at database level" section to identify work that is done by the system.  

```
DB#THRUP: Throughput metrics at database level
select min(ts_delta) ts_delta, member, decimal((sum(act_completed_total) / float(min(ts_delta))), 10, 1) as act_per_s, decimal((sum(total_app_commits) / float(min(ts_delta))), 10, 1) as cmt_per_s, decimal((sum(total_app_rollbacks) / float(min(ts_delta))), 10, 1) as rb_per_s, decimal((sum(deadlocks) / float(min(ts_delta))), 10, 1) as ddlck_per_s, decimal((sum(select_sql_stmts) / float(min(ts_delta))), 10, 1) as sel_p_s, decimal((sum(uid_sql_stmts) / float(min(ts_delta))), 10, 1) as uid_p_s, decimal((sum(rows_inserted) / float(min(ts_delta))), 10, 1) as rows_ins_p_s, decimal((sum(rows_updated) / float(min(ts_delta))), 10, 1) as rows_upd_p_s, decimal((sum(rows_returned) / float(min(ts_delta))), 10, 1) as rows_ret_p_s, decimal((sum(rows_modified) / float(min(ts_delta))), 10, 1) as rows_mod_p_s, decimal((sum(pkg_cache_inserts) / float(min(ts_delta))), 10, 1) as pkg_cache_ins_p_s, decimal((sum((pool_data_p_reads + pool_temp_data_p_reads + pool_index_p_reads + pool_temp_index_p_reads + pool_xda_p_reads + pool_temp_xda_p_reads + pool_col_p_reads + pool_temp_col_p_reads)) / float(min(ts_delta))) , 10, 1) as p_rd_per_s from mon_get_workload_diff where ts_delta > 0 group by member order by member asc with UR

TS_DELTA    MEMBER ACT_PER_S    CMT_PER_S    RB_PER_S     DDLCK_PER_S  SEL_P_S      UID_P_S      ROWS_INS_P_S ROWS_UPD_P_S ROWS_RET_P_S ROWS_MOD_P_S PKG_CACHE_INS_P_S P_RD_PER_S
----------- ------ ------------ ------------ ------------ ------------ ------------ ------------ ------------ ------------ ------------ ------------ ----------------- ------------
         30      0          1.0          0.0          0.0          0.0          0.0          0.8         20.3          0.0          0.0         20.3               1.3          0.8

  1 record(s) selected.
```

- ACT_PER_S: Activities per second(number of SQLs)
- CMT_PER_S: Commits per second
- RB_PER_S: Rollbacks per second
- DDLCK_PER_S: Deadlocks per second
- SEL_P_S: Select statements per second
- UID_P_S: Update/Insert/Delete statements per second
- ROWS_INS_P_S: Rows that are inserted per second

<br>
2-2. Use the "Time breakdown at database level" section to identify processing time for the database.  

```
DB#TIMEB: Time breakdown at database level (wait + processing)
select member, integer(sum(total_rqst_time)) as total_rqst_tm, decimal(sum(total_compile_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_compile, decimal(sum(total_section_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_section, decimal(sum(total_section_sort_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_sort, decimal(sum(total_col_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_col, decimal(sum(total_col_synopsis_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_col_synop, decimal(sum(total_commit_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_commit, decimal(sum(total_rollback_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_rback, decimal(sum(total_connect_request_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_conn, decimal(sum(total_routine_user_code_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_rtn_usr_code, decimal(sum(total_backup_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_backup, decimal(sum(total_index_build_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_idx_bld, decimal(sum(total_runstats_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_runstats, decimal(sum(total_reorg_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_reorg, decimal(sum(total_load_time) / float(sum(total_rqst_time)) * 100, 5, 2) as pct_load from mon_get_workload_diff group by member order by member asc with UR

MEMBER TOTAL_RQST_TM PCT_COMPILE PCT_SECTION PCT_SORT PCT_COL PCT_COL_SYNOP PCT_COMMIT PCT_RBACK PCT_CONN PCT_RTN_USR_CODE PCT_BACKUP PCT_IDX_BLD PCT_RUNSTATS PCT_REORG PCT_LOAD
------ ------------- ----------- ----------- -------- ------- ------------- ---------- --------- -------- ---------------- ---------- ----------- ------------ --------- --------
     0         30280        0.53        0.34     0.00    0.00          0.00       0.01      0.00     0.00            99.07       0.00        0.00         0.00      0.00     0.00

  1 record(s) selected.
```

- PCT_SECTION: processing and wait times for SQL statements

### reference: collect.sh 

```
$ cat collect.sh
#### START OF SCRIPT
#!/bin/ksh
# Check the usage
if [ $# -ne 1 ];then
        echo "usage $0 <dbname>"
        exit 1
fi
DB=$1
DIR=`date +%Y%m%d_%H%M`
mkdir -p $DIR

db2 connect to $DB

db2 update monitor switches using bufferpool on lock on sort on statement on table on timestamp on uow on

for i in 1 2 3 4 5 6
do
ds=`date +%Y%m%d_%H%M%S`
echo "###### COLLECTION ROUND $i ($ds) #######" |tee -a collect_log_$DIR.log
## collect db2pd
echo "Collecting db2pd/snapshot outputs - round $i." |tee -a collect_log_$DIR.log
db2pd -edus -file $DIR/db2pd.edus.$ds > /dev/null 2>&1
db2pd -agents -file $DIR/db2pd.agents.$ds > /dev/null 2>&1
db2pd -latches -file $DIR/db2pd.latches.$ds > /dev/null 2>&1
db2pd -db $DB -appl -trans -locks -wlocks -file $DIR/db2pd.appl.tran.locks.wlocks.$ds > /dev/null 2>&1
db2pd -db $DB -apinfo -file $DIR/db2pd.apinfo.$ds > /dev/null 2>&1
db2pd -db $DB -util -file $DIR/db2pd.util.$ds > /dev/null 2>&1
db2pd -db $DB -logs -file $DIR/db2pd.logs.$ds > /dev/null 2>&1
db2pd -db $DB -tcbstat index -file $DIR/db2pd.tcbstat.$ds > /dev/null 2>&1
db2pd -dbptnmen  -file $DIR/db2pd.dbptnmem.$ds > /dev/null 2>&1
db2pd -inst -db $DB -memset -file $DIR/db2pd.memset.$ds > /dev/null 2>&1
db2pd -inst -db $DB -mempool -file $DIR/db2pd.mempool.$ds > /dev/null 2>&1

## collect snapshot
db2 get snapshot for applications on $DB > $DIR/app.snap.$ds
db2 get snapshot for database manager > $DIR/dbm.snap.$ds
db2 get snapshot for database on $DB > $DIR/db.snap.$ds
db2 get snapshot for tablespaces on $DB > $DIR/tbsp.snap.$ds
db2 get snapshot for tables on $DB > $DIR/table.snap.$ds
db2 get snapshot for bufferpools on $DB > $DIR/bp.snap.$ds
db2 get snapshot for locks on $DB > $DIR/locks.snap.$ds

## collect monreport
echo "Collecting monreport outputs - round $i." |tee -a collect_log_$DIR.log
db2 "call monreport.lockwait" > $DIR/mon_lockwait.$ds
db2 "call monreport.currentsql" > $DIR/mon_cursql.$ds
db2 "call monreport.dbsummary(5)" > $DIR/mon_db2sum.$ds
db2 "call monreport.connection(5)" > $DIR/mon_con.$ds.ds

## collect db2mon script output
echo "Collecting db2mon outputs - round $i." |tee -a collect_log_$DIR.log
sh ./db2mon.sh $DB >> $DIR/db2mon_output_`date +%Y%m%d_%H%M%S`.out

#echo "Taking db2 stacks"
#stack give performance impact, uncomment this when advised by support only
#db2pd -stack all

# sleep is not necessary as we have delayed time when running db2mon.sh
#sleep 10

done

db2 get snapshot for dynamic sql on $DB > $DIR/dyn.$ds
db2pd -db $DB -dyn -file $DIR/db2pd.dyn.$ds > /dev/null 2>&1

db2 terminate
##### END OF SCRIPT
```


### reference: Collect vmstat/iostat in parallel.

(Linux)  
```
vmstat 1 | tee -a vmstat_`date +%Y%m%d_%H%M%S`.out
iostat -dxk 1 |tee -a iostat_`date +%Y%m%d_%H%M%S`.out

(AIX)
vmstat -Ilwt 1 | tee -a vmstat_`date +%Y%m%d_%H%M%S`.out
/usr/bin/iostat -R -a -T -D -l 5 >> iostat_`date +%Y%m%d_%H%M%S`.out
```
