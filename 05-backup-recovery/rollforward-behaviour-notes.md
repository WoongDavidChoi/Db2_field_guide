# Notes on Rollforward Behavior (bad log, logtarget)

1. bad log == end of logs during RF  
This is especially important if a bad log is found during rollforward recovery, and the bad log is interpreted to mean the “end of logs”. In such cases, an undamaged backup copy of that log might be used to continue the rollforward operation through more logs.  

2. logs are not restored by default  
```
"If this option(logtarget) is not specified, active log files that are contained within a backup image will not be copied."

TEST:
db2 "update db cfg for tst using logarchmeth1 DISK:/home/v11590/archlog"

db2 drop db tst
db2 restore db TST taken at 20250110174210

$ db2 get db cfg for tst | egrep -A1 NEWLOGPATH
 Changed path to log files                  (NEWLOGPATH) =
 Path to log files                                       = /home/v11590/v11590/NODE0000/SQL00001/LOGSTREAM0000/

[v11590@host1] ~/v11590/NODE0000/SQL00001/LOGSTREAM0000
$ ls -alrt
drwxr-x--- 2 v11590 db2iadm1    6 Jan 10 17:44 .
drwxr-x--- 5 v11590 db2iadm1 4096 Jan 10 17:44 ..
>>>>> logs are not restored by default
```

3. QUERY STATUS is the default option  
```
db2 "rollforward db tst"
==
db2 "rollforward db tst QUERY STATUS"

QUERY STATUS is the default value if the TO, STOP, COMPLETE, or CANCEL clauses are omitted. If TO, STOP, or COMPLETE was specified, status information is displayed if the command has completed successfully. If individual table spaces are specified, they are ignored; the status request does not apply only to specified table spaces.

$ db2 "rollforward db tst QUERY STATUS"

                                 Rollforward Status

 Input database alias                   = tst
 Number of members have returned status = 1

 Member ID                              = 0
 Rollforward status                     = DB  pending
 Next log file to be read               = S0000000.LOG
 Log files processed                    =  -
 Last committed transaction             = 2025-01-11-01.42.14.000000 UTC

db2 "rollforward db tst to end of logs and complete"

                                 Rollforward Status

 Input database alias                   = tst
 Number of members have returned status = 1

 Member ID                              = 0
 Rollforward status                     = not pending
 Next log file to be read               =
 Log files processed                    = S0000000.LOG - S0000000.LOG
 Last committed transaction             = 2025-01-11-01.42.14.000000 UTC

DB20000I  The ROLLFORWARD command completed successfully.
```
