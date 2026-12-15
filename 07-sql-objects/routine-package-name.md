# check package name

```
+ db2 select substr(r.routineschema,1,15) routineschema,
            substr(r.routinename,1,25) routinename,
            substr(r.routinemodulename,1,20) routinemodulename,
            substr(rd.bname,1,20) as packagename
     from syscat.routines r, syscat.routinedep rd
     where r.specificname=rd.specificname
     and r.routineschema=rd.routineschema
     and rd.btype='K'
     and r.routineschema = 'DB2INST1'
     and rd.bname = 'P222424969                                                                                                                      '
```
