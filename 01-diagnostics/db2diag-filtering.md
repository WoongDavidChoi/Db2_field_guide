# Filtering the db2diag Log

<https://www.ibm.com/docs/en/db2/11.5.x?topic=commands-db2diag-db2diag-logs-analysis-tool>  

```
db2diag -t 2014-01-22-15.10.19.401441 -g msg:="Breaking connection" ./db2diag.log
```

-t : time  
```
-filter fieldPatternList | -g  fieldPatternList
fieldPatternList is a comma-separated list of field-pattern pairs in the following format: fieldName  operator  searchPattern.
```

The operator can be one of the following:  
```
=
```

Selects only those records that contain matches that form whole words. (Word search.)  
```
:=
```

Selects those records that contain matches in which a search pattern can be part of a larger expression.  
```
!=
```

Selects only non-matching lines. (Invert word match.)  
```
!:=
```

Selects only non-matching lines in which the search pattern can be part of a larger expression.  
```
^=
```

Selects records for which the field value starts with the search pattern specified.  
```
!^=
```

Selects records for which the field value does not start with the search pattern specified.  
The same fields are available as described for the -fmt option, except that the % and @ prefixes are not used for this option.  
-gi fieldPatternList  
Same as -g, but case-insensitive.  
-gv fieldPatternList  
Searches for messages that do not match the specified pattern.  
```
-gvi | -giv  fieldPatternList
            Same as -gv, but case-insensitive
```

fieldPatternList  
```
ex) message:="Connection"

>--+---------------------------------------+-------------------->
   '-+- -t----+--+-startTime-------------+-'
     '- -time-'  +-:--endTime------------+
                 '-startTime--:--endTime-'

db2diag -t 2025-05-26 -gi "db=BENCHMRK" 
```
