# snapcore: Why You Need It and How to Use It

[한국어](./aix-snapcore.md) | **English**

## Why a core file alone is not enough

A core file contains the memory (text and data) of the dead process, but **not the symbol tables (function and variable names) of the shared libraries it used.**
Without exactly the same libraries as the system that produced the core, a debugger on another system cannot turn stack addresses into function names.

AIX `snapcore` bundles the core file, the executable, and **the libraries the core refers to**. That is why cores are sent to Db2 support as a snapcore archive.

## See it for yourself: function addresses come from the library

Say the sample program `game` uses the `subwin` function from the curses library. (The output below is from Solaris SPARC.)

**1. In the executable, `subwin` is an undefined (UNDEF) external symbol.**

```
$ nm game | grep subwin
[104]   |0x000100103ba0|0x000000000000|FUNC |GLOB |0    |UNDEF  |subwin
```

**2. List the libraries the executable links against and find the one that defines `subwin`.**

```
$ ldd game
        libcurses.so.1 =>        /lib/64/libcurses.so.1
        libc.so.1 =>     /lib/64/libc.so.1
        ...

$ nm -xv /lib/64/libcurses.so.1 | grep subwin
[1395]  |0x000000000000|0x000000000000|FILE |LOCL |0    |ABS    |subwin.c
[2939]  |0x00000001f0c0|0x00000000002c|FUNC |GLOB |0    |9      |subwin
```

Inside the library, `subwin` is at offset `0x1f0c0` with size `0x2c`. (Shndx 9 is the `.text` section, the same as Section Header[9] in `elfdump`.)

**3. Find the address where the library is mapped in the running process.**

```
$ pmap <pid>
...
FFFFFFFF7F400000        192K r-x--  /lib/sparcv9/libcurses.so.1
...
```

**4. Mapping start + offset = address of the function inside the process**

```
0xFFFFFFFF7F400000 + 0x1F0C0 = 0xFFFFFFFF7F41F0C0

(dbx) examine 0xFFFFFFFF7F41F0C0, 0xFFFFFFFF7F41F0FF
0xffffffff7f41f0c0: subwin       :       0xc2522008 0x933a6000 0xc852200a 0x953aa000
0xffffffff7f41f0d0: subwin+0x0010:       0x9a22c001 0x8210000f 0x973b6000 0x8a230004
```

If you cut the same offset out of the library file with `dd` and look at it with `od -x`, you get the same bytes. The debugger can show that address as `subwin` only because it has the library file.

## snapcore hands-on (AIX)

```
$ cat segfault.c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char **argv)
{
    char *buf;
    buf = malloc(1<<31);
    fgets(buf, 1024, stdin);
    printf("%s\n", buf);
    return 1;
}

$ cc segfault.c -o segfault
$ ./segfault
hello
Segmentation fault(coredump)

$ snapcore -d . ./core ./segfault
Core file "./core" created by "segfault"
pass1() in progress ....
...
Snapcore completed successfully. Archive created in /work/tstsnapcore.
```

When you unpack the archive, it contains OS information along with the core and the executable.

```
$ uncompress snapcore_17432578.pax.Z
$ pax -rf snapcore_17432578.pax
$ ls
README  core  errpt.out  lslpp.out  segfault  usr/
```

The libraries referenced by the core are under `usr/` with the same directory structure. Unpack the archive on another AIX system, open it with dbx, and you see the stack with the same symbols as on the original system. For how to read it in dbx, see [aix-core-to-dbx.md](aix-core-to-dbx.md).
