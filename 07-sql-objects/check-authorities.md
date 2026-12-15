# Checking Authorities and Privileges

```
(db2inst1@aixhost) /home2/db2inst1/testcase
$ db2 "select * from syscat.dbauth"

GRANTOR                                                                                                                          GRANTORTYPE GRANTEE                                                                                                                          GRANTEETYPE BINDADDAUTH CONNECTAUTH CREATETABAUTH DBADMAUTH EXTERNALROUTINEAUTH IMPLSCHEMAAUTH LOADAUTH NOFENCEAUTH QUIESCECONNECTAUTH LIBRARYADMAUTH SECURITYADMAUTH SQLADMAUTH WLMADMAUTH EXPLAINAUTH DATAACCESSAUTH ACCESSCTRLAUTH
-------------------------------------------------------------------------------------------------------------------------------- ----------- -------------------------------------------------------------------------------------------------------------------------------- ----------- ----------- ----------- ------------- --------- ------------------- -------------- -------- ----------- ------------------ -------------- --------------- ---------- ---------- ----------- -------------- --------------
SYSIBM                                                                                                                           S           DB2INST1                                                                                                                           U           N           N           N             Y         N                   N              N        N           N                  N              Y               N          N          N           Y              Y
SYSIBM                                                                                                                           S           PUBLIC                                                                                                                           G           Y           N           Y             N         N                   Y              N        N           N                  N              N               N          N          N           N              N
DB2INST1                                                                                                                           U           MIKE                                                                                                                             U           N           N           N             N         N                   N              N        N           N                  N              N               N          N          N           Y              N

  3 record(s) selected.

(db2inst1@aixhost) /home2/db2inst1/testcase
$ db2 "select varchar(GRANTOR, 30) GRANTOR, GRANTORTYPE, varchar(GRANTEE, 30) GRANTEE, GRANTEETYPE, varchar(TABSCHEMA, 30) TABSCHEMA, varchar(TABNAME, 30) TABNAME, CONTROLAUTH, ALTERAUTH, DELETEAUTH, INDEXAUTH, INSERTAUTH, REFAUTH, SELECTAUTH, UPDATEAUTH from syscat.tabauth where grantee='MIKE'"

GRANTOR                        GRANTORTYPE GRANTEE                        GRANTEETYPE TABSCHEMA                      TABNAME                        CONTROLAUTH ALTERAUTH DELETEAUTH INDEXAUTH INSERTAUTH REFAUTH SELECTAUTH UPDATEAUTH
------------------------------ ----------- ------------------------------ ----------- ------------------------------ ------------------------------ ----------- --------- ---------- --------- ---------- ------- ---------- ----------
SYSIBM                         S           MIKE                           U           MIKE                           TESTTABLE1                     Y           G         G          G         G          G       G          G
DB2INST1                         U           MIKE                           U           DB2INST1                         TESTTABLE                      Y           G         G          G         G          G       G          G

  2 record(s) selected.
```
