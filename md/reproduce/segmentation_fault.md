---
title: 'SIGSEGV: Segmentation Fault'
subtitle: '(Reproduce & Troubleshoot Series)'
---


# Overview
Common reasons of segmentation fault (SIGSEGV):

- Read from an inaccessible address.
- Write to a read-only address.


# Lab

:::::::::::::: {.columns}
::: {.column width=50%}

**Option 1: Fedora**

- Setup [Fedora 1 Node](/html/lab/fedora_1n.html).
- Install packages.
```sh
vm$ dnf install -y binutils gcc gdb
```

:::
::: {.column width=50%}

**Option 2: Alpine**

- Setup [Alpine 1 Node](/html/lab/alpine_1n.html).
- Install packages.
```sh
vm$ apk add build-base
```

:::
::::::::::::::


# Inaccessible Address
## Reproduce

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: File demo.s
```sh
.section .text

.section .text

.globl _start

_start:
    mov $4, %rdi
    mov (%rdi), %eax
```

:::
::: {.column width=50%}

Step 2: Build.
```sh
$ as --32 demo.s -o demo.o
$ ld -m elf_i386 demo.o -o demo
```

Step 3: Run.
```sh
$ ./demo
Segmentation fault         (core dumped) ./demo
```

:::
::::::::::::::


## Troubleshoot

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Run under gdb.
```sh
$ gdb demo

(gdb) run
Program received signal SIGSEGV, Segmentation fault.
0x080480b9 in _start ()
```

Step 2: Disassemble.
```sh
(gdb) disassemble
Dump of assembler code for function _start:
   0x080480b4 <+0>:     mov    $0x4,%edi
=> 0x080480b9 <+5>:     mov    (%edi),%eax
```

Step 3: Registers.
```sh
(gdb) info registers
eax            0x0                 0
ebx            0x0                 0
esp            0xffffd350          0xffffd350
ebp            0x0                 0x0
edi            0x4                 4
eip            0x80480b9           0x80480b9 <_start+5>
```

:::
::: {.column width=50%}

Step 4: Memory map.
```sh
$ info proc mappings
Start Addr End Addr   Size       Offset     Perms File
0x08048000 0x0804a000 0x2000     0x0        r-xp  /root/demo
0xf7ff5000 0xf7ff9000 0x4000     0x0        r--p  [vvar]
0xf7ff9000 0xf7ffb000 0x2000     0x0        r--p  [vvar_vclock]
0xf7ffb000 0xf7ffe000 0x3000     0x0        r-xp  [vdso]
0xfffdd000 0xffffe000 0x21000    0x0        rwxp  [stack]
```


Analysis:

- Register edi stores 0x4.
- Through memory map, we know 0x4 is out of process address space (inaccessible).
- Instruction 0x080480b9 reads value from 0x4 in edi to copy into eax. The program crashes when trying to read the inaccessible address, 0x4.

:::
::::::::::::::


# References
- [Wikipedia Segmentation Fault](https://en.wikipedia.org/wiki/Segmentation_fault).
- [Programming from the Ground Up by Jonathan Bartlett.](https://github.com/johnnyb/programming_under_the_hood).
