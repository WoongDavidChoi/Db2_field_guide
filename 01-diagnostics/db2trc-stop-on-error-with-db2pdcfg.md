# Automatically Dumping/Stopping db2trc on a Specific Error (db2pdcfg + db2cos)

1) change db2cos script to collect data.  

1-1) copy ~/sqllib/bin/db2cos  to ~/sqllib/adm/db2cos  
1-2) edit ~/sqllib/adm/db2cos as below:  

```
   "DIAGSTRING")
      echo "Diag String Caught"                                      >> $logfile
       TM=`date +%Y%m%d%H%M%S`
       db2trc dump $diagpath/db2trc_$TM.dmp
       db2trc off
       db2trc flw $diagpath/db2trc_$TM.dmp $diagpath/db2trc_$TM.flw
       db2trc fmt $diagpath/db2trc_$TM.dmp $diagpath/db2trc_$TM.fmt
       db2pd -eve -file $diagpath/db2pdeve_$TM.out
   ;;
```

Plase make sure the id should have proper permission.  

2) Turn on db2 trace, which will be dumpped and off via db2pdcfg.  
Please note that db2trc may affect system performance.  
```
db2trc on -l 128m
```

3) Run db2pdcfg with string option. Once we get the issue again, db2pdcfg will trigger db2cos which will dump trace ouput and off it.  
```
db2pdcfg -catch diagstr="no remote app resttable data found" -count 1
(e.g. db2pdcfg -catch diagstr="DEACTIVATED: NO" -count 1)
```

4) Once data is collected, upload db2support.zip, db2pd and trace output.  

Notes  

1. Ensure DIAGPATH has enough space, update it as needed.  
2. make backup copy of db2cos.bat in IBM\sqllib\bin and modify as follows. (Windows)  
```
db2cos in sqllib/bin    (aix)
```

## ############################   EXECUTION PART    #############################

## db2trcfile=$diagpath/$prefix.db2trc.$TIMESTAMP.dmp

```
db2trc stop
db2trc dump $db2trcfile
db2trc off
db2trc flw -t $db2trcfile $db2trcfile.flw
db2trc fmt    $db2trcfile $db2trcfile.fmt
db2trc fmt -c $db2trcfile $db2trcfile.fmtc
db2pdcfg -catch clear
```

3. enable trace  

```
db2pdcfg -catch diagstr="sqlubReadDMS, probe:283"
db2trc on -t -l 256M
```
