# Explain: db2exfmt and Getting the Access Plan from the Package Cache

[한국어](./explain-and-access-plan.md) | **English**

## 1. Create the explain tables (once)

```
db2 connect to <dbname>
db2 -tf $HOME/sqllib/misc/EXPLAIN.DDL
```

## 2. Explain a statement directly

To build a plan without running the SQL, set the explain mode to `EXPLAIN`.

```
db2 set current explain mode explain
# run the SQL to analyze here (it is not executed; only the plan is saved)
db2 set current explain mode no

db2exfmt -d <dbname> -g TIFC -w -1 -n % -s % -# 0 -o <name>.db2exfmt
```

If the explain tables are in a specific schema, add `-e <schema>`.

```
db2exfmt -d <dbname> -e <schemaname> -g TIFC -w -1 -n % -s % -# 0 -o <name>.db2exfmt
```

## 3. Get the plan of an already executed statement from the package cache (EXPLAIN_FROM_SECTION)

If the problem SQL has already run, the plan of the **section that actually ran** is more accurate than a fresh explain. This works only while the statement is still in the package cache.

### 3-1. Find the executable_id

Search with a unique part of the SQL text. The search is case-sensitive.

```
$ db2 "select * from employee"

$ db2 "SELECT INSERT_TIMESTAMP, executable_id, VARCHAR(STMT_TEXT, 200) AS TEXT
       FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL, NULL, NULL, -1)) AS T
       WHERE stmt_text LIKE '%select%employee'"

INSERT_TIMESTAMP           EXECUTABLE_ID                                                       TEXT
-------------------------- ------------------------------------------------------------------- ----------------------
2019-01-05-02.22.01.217841 x'0100000000000000010000000000000000000000020020190105022201217842' select * from employee
```

The db2mon report also lists the executable_id and stmtid of the top SQL, so you can take it from there.

### 3-2. Call EXPLAIN_FROM_SECTION

```
$ db2 "call EXPLAIN_FROM_SECTION(x'0100000000000000010000000000000000000000020020190105022201217842', 'M', NULL, 0, 'DB2INST1', ?, ?, ?, ?, ?)"

  Value of output parameters
  --------------------------
  Parameter Name  : EXPLAIN_SCHEMA
  Parameter Value : DB2INST1

  Parameter Name  : EXPLAIN_REQUESTER
  Parameter Value : DB2INST1

  Parameter Name  : EXPLAIN_TIME
  Parameter Value : 2019-01-05-02.25.17.842069

  Parameter Name  : SOURCE_NAME
  Parameter Value : SQLC2O27

  Parameter Name  : SOURCE_SCHEMA
  Parameter Value : NULLID

  Return Status = 0
```

- The second argument `'M'` means "look for the section in memory (the package cache)".
- The fifth argument is the schema that holds the explain tables.

### 3-3. Format with db2exfmt

```
db2exfmt -d sample -g TIC -w -1 -n % -s % -# 0 -o exfmt_from_section.out
```

## References

- [Investigating query performance using Explain information obtained from a section](https://www.ibm.com/docs/en/db2/11.5?topic=gcsei-example-investigating-query-performance-using-explain-information-obtained-from-section)
- To also see the actual row counts at run time (actuals): [section-actuals.en.md](section-actuals.en.md)
