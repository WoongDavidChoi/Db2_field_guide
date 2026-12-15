# JDBC Isolation Levels and Verifying What Is Applied

<https://www.ibm.com/docs/en/db2/11.5?topic=applications-data-server-driver-jdbc-sqlj-isolation-levels>  
JDBC value  
Db2 isolation level  
```
java.sql.Connection.TRANSACTION_SERIALIZABLE
```

Repeatable read  
```
java.sql.Connection.TRANSACTION_REPEATABLE_READ
```

Read stability  
```
java.sql.Connection.TRANSACTION_READ_COMMITTED
```

Cursor stability  
```
java.sql.Connection.TRANSACTION_READ_UNCOMMITTED
```

Uncommitted read  

```
db2 "SELECT pkg.effective_isolation, pkg.num_executions, pkg.stmt_text FROM TABLE(mon_get_pkg_cache_stmt(NULL, NULL, NULL, -1) ) pkg WHERE pkg.effective_isolation in ('RR', 'RS')"
```

### 1. source code

```
(v11560@host1) /work/case/testcase/iso_pkg_chk
$ cat tst_rs.java
import java.sql.*;

public class tst_rs {

        public static void main(String [] args) {
              String urlPrefix = "jdbc:db2:";
              String url;
              String user;
              String password;
              String dummy;
              Connection con;
              Statement stmt;
           ResultSet rs;

           System. out.println ("**** Enter class tst" );

           // Check the that first argument has the correct form for the portion
           // of the URL that follows jdbc:db2:,
           // as described
           // in the Connecting to a data source using the DriverManager
           // interface with the IBM Data Server Driver for JDBC and SQLJ topic.
           // For example, for IBM Data Server Driver for
           // JDBC and SQLJ type 2 connectivity,
           // args [0] might be MVS1DB2M. For
           // type 4 connectivity, args[0] might
           // be //stlmvs1:10110/MVS1DB2M.

           if (args.length !=3)
           {
             System. err.println ("Invalid value. First argument appended to " +
              "jdbc:db2: must specify a valid URL." );
             System. err.println ("Second argument must be a valid user ID." );
             System. err.println ("Third argument must be the password for the user ID.");
             System. exit(1);
           }
           url = urlPrefix + args[0];
           user = args[1];
           password = args[2];

           try {
              Class. forName("com.ibm.db2.jcc.DB2Driver");
              System. out.println("**** Loaded the JDBC driver" );

               // Create the connection using the IBM Driver for JDBC and SQLJ
              System. out.println(url);
              con = DriverManager. getConnection(url, user, password);
              con.setAutoCommit( false);
          con.setTransactionIsolation(java.sql.Connection.TRANSACTION_REPEATABLE_READ);
              System. out.println("**** Created a JDBC connection to the data source");

               // Create the Statement
              stmt = con.createStatement();
              System. out.println("**** Created JDBC Statement object" );

               // Execute a query and generate a ResultSet instance
              rs = stmt.executeQuery( "SELECT * FROM V11560.DTST");
              System. out.println("**** Created JDBC ResultSet object" );

               // Print all of the employee numbers to standard output device
               while (rs.next()) {
                   dummy = rs.getString(1);
                   System. out.println("number = " + dummy);
              }
              System. out.println("**** Fetched all rows from JDBC ResultSet" );
              rs.close();
              System. out.println("**** Closed JDBC ResultSet" );

               // Close the Statement
               stmt.close();
               System. out.println("**** Closed JDBC Statement" );

               // Connection must be on a unit-of-work boundary to allow close
               con.commit();
               System. out.println ( "**** Transaction committed" );

            // Close the connection
               con.close();
               System. out.println("**** Disconnected from data source" );

               System. out.println("**** JDBC Exit from class tst - no errors" );
           }
           catch(ClassNotFoundException e) {
              System. err.println("Could not load JDBC driver" );
               System. out.println("Exception: " + e);
               e.printStackTrace();
           }
           catch(SQLException ex) {
              System. err.println("SQLException information" );
               while(ex!=null ) {
                 System. err.println ("Error msg: " + ex.getMessage());
                 System. err.println ("SQLSTATE: " + ex.getSQLState());
                 System. err.println ("Error code: " + ex.getErrorCode());
                 ex.printStackTrace();
                 ex = ex.getNextException(); // For drivers that support chained exceptions
               }
           }
       }
}
```

### 2. program run and jcctrc files

```
(v11560@host1) /work/case/testcase/iso_pkg_chk
$ $HOME/sqllib/java/jdk64/bin/javac tst_rs.java

(db2inst1@aixhost) /home2/db2inst1/71716
$ $HOME/sqllib/java/jdk64/bin/java tst_rs ts757 v11560 ********
**** Enter class tst
**** Loaded the JDBC driver
```

### the application of the isolation level is shown in the jdbc trace