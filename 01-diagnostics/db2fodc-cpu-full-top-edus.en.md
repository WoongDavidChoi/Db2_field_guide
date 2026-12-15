# Finding the Top CPU EDUs in db2fodc -cpu full

[한국어](./db2fodc-cpu-full-top-edus.md) | **English**

The output of `db2fodc -cpu full` does not include `db2pd -edus`. You can still find the agents that used the most CPU this way:

1. Open the `StackTrace.*` file under `FODC_Cpu_<timestamp>/FODC_Perf_<timestamp>/`.
2. Look for this line in the file:

   ```
   List of 100 top db2agent (db2ag*) EDUs having most CPU usage in an interval of 30 seconds:
   ```

3. Use the EDU IDs listed there to find the matching application and SQL in the application snapshot.

## Reference: the vmstat part of db2cos_threshold

`sqllib/bin/db2cos_threshold`, the script called by `db2fodc -cpu`, collects vmstat at 1-second intervals with OS-specific options:

```
if [ "$OSN" = "AIX" ] ; then
   vmstat -l -t 1 $duration_sec
elif [ "$OSN" = "Linux" ] ; then
   vmstat -a 1 $duration_sec
elif [ "$OSN" = "HP-UX" ] || [ "$OSN" = "SunOS" ] ; then
   vmstat -S 1 $duration_sec
fi
```
