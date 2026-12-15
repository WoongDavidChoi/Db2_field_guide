# log usage and oldest transaction check

1. log space usage check  

```
v105_08@host2:~/study> db2 -tvf tst.sql
SELECT total_log_available, total_log_used, 100 * ( total_log_used) / (total_log_used+ total_log_available) as log_pct_used,tot_log_used_top, sec_log_used_top, sec_logs_allocated FROM TABLE (MON_GET_TRANSACTION_LOG (-1) ) as logsTOTAL

TOTAL_LOG_AVAILABLE  TOTAL_LOG_USED       LOG_PCT_USED         TOT_LOG_USED_TOP     SEC_LOG_USED_TOP     SEC_LOGS_ALLOCATED
-------------------- -------------------- -------------------- -------------------- -------------------- --------------------
            52720150               267850                    0               267995                    0                    0

  1 record(s) selected.
```

2. oldest transaction check  
```
v105_08@host2:~/study> db2 -tvf tst1.sql
select integer(mtl.applid_holding_oldest_xact)     as "Oldest Transaction", integer(muow.uow_log_space_used /1024 / 1024)  as "Log used(Mb)", integer(muow.num_locks_held)                   as "Locks Held", integer(muow.client_idle_wait_time)            as "Idle (seconds)", time(muow.uow_start_time)                       as "UOW Start Time", time(muow.uow_stop_time)                       as "UOW Stop Time", muow.rows_returned                             as "Rows Returned", muow.rows_read                                 as "Rows Read", integer(muow.rows_inserted)                    as "Rows Inserted", integer(muow.rows_updated)                     as "Rows Updated", integer(muow.rows_deleted)                     as "Rows Deleted" from table(mon_get_transaction_log(-1)) mtl inner join table(mon_get_unit_of_work(null,-1)) muow on muow.member = mtl.member and muow.application_handle = mtl.applid_holding_oldest_xact

Oldest Transaction Log used(Mb) Locks Held  Idle (seconds) UOW Start Time UOW Stop Time Rows Returned        Rows Read            Rows Inserted Rows Updated Rows Deleted
------------------ ------------ ----------- -------------- -------------- ------------- -------------------- -------------------- ------------- ------------ ------------
             28014            0           4              0 06:51:24       -                                0                    0             0            0            0

  1 record(s) selected.
```
