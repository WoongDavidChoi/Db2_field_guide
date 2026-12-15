# Enabling Core Dumps and Setting the FODC Dump Path

[한국어](./core-dump-setup.md) | **English**

To leave a usable core file when Db2 traps, both the OS and Db2 have to be set up correctly.
This is a summary of the IBM technote in the order you would actually do it. Original: [How are coredumps enabled if requested by DB2 Support?](http://www-01.ibm.com/support/docview.wss?uid=swg21499458)

## 1. OS settings

### AIX: enable full core (as root)

```
chdev -l sys0 -a fullcore=true
lsattr -D -c sys -a fullcore -H
```

### Set the instance owner's core size limit to unlimited

```
ulimit -c unlimited
ulimit -aS    # check soft limits
ulimit -aH    # check hard limits
```

- Change hard limits as root in `/etc/security/limits` on AIX, or `/etc/security/limits.conf` on Linux.
- Put it in `.profile` too, so the setting survives a new login.
- db2fmp inherits its ulimit from the user that started the instance. If the instance is started by root, check root's settings as well.

## 2. Db2 settings

### Set the dump directory (DUMPDIR)

```
# Permanent (needs an instance restart)
db2set DB2FODC=DUMPDIR=<path>
db2stop
db2start

# Immediate (valid only until the instance is restarted)
db2pdcfg -fodc DUMPDIR=<path>
```

### Core size limit and current settings

```
db2set DB2FODC="CORELIMIT=unlimited"
db2stop; db2start

db2pdcfg -fodc
#  Dump directory for large objects (DUMPDIR)= /home/db2inst1/sqllib/db2dump
#  Dump Core files (DUMPCORE)= AUTO
#  Current hard core file size limit = Unlimited
#  Current soft core file size limit = Unlimited
```

### Options for specific cases

- **db2fmp crash**: `db2set DB2_ROUTINE_DUMPCORE=ON`, then restart the instance.
- **db2wdog crash**: db2wdog is started by root, so its core goes to `/core` instead of DUMPDIR. If that file system is small, point it to a bigger one with a symbolic link.

```
ln -s /tmp/core /core     # /tmp/core is a file name, not a directory
```

## 3. Collecting the core (AIX)

```
snapcore -d /tmp <core file path> <executable that produced the core>
# e.g. snapcore -d /tmp ~/sqllib/db2dump/<pid>.000.core/core ~/sqllib/adm/db2sysc
# for a db2fmp crash the executable is ~/sqllib/adm/db2fmp
```

`snapcore_*.pax` is created in `/tmp`. Send it together with the db2support.zip created by `db2support /tmp -d <dbname> -g -s`.

Why snapcore is needed is explained in [aix-snapcore.en.md](aix-snapcore.en.md).
