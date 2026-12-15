# Collecting Performance Data on Windows

[한국어](./windows-perf-data-collection.md) | **English**

How to gather the data Db2 support needs when CPU is high or performance is poor on Windows.
Related technote: <https://www.ibm.com/support/pages/node/1284136>

## 1. Collect three times, one minute apart

Run these in a Db2 command window with administrator rights. `%DATE%` and `%TIME%` put the date and time into the file names.

```
db2 connect to <dbname>

typeperf -sc 15 -si 1 "\process(*)\% User Time" "\thread(*)\% User Time" -f BIN -o typeperf_"%DATE:/=_%_%TIME::=-%".blg
db2pd -eve > db2pd_eve_"%DATE:/=_%_%TIME::=-%".out
db2pd -stack all
db2 -tvf db2mon.sql > db2mon_"%DATE:/=_%_%TIME::=-%".out
```

Repeat these four lines three times, one minute apart.

- `typeperf`: CPU usage per process and per thread (open the `.blg` file in Windows Performance Monitor)
- `db2pd -eve`: EDU, agent and application information
- `db2pd -stack all`: stacks of all EDUs
- `db2mon.sql`: Db2 internal metrics (in `sqllib/samples/perf`; see [db2mon.md](db2mon.md))

## 2. Format the stack files

`db2pd -stack all` writes its files to **DIAGPATH**, not the current directory. On Windows they are binary (`<PID>.<TID>.stack.bin`), so format them with `db2xprt` to read them.

```
db2xprt 4194320.000.stack.bin 4194320.000.stack.fmt
```

The other output files go to the current directory. Check where DIAGPATH is with `db2 get dbm cfg | find "DIAGPATH"`.
