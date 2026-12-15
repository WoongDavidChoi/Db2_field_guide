# Db2 LUW Tech Notes

[한국어](./README.kr.md) | **English**

A collection of technical notes that I tested and wrote up myself while supporting Db2 for Linux, UNIX and Windows.
They cover topics that come up often in practice: diagnostics, performance, locking, backup and recovery, HADR, JDBC and more.

> Host names, IP addresses, users and paths in the examples have been replaced with values unrelated to any real environment. Behavior can differ between versions, so check the official documentation as well.

Some notes have an English translation (`*.en.md`). In the list below, notes marked *(Korean)* have not been translated yet.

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

53 notes in total (plus 15 English translations)

### Diagnostics (trace, db2diag, core, FODC)

- [AIX: Viewing the Stack from a Core File with dbx](01-diagnostics/aix-core-to-dbx.md) *(Korean)*
- [snapcore: Why You Need It and How to Use It](01-diagnostics/aix-snapcore.en.md) ([KO](01-diagnostics/aix-snapcore.md))
- [Enabling Core Dumps and Setting the FODC Dump Path](01-diagnostics/core-dump-setup.en.md) ([KO](01-diagnostics/core-dump-setup.md))
- [Filtering the db2diag Log](01-diagnostics/db2diag-filtering.md) *(Korean)*
- [Finding the Top CPU EDUs in db2fodc -cpu full](01-diagnostics/db2fodc-cpu-full-top-edus.en.md) ([KO](01-diagnostics/db2fodc-cpu-full-top-edus.md))
- [Collecting Stacks with db2pd -stack all dumpdir](01-diagnostics/db2pd-stack-dumpdir.md) *(Korean)*
- [db2trc Basics](01-diagnostics/db2trc-basics.md) *(Korean)*
- [Automatically Dumping/Stopping db2trc on a Specific Error (db2pdcfg + db2cos)](01-diagnostics/db2trc-stop-on-error-with-db2pdcfg.md) *(Korean)*
- [A Real SEGV vs. kill -11 (Db2 Signal Handler)](01-diagnostics/signal-handler-segv-vs-kill.en.md) ([KO](01-diagnostics/signal-handler-segv-vs-kill.md))

### Query Tuning (explain, access plan)

- [Explain: db2exfmt and Getting the Access Plan from the Package Cache](02-query-tuning/explain-and-access-plan.en.md) ([KO](02-query-tuning/explain-and-access-plan.md))
- [Finding the Parameter Marker Values of an Executed Statement](02-query-tuning/parameter-marker-values.en.md) ([KO](02-query-tuning/parameter-marker-values.md))
- [Collecting the Plans of Every SQL Statement Inside a Procedure or Function](02-query-tuning/routine-sql-explain.en.md) ([KO](02-query-tuning/routine-sql-explain.md))
- [Collecting Section Actuals](02-query-tuning/section-actuals.en.md) ([KO](02-query-tuning/section-actuals.md))

### Monitoring and Performance

- [Calculating the Buffer Pool Hit Ratio](03-monitoring-performance/bufferpool-hit-ratio.md)
- [Collecting and Interpreting Performance Data with db2mon](03-monitoring-performance/db2mon.md) *(Korean)*
- [Checking Memory with db2pd](03-monitoring-performance/db2pd-memory-tracking.md)
- [Collecting Data for High CPU](03-monitoring-performance/high-cpu-data-collection.md)
- [Checking Log Usage and the Oldest Transaction](03-monitoring-performance/log-space-usage.md)
- [Exporting MON_GET Results and Analyzing Them in Another Database](03-monitoring-performance/mon-get-export-load.md) *(Korean)*
- [Sort Memory Models (Shared / Private / Hybrid)](03-monitoring-performance/sort-memory-model.en.md) ([KO](03-monitoring-performance/sort-memory-model.md))
- [Finding the Application That Uses the Most Temporary Table Space](03-monitoring-performance/temp-tablespace-top-consumer.md) *(Korean)*
- [Collecting Performance Data on Windows](03-monitoring-performance/windows-perf-data-collection.en.md) ([KO](03-monitoring-performance/windows-perf-data-collection.md))

### Locking

- [DB2_CAPTURE_LOCKTIMEOUT (Old Way but Still Working)](04-locking/db2-capture-locktimeout.md)
- [Comparing DB2_EVALUNCOMMITTED Behavior](04-locking/db2-evaluncommitted.md) *(Korean)*
- [Comparing db2pd -lock / -wlock / -eve](04-locking/db2pd-lock-wlock-eve.md)
- [Deadlock Technote Scratchpad and Test Cases](04-locking/deadlock-event-monitor.md) *(Korean)*
- [Two Types of Lock Escalation](04-locking/lock-escalation.md)
- [Locking Event Monitor Scratchpad and Test Cases](04-locking/lock-timeout-event-monitor.md)
- [Decoding a Lock Name](04-locking/lockname-decoding.en.md) ([KO](04-locking/lockname-decoding.md))

### Backup and Recovery

- [Monitoring Backup Progress](05-backup-recovery/backup-progress-monitoring.md) *(Korean)*
- [db2fmtlog](05-backup-recovery/db2fmtlog.md)
- [LIST HISTORY Code Reference](05-backup-recovery/list-history-codes.md) *(Korean)*
- [Using the Overflow Log Path](05-backup-recovery/overflow-logpath.en.md) ([KO](05-backup-recovery/overflow-logpath.md))
- [Notes on Rollforward Behavior (bad log, logtarget)](05-backup-recovery/rollforward-behaviour-notes.md) *(Korean)*
- [Table Space-Level Restore and Rollforward Scenarios](05-backup-recovery/tablespace-level-recovery.md) *(Korean)*

### Storage

- [Automatic Storage Behavior (Stripe Set)](06-storage/automatic-storage-behavior.md)
- [Moving Database Files with db2relocatedb](06-storage/db2relocatedb.md)
- [Lowering the High Water Mark](06-storage/high-water-mark.md)
- [Converting a Regular DMS Table Space to LARGE](06-storage/regular-to-large-tablespace.md)

### SQL and Objects

- [Checking Authorities and Privileges](07-sql-objects/check-authorities.md) *(Korean)*
- [Types of Compression Options](07-sql-objects/compression-options.md) *(Korean)*
- [Checking Database Paths and DIAGPATH](07-sql-objects/db-paths.md) *(Korean)*
- [Reproducing Invalid Objects](07-sql-objects/invalid-object-repro.md) *(Korean)*
- [Checking the Applied db2set Registry Values](07-sql-objects/registry-values-in-memory.md)
- [Checking the Package Name of a Routine](07-sql-objects/routine-package-name.md)
- [Reproducing Set Integrity Pending](07-sql-objects/set-integrity-pending.en.md) ([KO](07-sql-objects/set-integrity-pending.md))

### High Availability (HADR, TSA)

- [LOAD COPY YES in HADR](08-high-availability/hadr-load-copy-yes.md)
- [HADR Network Throughput Test (python socket + dd)](08-high-availability/hadr-network-throughput-test.en.md) ([KO](08-high-availability/hadr-network-throughput-test.md))
- [Setting Up HADR Reads on Standby](08-high-availability/hadr-reads-on-standby.md)
- [TSA (db2haicu) Networks and the Virtual IP](08-high-availability/tsa-network-vip.en.md) ([KO](08-high-availability/tsa-network-vip.md))

### JDBC / Java

- [Creating a Java Stored Procedure and Deploying It as a JAR](09-jdbc/java-stored-procedure.md) *(Korean)*
- [Checking the JDK and JCC Driver Versions](09-jdbc/jcc-version-check.md) *(Korean)*
- [JDBC Isolation Levels and Verifying What Is Applied](09-jdbc/jdbc-isolation-level.md) *(Korean)*

## References

- [Db2 for LUW official documentation](https://www.ibm.com/docs/en/db2)
