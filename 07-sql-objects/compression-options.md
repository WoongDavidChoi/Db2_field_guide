# Types of Compression Options

1. value compression  
2. compress system default  
3. compress yes adaptive: table-level + page-level  
4. compress yes static: table-level  

<https://www.ibm.com/support/knowledgecenter/SSEPGG_10.1.0/com.ibm.db2.luw.sql.ref.doc/doc/r0000927.html#r0000927__bytecnt>  

```
      .-COMPRESS NO---------------.
>--●--+---------------------------+--●--+-------------------+--->
      |              .-ADAPTIVE-. |     '-VALUE COMPRESSION-'
      '-COMPRESS YES-+----------+-'
                     '-STATIC---'
```

column-options  
```
    +-COMPRESS SYSTEM DEFAULT---+

adaptive and classic row compression are only supported in AESE, AWSE and Dev edtition.
```

<https://www.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.licensing.doc/doc/r0053238.html>
