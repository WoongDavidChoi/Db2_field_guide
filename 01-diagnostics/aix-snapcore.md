# snapcore: 왜 필요하고 어떻게 쓰나

**한국어** | [English](./aix-snapcore.en.md)

## 왜 core 파일만으로는 부족한가

core 파일에는 죽은 프로세스의 메모리(text와 data)가 들어 있지만, **공유 라이브러리의 심볼 테이블(함수 이름, 변수 이름)은 들어 있지 않습니다.**
그래서 core를 만든 시스템과 똑같은 라이브러리가 없으면, 다른 시스템에서 디버거로 열었을 때 스택의 주소를 함수 이름으로 바꿀 수 없습니다.

AIX의 `snapcore`는 core 파일, 실행 파일, 그리고 core가 참조하는 **라이브러리들을 함께** 묶어 줍니다. 그래서 Db2 support에 core를 보낼 때는 snapcore로 묶어서 보냅니다.

## 직접 확인해 보기: 함수 주소는 라이브러리에서 온다

예제 프로그램 `game`이 curses 라이브러리의 `subwin` 함수를 쓴다고 합시다. (아래 출력은 Solaris SPARC에서 실습한 것입니다.)

**1. 실행 파일에서 `subwin`은 정의되지 않은(UNDEF) 외부 심볼입니다.**

```
$ nm game | grep subwin
[104]   |0x000100103ba0|0x000000000000|FUNC |GLOB |0    |UNDEF  |subwin
```

**2. 실행 파일이 링크한 라이브러리를 확인하고, 그중 어디에 `subwin`이 있는지 찾습니다.**

```
$ ldd game
        libcurses.so.1 =>        /lib/64/libcurses.so.1
        libc.so.1 =>     /lib/64/libc.so.1
        ...

$ nm -xv /lib/64/libcurses.so.1 | grep subwin
[1395]  |0x000000000000|0x000000000000|FILE |LOCL |0    |ABS    |subwin.c
[2939]  |0x00000001f0c0|0x00000000002c|FUNC |GLOB |0    |9      |subwin
```

라이브러리 안에서 `subwin`의 offset은 `0x1f0c0`, 크기는 `0x2c`입니다. (Shndx 9는 `.text` 섹션입니다. `elfdump`의 Section Header[9]와 같습니다.)

**3. 실행 중인 프로세스에서 라이브러리가 매핑된 시작 주소를 찾습니다.**

```
$ pmap <pid>
...
FFFFFFFF7F400000        192K r-x--  /lib/sparcv9/libcurses.so.1
...
```

**4. 시작 주소 + offset = 프로세스 안에서의 함수 주소**

```
0xFFFFFFFF7F400000 + 0x1F0C0 = 0xFFFFFFFF7F41F0C0

(dbx) examine 0xFFFFFFFF7F41F0C0, 0xFFFFFFFF7F41F0FF
0xffffffff7f41f0c0: subwin       :       0xc2522008 0x933a6000 0xc852200a 0x953aa000
0xffffffff7f41f0d0: subwin+0x0010:       0x9a22c001 0x8210000f 0x973b6000 0x8a230004
```

라이브러리 파일에서 같은 offset을 `dd`로 잘라 `od -x`로 보면 같은 바이트가 나옵니다. 즉 디버거가 주소를 `subwin`이라는 이름으로 바꿔 보여 줄 수 있는 것은 라이브러리 파일 덕분입니다.

## snapcore 실습 (AIX)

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

만들어진 아카이브를 풀어 보면 core와 실행 파일 외에 OS 정보가 같이 들어 있습니다.

```
$ uncompress snapcore_17432578.pax.Z
$ pax -rf snapcore_17432578.pax
$ ls
README  core  errpt.out  lslpp.out  segfault  usr/
```

`usr/` 아래에 core가 참조한 라이브러리들이 같은 경로 구조로 들어 있습니다. 이 아카이브를 다른 AIX 시스템에서 풀고 dbx로 열면 원래 시스템과 같은 심볼로 스택을 볼 수 있습니다. dbx로 보는 방법은 [aix-core-to-dbx.md](aix-core-to-dbx.md)를 참고하세요.
