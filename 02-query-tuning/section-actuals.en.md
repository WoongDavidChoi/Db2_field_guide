# Collecting Section Actuals

[한국어](./section-actuals.md) | **English**

A normal explain in db2exfmt shows **estimates** only. To see how many rows each operator actually produced (actuals), collect the section and execution statistics together with an activity event monitor.
This helps when the optimizer picks a bad plan because the statistics do not match the real data.

## 1. Create a workload and an activity event monitor

Create a workload for the target application name and have it collect sections and values. The example below targets SQL run from the CLP (`db2bp`).

```
db2 "create workload myworkload applname ('db2bp') collect activity data with details, section and values"
db2 "create event monitor actevmon for activities write to table"
db2 "set event monitor actevmon state 1"
```

## 2. Run the problem SQL

```
# run the problem SQL here
```

## 3. Stop collecting and clean up

```
db2 "set event monitor actevmon state 0"
db2 drop event monitor actevmon
db2 alter workload myworkload disable
db2 drop workload myworkload
```

## 4. Export the result tables

Export the five tables created by the event monitor to keep them or to analyze them.

```
$ db2 list tables
Table/View                      Schema          Type
------------------------------- --------------- -----
ACTIVITYMETRICS_ACTEVMON        DB2INST1        T
ACTIVITYSTMT_ACTEVMON           DB2INST1        T
ACTIVITYVALS_ACTEVMON           DB2INST1        T
ACTIVITY_ACTEVMON               DB2INST1        T
CONTROL_ACTEVMON                DB2INST1        T

db2 "export to ACTIVITYMETRICS_ACTEVMON.del of del select * from ACTIVITYMETRICS_ACTEVMON"
db2 "export to ACTIVITYSTMT_ACTEVMON.del of del select * from ACTIVITYSTMT_ACTEVMON"
db2 "export to ACTIVITYVALS_ACTEVMON.del of del select * from ACTIVITYVALS_ACTEVMON"
db2 "export to ACTIVITY_ACTEVMON.del of del select * from ACTIVITY_ACTEVMON"
db2 "export to CONTROL_ACTEVMON.del of del select * from CONTROL_ACTEVMON"
```

Drop the tables when you are done.

```
db2 drop table ACTIVITYMETRICS_ACTEVMON
db2 drop table ACTIVITYSTMT_ACTEVMON
db2 drop table ACTIVITYVALS_ACTEVMON
db2 drop table ACTIVITY_ACTEVMON
db2 drop table CONTROL_ACTEVMON
```

## 5. View the plan with actuals

Call `EXPLAIN_FROM_ACTIVITY` for the collected activity and format it with db2exfmt; each operator then shows both the estimated and the actual row count. For a single query, the `db2caem` tool does the same thing for you.

```
db2caem -d <dbname> -st "<SQL statement>"
```

> In a DPF environment, collect on the coordinator partition (usually partition 0).
