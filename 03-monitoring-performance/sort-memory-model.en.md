# Sort Memory Models (Shared / Private / Hybrid)

[한국어](./sort-memory-model.md) | **English**

Db2 sort memory works in one of three models, depending on `SHEAPTHRES` (instance level) and a few other settings.
The model decides where sortheap is allocated and whether STMM tunes sort memory.

| Model | Condition | Where sortheap comes from | STMM tuning |
| --- | --- | --- | --- |
| Shared | `SHEAPTHRES = 0` (default) | `SHEAPTHRES_SHR` in database shared memory | Yes |
| Private | `SHEAPTHRES != 0` and nothing needs shared sort | Agent private memory | No |
| Hybrid | `SHEAPTHRES != 0` but some setting needs shared sort | Shared only for operations that need it, private for the rest | No |

## Settings that make it hybrid

Even with a non-zero `SHEAPTHRES`, shared sort memory is used if any of the following is on:

- `INTRA_PARALLEL = YES`
- Connection concentrator (`MAX_CONNECTIONS > MAX_COORDAGENTS`)
- `DB2_WORKLOAD=ANALYTICS`

## Operations that fail under the private model

Without shared sort memory, these operations end with an error:

- LOAD into a table with XML columns
- Queries on column-organized (BLU) tables
- Applications that request intra-partition parallelism

If you hit one of these errors, switch to the shared model:

```
db2 update dbm cfg using SHEAPTHRES 0
db2stop
db2start
db2 update db cfg for <dbname> using SHEAPTHRES_SHR <appropriate value or AUTOMATIC>
```

Reference: [sheapthres - Sort heap threshold](https://www.ibm.com/docs/en/db2/11.5?topic=parameters-sheapthres-sort-heap-threshold)
