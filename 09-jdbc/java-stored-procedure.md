# Creating a Java Stored Procedure and Deploying It as a JAR

## 1. create tst table

```
db2 "create table V11580.TSTTBL (c1 int)"
```

JPROC.java  
```
import java.sql.*;
public class JPROC
{
        public static void INSERT  (int in1) throws SQLException, Exception
        {
                int errorCode;
                try {
                        // get caller's connection to the database
                        Connection con = DriverManager.getConnection("jdbc:default:connection");
                        String query = "INSERT INTO V11580.TSTTBL(C1) VALUES (?)";
                        PreparedStatement pstmt = con.prepareStatement(query);
                        pstmt.setInt(1, in1);
                        pstmt.executeUpdate();
                }
                catch (SQLException sqle) {
                        errorCode= sqle.getErrorCode();
                        throw new SQLException( errorCode + " FAILED" );
                }
        }
}
```

compile  
```
/home/v11580/sqllib/java/jdk64/bin/javac JPROC.java
```

copy to function folder  
```
cp JPROC.class $HOME/sqllib/function
```

Define the java stored procedure in DB2  
```
CREATE PROCEDURE JINSERT (IN IN1 INT)
SPECIFIC INSERT
DYNAMIC RESULT SETS 0
DETERMINISTIC
LANGUAGE JAVA
PARAMETER STYLE JAVA
NO DBINFO
FENCED
NOT THREADSAFE
MODIFIES SQL DATA
PROGRAM TYPE SUB
EXTERNAL NAME '2!INSERT';
```

Create the procedure  
```
$ db2 -tvf JINSERT.ddl
CREATE PROCEDURE JINSERT (IN IN1 INT)
SPECIFIC INSERT
DYNAMIC RESULT SETS 0
DETERMINISTIC
LANGUAGE JAVA
PARAMETER STYLE JAVA
NO DBINFO
FENCED
NOT THREADSAFE
MODIFIES SQL DATA
PROGRAM TYPE SUB
EXTERNAL NAME 'JPROC!INSERT'
DB20000I  The SQL command completed successfully.
```

run  
```
$ db2 "call jinsert(1)"

  Return Status = 0
```

table check  

```
$ db2 "select * from V11580.TSTTBL"

C1         
-----------
          1
```