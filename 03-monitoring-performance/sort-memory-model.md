# Sort memory 모델 (shared / private / hybrid)

**한국어** | [English](./sort-memory-model.en.md)

Db2의 sort 메모리는 `SHEAPTHRES`(인스턴스) 값과 몇 가지 설정에 따라 세 가지 모델 중 하나로 동작합니다.
어떤 모델인지에 따라 sortheap을 어디서 할당하는지, STMM이 sort 메모리를 튜닝하는지가 달라집니다.

| 모델 | 조건 | sortheap 할당 위치 | STMM 튜닝 |
| --- | --- | --- | --- |
| Shared | `SHEAPTHRES = 0` (기본값) | database shared memory의 `SHEAPTHRES_SHR` | 됨 |
| Private | `SHEAPTHRES != 0`이고 shared sort가 필요 없는 설정 | 에이전트 private memory | 안 됨 |
| Hybrid | `SHEAPTHRES != 0`이지만 shared sort가 필요한 설정 | 필요한 작업만 shared, 나머지는 private | 안 됨 |

## Hybrid가 되는 설정

`SHEAPTHRES`가 0이 아니어도, 아래 중 하나라도 켜져 있으면 shared sort memory가 쓰입니다.

- `INTRA_PARALLEL = YES`
- connection concentrator 사용 (`MAX_CONNECTIONS > MAX_COORDAGENTS`)
- `DB2_WORKLOAD=ANALYTICS`

## Private 모델에서 실패하는 작업

shared sort memory를 쓸 수 없으면 아래 작업이 에러로 끝납니다.

- XML 테이블에 LOAD
- column-organized(BLU) 테이블 쿼리
- intra-parallel 처리를 요청하는 애플리케이션

이런 에러가 나면 shared 모델로 바꿉니다.

```
db2 update dbm cfg using SHEAPTHRES 0
db2stop
db2start
db2 update db cfg for <dbname> using SHEAPTHRES_SHR <적절한 값 또는 AUTOMATIC>
```

참고: [sheapthres - Sort heap threshold](https://www.ibm.com/docs/en/db2/11.5?topic=parameters-sheapthres-sort-heap-threshold)
