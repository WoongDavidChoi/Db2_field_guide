# Bufferpool hit ratio calculation

```
$ cat hitRatio.sql
WITH BPMETRICS AS (
    SELECT bp_name,
           pool_data_l_reads + pool_temp_data_l_reads as logical_reads,
           pool_data_p_reads + pool_temp_data_p_reads as physical_reads,
           pool_data_lbp_pages_found as lbp_pages,
           pool_async_data_lbp_pages_found as async_lbp_pages
    FROM TABLE(MON_GET_BUFFERPOOL('',-2)) AS METRICS)
   SELECT
    VARCHAR(bp_name,20) AS bp_name,
    logical_reads,
    physical_reads,
    logical_reads - physical_reads as previous_gap,
    lbp_pages,
    async_lbp_pages,
    lbp_pages - async_lbp_pages as lbp_gap,
    CASE WHEN logical_reads > 0
     THEN DEC(((FLOAT(logical_reads) - FLOAT(physical_reads)) / FLOAT(logical_reads)) * 100,5,2)
     ELSE NULL
    END AS PREVIOUS,
    CASE WHEN logical_reads > 0
     THEN DEC(((FLOAT(lbp_pages) - FLOAT(async_lbp_pages)) / FLOAT(logical_reads)) * 100,5,2)
     ELSE NULL
    END AS NEW
   FROM BPMETRICS;
```
