# Db2 LUW Field Guide

A collection of technical notes that I tested and wrote up myself while supporting Db2 for Linux, UNIX and Windows.
They cover topics that come up often in practice: diagnostics, performance, locking, backup and recovery, HADR, JDBC and more.

> Host names, IP addresses, users and paths in the examples have been replaced with values unrelated to any real environment. Behavior can differ between versions, so check the official documentation as well.

## Contents

| Folder | Topic | Notes |
| --- | --- | --- |
| [01-diagnostics](01-diagnostics/) | Diagnostics (trace, db2diag, core, FODC) | 9 |
| [02-query-tuning](02-query-tuning/) | Query Tuning (explain, access plan) | 4 |
| [03-monitoring-performance](03-monitoring-performance/) | Monitoring and Performance | 9 |
| [04-locking](04-locking/) | Locking | 7 |
| [05-backup-recovery](05-backup-recovery/) | Backup and Recovery | 6 |
| [06-storage](06-storage/) | Storage | 4 |
| [07-sql-objects](07-sql-objects/) | SQL and Objects | 7 |
| [08-high-availability](08-high-availability/) | High Availability (HADR, TSA) | 4 |
| [09-jdbc](09-jdbc/) | JDBC / Java | 3 |

53 notes in total

### Diagnostics (trace, db2diag, core, FODC)

- [AIX: Viewing the Stack from a Core File with dbx](01-diagnostics/aix-core-to-dbx.md)
- [snapcore: Why You Need It and How to Use It](01-diagnostics/aix-snapcore.md)
- [Enabling Core Dumps and Setting the FODC Dump Path](01-diagnostics/core-dump-setup.md)
- [Filtering the db2diag Log](01-diagnostics/db2diag-filtering.md)
- [Finding the Top CPU EDUs in db2fodc -cpu full](01-diagnostics/db2fodc-cpu-full-top-edus.md)
- [Collecting Stacks with db2pd -stack all dumpdir](01-diagnostics/db2pd-stack-dumpdir.md)
- [db2trc Basics](01-diagnostics/db2trc-basics.md)
- [Automatically Dumping/Stopping db2trc on a Specific Error (db2pdcfg + db2cos)](01-diagnostics/db2trc-stop-on-error-with-db2pdcfg.md)
- [A Real SEGV vs. kill -11 (Db2 Signal Handler)](01-diagnostics/signal-handler-segv-vs-kill.md)

### Query Tuning (explain, access plan)

- [Explain: db2exfmt and Getting the Access Plan from the Package Cache](02-query-tuning/explain-and-access-plan.md)
- [Finding the Parameter Marker Values of an Executed Statement](02-query-tuning/parameter-marker-values.md)
- [Collecting the Plans of Every SQL Statement Inside a Procedure or Function](02-query-tuning/routine-sql-explain.md)
- [Collecting Section Actuals](02-query-tuning/section-actuals.md)

### Monitoring and Performance

- [Calculating the Buffer Pool Hit Ratio](03-monitoring-performance/bufferpool-hit-ratio.md)
- [Collecting and Interpreting Performance Data with db2mon](03-monitoring-performance/db2mon.md)
- [Checking Memory with db2pd](03-monitoring-performance/db2pd-memory-tracking.md)
- [Collecting Data for High CPU](03-monitoring-performance/high-cpu-data-collection.md)
- [Checking Log Usage and the Oldest Transaction](03-monitoring-performance/log-space-usage.md)
- [Exporting MON_GET Results and Analyzing Them in Another Database](03-monitoring-performance/mon-get-export-load.md)
- [Sort Memory Models (Shared / Private / Hybrid)](03-monitoring-performance/sort-memory-model.md)
- [Finding the Application That Uses the Most Temporary Table Space](03-monitoring-performance/temp-tablespace-top-consumer.md)
- [Collecting Performance Data on Windows](03-monitoring-performance/windows-perf-data-collection.md)

### Locking

- [DB2_CAPTURE_LOCKTIMEOUT (Old Way but Still Working)](04-locking/db2-capture-locktimeout.md)
- [Comparing DB2_EVALUNCOMMITTED Behavior](04-locking/db2-evaluncommitted.md)
- [Comparing db2pd -lock / -wlock / -eve](04-locking/db2pd-lock-wlock-eve.md)
- [Deadlock Technote Scratchpad and Test Cases](04-locking/deadlock-event-monitor.md)
- [Two Types of Lock Escalation](04-locking/lock-escalation.md)
- [Locking Event Monitor Scratchpad and Test Cases](04-locking/lock-timeout-event-monitor.md)
- [Decoding a Lock Name](04-locking/lockname-decoding.md)

### Backup and Recovery

- [Monitoring Backup Progress](05-backup-recovery/backup-progress-monitoring.md)
- [db2fmtlog](05-backup-recovery/db2fmtlog.md)
- [LIST HISTORY Code Reference](05-backup-recovery/list-history-codes.md)
- [Using the Overflow Log Path](05-backup-recovery/overflow-logpath.md)
- [Notes on Rollforward Behavior (bad log, logtarget)](05-backup-recovery/rollforward-behaviour-notes.md)
- [Table Space-Level Restore and Rollforward Scenarios](05-backup-recovery/tablespace-level-recovery.md)

### Storage

- [Automatic Storage Behavior (Stripe Set)](06-storage/automatic-storage-behavior.md)
- [Moving Database Files with db2relocatedb](06-storage/db2relocatedb.md)
- [Lowering the High Water Mark](06-storage/high-water-mark.md)
- [Converting a Regular DMS Table Space to LARGE](06-storage/regular-to-large-tablespace.md)

### SQL and Objects

- [Checking Authorities and Privileges](07-sql-objects/check-authorities.md)
- [Types of Compression Options](07-sql-objects/compression-options.md)
- [Checking Database Paths and DIAGPATH](07-sql-objects/db-paths.md)
- [Reproducing Invalid Objects](07-sql-objects/invalid-object-repro.md)
- [Checking the Applied db2set Registry Values](07-sql-objects/registry-values-in-memory.md)
- [Checking the Package Name of a Routine](07-sql-objects/routine-package-name.md)
- [Reproducing Set Integrity Pending](07-sql-objects/set-integrity-pending.md)

### High Availability (HADR, TSA)

- [LOAD COPY YES in HADR](08-high-availability/hadr-load-copy-yes.md)
- [HADR Network Throughput Test (python socket + dd)](08-high-availability/hadr-network-throughput-test.md)
- [Setting Up HADR Reads on Standby](08-high-availability/hadr-reads-on-standby.md)
- [TSA (db2haicu) Networks and the Virtual IP](08-high-availability/tsa-network-vip.md)

### JDBC / Java

- [Creating a Java Stored Procedure and Deploying It as a JAR](09-jdbc/java-stored-procedure.md)
- [Checking the JDK and JCC Driver Versions](09-jdbc/jcc-version-check.md)
- [JDBC Isolation Levels and Verifying What Is Applied](09-jdbc/jdbc-isolation-level.md)

## References

- [Db2 for LUW official documentation](https://www.ibm.com/docs/en/db2)
