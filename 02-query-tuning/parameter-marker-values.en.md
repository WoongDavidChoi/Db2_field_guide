# Finding the Parameter Marker Values of an Executed Statement

[한국어](./parameter-marker-values.md) | **English**

When a statement with parameter markers (`?`) is slow, you need the values that were actually passed in to reproduce it under the same conditions.
The package cache keeps **the input values of the longest-running execution**.

Related technote: <https://www.ibm.com/support/pages/node/6198433>

## 1. Find the STMTID

Package cache entries get evicted over time, so check right after the statement runs.

```
$ db2 "select executable_id, STMTID, planid, varchar(STMT_TEXT,50) as STMT_TEXT
       FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL,NULL,NULL,-1))
       WHERE STMT_TEXT like '%FROM employee e%'"

EXECUTABLE_ID                                                       STMTID               PLANID               STMT_TEXT
...
x'0100000000000000900100000000000000000000020020210303005853159978' -72936601112178188   -2668015987404168112 SELECT e.empno, e.lastname, d.deptna
```

Here the STMTID is `-72936601112178188`. You can also get the STMTID from the top SQL list in a db2mon report.

## 2. Look up the parameter marker values by STMTID

```
$ db2 "select executable_id, STMTID, PLANID, STMT_TEXT,
              XMLPARSE(DOCUMENT max_coord_stmt_exec_time_args) max_coord_stmt_exec_time_args
       FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL,NULL,NULL,-1))
       WHERE STMTID='-72936601112178188'"
```

The XML in the result (line breaks added for readability):

```
<max_coord_stmt_exec_time_args xmlns="http://www.ibm.com/xmlns/prod/db2/mon" release="11010202">
  <max_coord_stmt_exec_time_arg>
    <stmt_value_index>1</stmt_value_index>
    <stmt_value_isreopt id="0">no</stmt_value_isreopt>
    <stmt_value_isnull id="0">no</stmt_value_isnull>
    <stmt_value_type>CHAR</stmt_value_type>
    <stmt_value_data>000060</stmt_value_data>
  </max_coord_stmt_exec_time_arg>
  <max_coord_stmt_exec_time_arg>
    <stmt_value_index>2</stmt_value_index>
    <stmt_value_isreopt id="0">no</stmt_value_isreopt>
    <stmt_value_isnull id="0">no</stmt_value_isnull>
    <stmt_value_type>DECIMAL</stmt_value_type>
    <stmt_value_data>+0050000.00</stmt_value_data>
  </max_coord_stmt_exec_time_arg>
</max_coord_stmt_exec_time_args>
```

| Element | Meaning |
| --- | --- |
| `stmt_value_index` | Which parameter marker (1st, 2nd, ...) |
| `stmt_value_type` | Data type |
| `stmt_value_data` | Value |

In this example the first value is CHAR `'000060'` and the second is DECIMAL `50000`.

## 3. Reproduce with the same values (db2batch)

A statement with literals can get a different plan from the same statement with parameter markers, so it is more accurate to keep the markers and supply the values. Use `--#PARAM` in db2batch.

```
$ cat db2batch.param.in
--#BGBLK 1
--#PARAM '000060'
--#PARAM 50000
SELECT e.empno,
       e.lastname,
       d.deptname
FROM employee e,
     department d
WHERE e.workdept = d.deptno
  AND d.mgrno = ?
  AND e.salary > ?;
--#EOBLK

$ db2batch -d sample -f db2batch.param.in -i complete -o r 0 p 5 -r db2batch_param.out
```

- `--#BGBLK 1`: run the block once
- `--#PARAM`: one line per parameter marker, in order
