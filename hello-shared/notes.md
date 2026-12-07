## toolchain used
- CROSS_COMPILE=aarch64-linux-
- PATH=/mnt/data/buildroot/output/host/bin:$PATH
- GCC = aarch64-linux-gcc

## build command
```bash
# run make to build 
yocto-introduction-course/hello-shared on  l1-homework [?] via  v13.3.0-gcc 
❯ make 
aarch64-linux-gcc  -O2 -g -Wall -Wextra -Wpedantic -c -o main.o main.c
aarch64-linux-gcc  -O2 -g -Wall -Wextra -Wpedantic -fPIC -c -o message.o message.c
aarch64-linux-gcc  -shared -Wl,-soname,libmessage.so -o libmessage.so message.o 
aarch64-linux-gcc  -o hello main.o -L. -lmessage -Wl,-rpath,'$ORIGIN' 

# run make to clean 
yocto-introduction-course/hello-shared on  l1-homework [?] via  v13.3.0-gcc 
❯ make clean 
rm -f hello libmessage.so main.o message.o

```

## build logs
```bash 
❯./buildlogs.sh 
CROSS_COMPILE=aarch64-linux-
aarch64-linux-gcc.br_real (Buildroot 2021.11-18033-g83947c7bb6) 14.3.0
Copyright (C) 2024 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

rm -f hello libmessage.so main.o message.o
aarch64-linux-gcc  -O2 -g -Wall -Wextra -Wpedantic -c -o main.o main.c
aarch64-linux-gcc  -O2 -g -Wall -Wextra -Wpedantic -fPIC -c -o message.o message.c
aarch64-linux-gcc  -shared -Wl,-soname,libmessage.so -o libmessage.so message.o 
aarch64-linux-gcc  -o hello main.o -L. -lmessage -Wl,-rpath,'$ORIGIN' 
Build exit status: 0

```

1. ❓ Which compiler option produces position-independent code, and why is it used for shared-library objects?
- `-fPIC` compiler option produces the position indepednent code , it's used for the shared library objects, as they are designed to be loaded into memory during runtime, shared between multiple programs.

2. ❓ Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?
- Because here we are cross compling the code on our host machine for differnt target platform. As my host is x86 and target platform architecture is arm, so the cross compiler generates the binary which will run on the target machine or board.
- output of file on hello and libmessage.so 

3. Which NEEDED entry in hello records its dependency on your library?
```bash
❯ aarch64-linux-readelf -d hello | grep NEEDED
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
```

4. Where is print_message undefined, and where is it defined?

```bash
❯ aarch64-linux-readelf  -s hello | grep print_message 
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
    82: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
❯ aarch64-linux-readelf -a libmessage.so  | grep print_message 
     8: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
    69: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
```
