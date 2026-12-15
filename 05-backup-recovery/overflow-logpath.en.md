# Using the Overflow Log Path

[한국어](./overflow-logpath.md) | **English**

- The overflow log path is where Db2 retrieves archived log files during a rollforward.
- If you point it at the archive path during rollforward, the logs do not have to be copied, so rollforward is faster.
- This does not work if the log chain is complicated and you cannot point to a single archive path.

<http://pic.dhe.ibm.com/infocenter/db2luw/v9r7/topic/com.ibm.db2.luw.admin.cmd.doc/doc/r0001978.html>

```
db2 backup db sample

mkdir /home/db2inst1/logarch
mkdir /home/db2inst1/logovf

db2 update db cfg using LOGSECOND 0
db2 update db cfg using LOGFILSIZ 10
db2 update db cfg using LOGBUFSZ 5
db2 update db cfg using LOGARCHMETH1 DISK:/home/db2inst1/logarch/
db2 update db cfg using OVERFLOWLOGPATH /home/db2inst1/logovf
db2 terminate
db2 connect to sample
db2 get db cfg | grep -i log

db2 "create table tsttbl (c1 char(254), c2 char(254), c3 char(254), c4 char(254), c5 char(254), c6 char(254), c7 char(254), c8 char(254), c9 char(254), c10 char(254))"

db2 restore db sample from /home/db2inst1/ taken at 20140121215912
# the time we captured offline backup

db2 rollforward db sample to 2014-01-21-23.30.00 using local time and complete
# you could open other window and check the status of the overflow logpath by using command below
# while true
do
ls -al
sleep 2
done

db2 rollforward db sample complete
```
