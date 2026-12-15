# Reproducing Invalid Objects

```
(db2inst1@aixhost) /work/test
$ cat tst.ksh
#/usr/bin/ksh
# User functions for SCHNAME must not exist before this test

DBNAME="TSTV105"
SCHNAME="DB2INST1"

set -x
db2 connect to $DBNAME

# before test, clear up the functions
db2 "DROP FUNCTION $SCHNAME.funcb"
db2 "DROP FUNCTION $SCHNAME.funca"

# create two functions funca calls funcb
date
db2 "CREATE FUNCTION $SCHNAME.funcb (a INT)
     RETURNS  INT
     LANGUAGE SQL
     BEGIN
         DECLARE dummy INT;
         SET dummy = (SELECT a FROM SYSIBM.SYSDUMMY1);
         RETURN a;
     END"

date
db2 "CREATE FUNCTION $SCHNAME.funca (a INT)
     RETURNS  INT
     LANGUAGE SQL
     BEGIN
         DECLARE dummy INT;
         SET dummy = (SELECT funcb(a) FROM SYSIBM.SYSDUMMY1);
         RETURN a;
     END"

# package check
date
db2 "select substr(pkgschema,1,15) pkgschema,substr(pkgname,1,25) pkgname, valid from syscat.packages where pkgschema='$SCHNAME'"

date
db2 "DROP FUNCTION $SCHNAME.funcb"

# chack one package for invalid
date
db2 "select substr(pkgschema,1,15) pkgschema,substr(pkgname,1,25) pkgname, valid from syscat.packages where pkgschema='$SCHNAME'"

db2 "select substr(pkgschema,1,15) pkgschema,substr(pkgname,1,25) pkgname, valid from syscat.packages where pkgschema='$SCHNAME'"

date
db2 terminate

date
db2 connect to $DBNAME

date
PKGNAME=`db2 -x "select pkgname from syscat.packages where pkgschema='DB2INST1'"`

# rebind the invalid package
date
db2 rebind $SCHNAME.$PKGNAME

date
db2 terminate
(db2inst1@aixhost) /work/test
$ cat create_funca.ddl
CREATE FUNCTION funca (a INT)
    RETURNS  INT
    LANGUAGE SQL
    BEGIN
        DECLARE dummy INT;
        SET dummy = (SELECT funcb(a) FROM SYSIBM.SYSDUMMY1);
        RETURN a;
    END@
(db2inst1@aixhost) /work/test
$ cat create_funcb.ddl
CREATE FUNCTION funcb (a INT)
    RETURNS  INT
    LANGUAGE SQL
    BEGIN
        DECLARE dummy INT;
        SET dummy = (SELECT a FROM SYSIBM.SYSDUMMY1);
        RETURN a;
    END@
```
