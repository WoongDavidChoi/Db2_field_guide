# HADR Reads on Standby Setup

<https://www.ibm.com/docs/en/db2/11.5?topic=suhc-enabling-reads-standby-2>  

```
db2set DB2_HADR_ROS=ON
db2stop
ipclean -a
db2start
```

