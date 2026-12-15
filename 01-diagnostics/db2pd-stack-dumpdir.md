# Collecting Stacks with db2pd -stack all dumpdir

```
db2pd -stack all dumpdir=/work/study/stack

$ db2pd -stack all dumpdir=/work/study/stack
```

Attempting to produce all stack traces for database partition.  
See /work/study/stack/ directory for stack trace file.  
```
(v11560@host1) /work/study/stack
$ ls -alrt
```

total 184  
```
drwxr-xr-x 3 v11560 db2iadm1    19 Dec 20 18:41 ..
-rw-r--r-- 1 v11560 db2iadm1  8838 Dec 20 18:42 133153.15.000.stack.txt
-rw-r--r-- 1 v11560 db2iadm1  8967 Dec 20 18:42 133153.14.000.stack.txt
-rw-r--r-- 1 v11560 db2iadm1  8553 Dec 20 18:42 133153.21.000.stack.txt
-rw-r--r-- 1 v11560 db2iadm1  9098 Dec 20 18:42 133153.20.000.stack.txt
-rw-r--r-- 1 v11560 db2iadm1  8622 Dec 20 18:42 133153.11.000.stack.txt
-rw-r--r-- 1 v11560 db2iadm1  8564 Dec 20 18:42 133153.12.000.stack.txt
-rw-r--r-- 1 v11560 db2iadm1  8669 Dec 20 18:42 133153.16.000.stack.txt
-rw-r--r-- 1 v11560 db2iadm1  9126 Dec 20 18:42 133153.19.000.stack.txt
-rw-r--r-- 1 v11560 db2iadm1  8990 Dec 20 18:42 133153.1.000.stack.txt
drwxr-xr-x 2 v11560 db2iadm1  4096 Dec 20 18:42 .
-rw-r--r-- 1 v11560 db2iadm1 45635 Dec 20 18:42 133153.000.processObj.txt
-rw-r--r-- 1 v11560 db2iadm1  8465 Dec 20 18:42 133153.17.000.stack.txt
-rw-r--r-- 1 v11560 db2iadm1  8465 Dec 20 18:42 133153.18.000.stack.txt
```
