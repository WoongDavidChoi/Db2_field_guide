# Monitoring Backup Progress

<https://www.ibm.com/support/knowledgecenter/SSEPGG_11.1.0/com.ibm.db2.luw.admin.ha.doc/doc/t0070439.html>  

```
1. From the command line tool, run the db2pd command with the -apinfo option to find the AppHandl value with an application status of either PerformingBackup or RestoringDatabase.
```

For example, the following code shows an AppHandl value of 83:  
```
$ db2pd -db dpf111 -alldbpartitionnums -apinfo | grep -B20 "PerformingBackup" | grep "AppHandl"

AppHandl [nod-index] :   83       [000-00083]
```

2. Run the db2pd command again, this time with the -agents option, to identify the Agent EDU ID value for the backup or restore operation.  
In the following example, the AppHandl value of 83 is used to identify the Agent EDU ID value of 669:  
```
$ db2pd -db dpf111 -alldbpartitionnums -agents | grep " 83 " | grep SubAgent | awk '{print $4}'

   669
```

Note In Data Partitioning Feature (DPF) environments, one entry per database partition is displayed.  
```
3. Run the db2pd command again, this time with the -barstats option, along with the Agent EDU ID value that you retrieved, to display the wanted performance monitoring information.
```

In the following example, the Agent EDU ID value of 669 is used to identify the backup or restore operation:  
```
$  db2pd -db DBNAME1 -barstats 669
```

Note In DPF environments, use the -dbpartitionnum N option to specify the database partition.
