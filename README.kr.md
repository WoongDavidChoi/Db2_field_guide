# Db2 LUW Tech Notes

**한국어** | [English](./README.md)

Db2 for Linux, UNIX and Windows를 지원하면서 직접 테스트하고 정리한 기술 노트 모음입니다.
진단, 성능, lock, 백업/복구, HADR, JDBC 등 실무에서 자주 만나는 주제를 다룹니다.

> 예제의 호스트 이름, IP, 사용자, 경로는 실제 환경과 무관한 값으로 바꿔 두었습니다. 버전에 따라 동작이 다를 수 있으니 공식 문서와 함께 확인하세요.

일부 문서는 영어 번역본(`*.en.md`)이 함께 있습니다.

## 목차

| 폴더 | 주제 | 문서 수 |
| --- | --- | --- |
| [01-diagnostics](01-diagnostics/README.kr.md) | 진단 (trace, db2diag, core, FODC) | 9 |
| [02-query-tuning](02-query-tuning/README.kr.md) | 쿼리 튜닝 (explain, access plan) | 4 |
| [03-monitoring-performance](03-monitoring-performance/README.kr.md) | 모니터링과 성능 | 9 |
| [04-locking](04-locking/README.kr.md) | Lock | 7 |
| [05-backup-recovery](05-backup-recovery/README.kr.md) | 백업과 복구 | 6 |
| [06-storage](06-storage/README.kr.md) | 스토리지 | 4 |
| [07-sql-objects](07-sql-objects/README.kr.md) | SQL과 객체 | 7 |
| [08-high-availability](08-high-availability/README.kr.md) | 고가용성 (HADR, TSA) | 4 |
| [09-jdbc](09-jdbc/README.kr.md) | JDBC / Java | 3 |

총 53개 문서 (영어 번역본 15개 별도)

### 진단 (trace, db2diag, core, FODC)

- [AIX: 코어 파일에서 dbx로 스택 보기](01-diagnostics/aix-core-to-dbx.md)
- [snapcore: 왜 필요하고 어떻게 쓰나](01-diagnostics/aix-snapcore.md) ([EN](01-diagnostics/aix-snapcore.en.md))
- [코어 덤프 활성화와 FODC 덤프 경로 설정](01-diagnostics/core-dump-setup.md) ([EN](01-diagnostics/core-dump-setup.en.md))
- [db2diag 로그 필터링](01-diagnostics/db2diag-filtering.md)
- [db2fodc -cpu full에서 CPU 상위 EDU 찾기](01-diagnostics/db2fodc-cpu-full-top-edus.md) ([EN](01-diagnostics/db2fodc-cpu-full-top-edus.en.md))
- [db2pd -stack all dumpdir로 스택 수집](01-diagnostics/db2pd-stack-dumpdir.md)
- [db2trc 기본 사용법](01-diagnostics/db2trc-basics.md)
- [특정 에러 시점에 db2trc 자동 덤프/중지 (db2pdcfg + db2cos)](01-diagnostics/db2trc-stop-on-error-with-db2pdcfg.md)
- [실제 SEGV와 kill -11의 차이 (Db2 시그널 핸들러)](01-diagnostics/signal-handler-segv-vs-kill.md) ([EN](01-diagnostics/signal-handler-segv-vs-kill.en.md))

### 쿼리 튜닝 (explain, access plan)

- [Explain: db2exfmt와 패키지 캐시에서 access plan 얻기](02-query-tuning/explain-and-access-plan.md) ([EN](02-query-tuning/explain-and-access-plan.en.md))
- [실행된 SQL의 parameter marker 값 찾기](02-query-tuning/parameter-marker-values.md) ([EN](02-query-tuning/parameter-marker-values.en.md))
- [프로시저/함수 안의 SQL plan 모두 수집하기](02-query-tuning/routine-sql-explain.md) ([EN](02-query-tuning/routine-sql-explain.en.md))
- [Section actuals 수집](02-query-tuning/section-actuals.md) ([EN](02-query-tuning/section-actuals.en.md))

### 모니터링과 성능

- [Bufferpool hit ratio calculation](03-monitoring-performance/bufferpool-hit-ratio.md)
- [db2mon으로 성능 데이터 수집과 해석](03-monitoring-performance/db2mon.md)
- [db2pd memory check](03-monitoring-performance/db2pd-memory-tracking.md)
- [High cpu data collection](03-monitoring-performance/high-cpu-data-collection.md)
- [log usage and oldest transaction check](03-monitoring-performance/log-space-usage.md)
- [MON_GET 결과를 export해서 다른 DB에서 분석](03-monitoring-performance/mon-get-export-load.md)
- [Sort memory 모델 (shared / private / hybrid)](03-monitoring-performance/sort-memory-model.md) ([EN](03-monitoring-performance/sort-memory-model.en.md))
- [Temp tablespace를 가장 많이 쓰는 애플리케이션 찾기](03-monitoring-performance/temp-tablespace-top-consumer.md)
- [Windows 성능 데이터 수집](03-monitoring-performance/windows-perf-data-collection.md) ([EN](03-monitoring-performance/windows-perf-data-collection.en.md))

### Lock

- [DB2_CAPTURE_LOCKTIMEOUT (old way but still working)](04-locking/db2-capture-locktimeout.md)
- [DB2_EVALUNCOMMITTED 동작 비교](04-locking/db2-evaluncommitted.md)
- [db2pd -lock / -wlock / -eve comparison](04-locking/db2pd-lock-wlock-eve.md)
- [Deadlock technote Scratchpad & Test Cases](04-locking/deadlock-event-monitor.md)
- [2 types of Lock escalation](04-locking/lock-escalation.md)
- [Locking event monitor Scratchpad & Test Cases](04-locking/lock-timeout-event-monitor.md)
- [Lockname 해석](04-locking/lockname-decoding.md) ([EN](04-locking/lockname-decoding.en.md))

### 백업과 복구

- [백업 진행 상황 모니터링](05-backup-recovery/backup-progress-monitoring.md)
- [db2fmtlog](05-backup-recovery/db2fmtlog.md)
- [LIST HISTORY 코드표](05-backup-recovery/list-history-codes.md)
- [Overflow log path 활용](05-backup-recovery/overflow-logpath.md) ([EN](05-backup-recovery/overflow-logpath.en.md))
- [Rollforward 동작 노트 (bad log, logtarget)](05-backup-recovery/rollforward-behaviour-notes.md)
- [테이블스페이스 레벨 restore와 rollforward 시나리오](05-backup-recovery/tablespace-level-recovery.md)

### 스토리지

- [Automatic storage behaviour (stripe set)](06-storage/automatic-storage-behavior.md)
- [db2relocatedb - move db files](06-storage/db2relocatedb.md)
- [Lower High water mark](06-storage/high-water-mark.md)
- [Converting a regular DB2 DMS tablespace to LARGE](06-storage/regular-to-large-tablespace.md)

### SQL과 객체

- [권한(authority/privilege) 조회](07-sql-objects/check-authorities.md)
- [압축 옵션 종류](07-sql-objects/compression-options.md)
- [DB 경로와 DIAGPATH 확인](07-sql-objects/db-paths.md)
- [Invalid 객체 재현](07-sql-objects/invalid-object-repro.md)
- [Applied db2set registry check](07-sql-objects/registry-values-in-memory.md)
- [check package name](07-sql-objects/routine-package-name.md)
- [Set integrity pending 재현](07-sql-objects/set-integrity-pending.md) ([EN](07-sql-objects/set-integrity-pending.en.md))

### 고가용성 (HADR, TSA)

- [LOAD COPY YES IN HADR](08-high-availability/hadr-load-copy-yes.md)
- [HADR 네트워크 처리량 테스트 (python socket + dd)](08-high-availability/hadr-network-throughput-test.md) ([EN](08-high-availability/hadr-network-throughput-test.en.md))
- [HADR Reads on Standby Setup](08-high-availability/hadr-reads-on-standby.md)
- [TSA(db2haicu) 네트워크와 가상 IP](08-high-availability/tsa-network-vip.md) ([EN](08-high-availability/tsa-network-vip.en.md))

### JDBC / Java

- [Java 저장 프로시저 만들고 JAR로 배포하기](09-jdbc/java-stored-procedure.md)
- [JDK와 JCC 드라이버 버전 확인](09-jdbc/jcc-version-check.md)
- [JDBC isolation level과 실제 적용 확인](09-jdbc/jdbc-isolation-level.md)

## 참고

- [Db2 for LUW 공식 문서](https://www.ibm.com/docs/en/db2)
