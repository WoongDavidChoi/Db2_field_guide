# AIX: Viewing the Stack from a Core File with dbx

## 1. get core:gencore or kill -6

### 2. snapcore

### 3. extract snapcore

### 4. run dbx and get text

## 1. get core:gencore or kill -6

```
gencore <PID> <corename>
(e.g. $ gencore 30539894 mycore)
OR
kill -6 <PID>
```

(e.g. kill -6 20578390)  

### 2. snapcore

```
(db2inst1@aixhost) /data1/db2inst1/dallac/createcore
$ snapcore -d . ./mycore ./tst
```

Core file "./mycore" created by "tst"  

pass1() in progress ....  

```
                Calculating space required .

                Total space required is 13806 kbytes ..

                Checking for available space ...

                Available space is 40175268 kbytes
```

pass1 complete.  

pass2() in progress ....  

```
                Collecting fileset information .

                Collecting error report of CORE_DUMP errors ..

                Creating readme file ..

                Creating archive file ...

                Compressing archive file ....
```

pass2 completed.  

Snapcore completed successfully. Archive created in /data1/db2inst1/dallac/createcore.  

### 3. extract snapcore

```
(db2inst1@aixhost) /data1/db2inst1/dallac/createcore/unpack
$ uncompress snapcore_4391176.pax.Z
(db2inst1@aixhost) /data1/db2inst1/dallac/createcore/unpack
$ pax -r -s,^.\*core,mycore, -s,^\/,, -f snapcore_4391176.pax
```

### 4. run dbx and get text with nm output

```
(db2inst1@aixhost) /data1/db2inst1/dallac/createcore/unpack
$ dbx -d 40000 -p /=/data1/db2inst1/dallac/createcore/unpack ./tst mycore
```

Type 'help' for help.  
```
[using memory image in mycore]
reading symbolic information ...warning: no source compiled with -g

IOT/Abort trap in nsleep at 0x900000000039958
0x900000000039958 (nsleep+0x258) e8410028             ld   r2,0x28(r1)
```

(dbx) where  
nsleep(??, ??) at 0x900000000039958  
sleep(??) at 0x90000000015d888  
main() at 0x1000004b0  

```
(dbx) 0x1000004b0/6i
0x1000004b0 (main+0x30) 48000051             bl   0x100000500 (sleep)
0x1000004b4 (main+0x34) e8410028             ld   r2,0x28(r1)
0x1000004b8 (main+0x38) e8810070             ld   r4,0x70(r1)
0x1000004bc (main+0x3c) e8a1007a            lwa   r5,0x78(r1)
0x1000004c0 (main+0x40) a8c1007c            lha   r6,0x7c(r1)
0x1000004c4 (main+0x44) 63e30000            ori   r3,r31,0x0
(dbx) p (void *) 0x1000004b0 - 0x30
0x0000000100000480
(dbx) 0x0000000100000480/20i
0x100000480 (main)      7c0802a6           mflr   r0
>>>>> return address to r0
0x100000484 (main+0x4)  fbe1fff8            std   r31,-8(r1)
>>>>> place r31 in r1-8
0x100000488 (main+0x8)  f8010010            std   r0,0x10(r1)
>>>>> place r0(return address) r1+16
0x10000048c (main+0xc)  f821ff71           stdu   r1,-144(r1)
>>>>> sp jump! update 1. previous SP at the beginning of the stack and 2. r1
0x100000490 (main+0x10) 3be2ffc8           addi   r31,-56(r2)
>>>>> data pointer move, r31 has the address for the static values

0x100000494 (main+0x14) 38600003             li   r3,0x3
0x100000498 (main+0x18) f8610070            std   r3,0x70(r1)
0x10000049c (main+0x1c) 38600004             li   r3,0x4
0x1000004a0 (main+0x20) 90610078            stw   r3,0x78(r1)
0x1000004a4 (main+0x24) 3860fffe             li   r3,-2
0x1000004a8 (main+0x28) b061007c            sth   r3,0x7c(r1)
0x1000004ac (main+0x2c) 3860000a             li   r3,0xa
>>>> Place variables in stack

0x1000004b0 (main+0x30) 48000051             bl   0x100000500 (sleep)
>>>>> go to sleep function

0x1000004b4 (main+0x34) e8410028             ld   r2,0x28(r1)
>>>>> r2 == TOC

0x1000004b8 (main+0x38) e8810070             ld   r4,0x70(r1)
0x1000004bc (main+0x3c) e8a1007a            lwa   r5,0x78(r1)
0x1000004c0 (main+0x40) a8c1007c            lha   r6,0x7c(r1)
0x1000004c4 (main+0x44) 63e30000            ori   r3,r31,0x0
0x1000004c8 (main+0x48) 48000061             bl   0x100000528 (printf)
0x1000004cc (main+0x4c) e8410028             ld   r2,0x28(r1)
```

nm.X64.xv.tst  
```
.main                T  0x100000480
.sleep               T  0x100000500
.sleep               t  0x100000500  0x00000028
.printf              T  0x100000528
.printf              t  0x100000528  0x00000028
.exit                T  0x100000550
.exit                t  0x100000550  0x00000028
crt0_data            d  0x110000578  0x00000068
_$STATIC             d  0x1100005e0  0x00000065
_$STATIC             d  0x110000648  0x0000000d
__start              D  0x110000658  0x00000010
__threads_init       D  0x110000668  0x00000018
TOC                  d  0x110000680

TOC(r2) - 56 = 0x110000680 - 0x38 = 0x110000648
```
