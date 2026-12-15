# Decoding a Lock Name

[한국어](./lockname-decoding.md) | **English**

db2diag.log, the deadlock event monitor, `db2pd -locks` and others show a lock only as a hexadecimal lock name.
Once you can read the lock name, you know which row of which table the lock is on.

## 1. Layout (row lock)

```
0002 000E 0000 000005C0 0004 52
tbsp tbl  part page#    slot type
```

| Part | Size | Example | Meaning |
| --- | --- | --- | --- |
| tablespace ID | 2 bytes | `0002` | Table space ID |
| table ID | 2 bytes | `000E` | Table (object) ID |
| RID | 8 bytes | `0000 000005C0 0004` | Partition ID (2) + page number (4) + slot number (2) |
| lock type | 1 byte | `52` | `52`='R' row lock, `54`='T' table lock, `43`='C' catalog cache lock, etc. |

The example is a row lock on table space 2, table 14 (0x0E), page 0x5C0, slot 4.

> When checked on 11.5, the RID part is sometimes laid out differently from the picture above (the row number comes first, as in the example below). Rather than decoding by hand per version, it is safer to use the function in section 2.

## 2. Decoding with MON_FORMAT_LOCK_NAME

Db2 can decode the lock name for you.

```
$ db2 "SELECT SUBSTR(NAME,1,20) AS NAME, SUBSTR(VALUE,1,50) AS VALUE
       FROM TABLE(MON_FORMAT_LOCK_NAME('02000600050000000000000052')) AS LOCK"

NAME                 VALUE
-------------------- ------------------------------
LOCK_OBJECT_TYPE     ROW
ROWID                5
DATA_PARTITION_ID    0
PAGEID               0
TBSP_NAME            USERSPACE1
TABSCHEMA            DB2INST1
TABNAME              DTST

  7 record(s) selected.
```

## 3. Example: deadlock event monitor output

```
  Lock Name       : 0x02000600050000000000000052
  Table of lock waited on      : DTST
  Schema of lock waited on     : DB2INST1
  Tablespace of lock waited on : USERSPACE1
  Type of lock: Row
  Mode of lock: X   - Exclusive
  Mode application requested on lock: X   - Exclusive
  Lock object name: 5
  Deadlocked Statement:
    Text     : update dtst set c2=? where c1=?
  List of Locks:
      Lock Name                   : 0x02000600040000000000000052
      Object Type                 : Row
      Mode                        : X   - Exclusive

      Lock Name                   : 0x02000600000000000000000054
      Object Type                 : Table
      Mode                        : IX  - Intent Exclusive
```

- Names ending in `...52` are row locks; names ending in `...54` are table locks.
- This is the typical picture: an X row lock and an IX table lock held on the same table (`0200 0600`).
- `Lock object name` (5) matches the ROWID returned by MON_FORMAT_LOCK_NAME.
