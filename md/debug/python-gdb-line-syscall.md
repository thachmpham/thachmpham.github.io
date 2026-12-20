---
title: 'python-gdb.py: Which Python Line Invokes the Syscall'
subtitle: '(Debug Series)'
---


# Overview
- Problem: Want to find which python line invokes a specific syscall. But in large codebase, code review is time-comsuming.
- Solution: Run the python program under gdb. Use catch to pause on the syscall. Use py-bt to get the python backtrace.


# Lab
To use py-bt, we need to have debug symbols of python interpreter in the system. The debug symbol can be installed by dnf or rebuilding cpython with option --with-pydebug.

To install python debug symbols.
```sh
$ dnf install -y dnf debuginfo-install python3
```

To rebuild cpython, refer to [Rebuild CPython](/html/build/cpython.html).


# Reproduce

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: File demo.py.
```python
import time

while True:
    f = open('data', 'w', encoding='utf-8')
    f.write('hello')
    f.close()
    time.sleep(5)
```

:::
::: {.column width=50%}

Step 2: Trace syscall.
```sh
$ strace -e trace=openat -yy -f python demo.py
openat(AT_FDCWD</root>, "/root/demo.py", O_RDONLY) = 3</root/demo.py>
openat(AT_FDCWD</root>, "data", O_WRONLY|O_CREAT|O_TRUNC|O_CLOEXEC, 0666) = 3</root/data>
openat(AT_FDCWD</root>, "data", O_WRONLY|O_CREAT|O_TRUNC|O_CLOEXEC, 0666) = 3</root/data>
```

Problem: The python program invokes syscall openat to /root/data. We need to find which python line invokes this syscall.

:::
::::::::::::::


# Troubleshoot
## Get Python Backtrace by py-bt

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Use python interpreter that has debug symbols.
```sh
$ file cpython/python
cpython/python: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter
/lib64/ld-linux-x86-64.so.2, BuildID[sha1]=5842418b7f9d28906240b893cff0985c9e5cb0fa,
for GNU/Linux 3.2.0, with debug_info, not stripped
```

Step 2: Run program under gdb.
```sh
$ gdb --args cpython/python demo.py

(gdb) source cpython/python-gdb.py
(gdb) run
```

Step 3: Catch openat syscall.
```sh
(gdb) catch syscall openat

(gdb) continue
Catchpoint 1 (call to syscall openat), 0x00007ffff7d0d56e in __internal_syscall_cancel ()
   from /lib64/libc.so.6
```

:::
::: {.column width=50%}

Step 4: Check backtraces.
```sh
(gdb) bt
#0  0x00007ffff7d0d56e in __internal_syscall_cancel () from /lib64/libc.so.6
#1  0x00007ffff7d0d594 in __syscall_cancel () from /lib64/libc.so.6
#2  0x00007ffff7d86c17 in open64 () from /lib64/libc.so.6
...
#30 0x000000000068a3a7 in Py_BytesMain (argc=<optimized out>, argv=<optimized out>) at Modules/main.c:955
#31 0x0000000000401d6f in main (argc=<optimized out>, argv=<optimized out>) at ./Programs/python.c:15

(gdb) py-bt
Traceback (most recent call first):
  <built-in method open of module object at remote 0x7fffe9d5fec0>
  File "/root/demo.py", line 4, in <module>
    f = open('data', 'w', encoding='utf-8')
```

The py-bt output shows that openat syscall is invoked by line 4, file demo.py.

:::
::::::::::::::


## Optimize: Filter Syscall Arguments
In case the openat syscall is invoked too many times on different paths, we need to tell gdb to pause only at a specific path. We can do so by setting breakpoint at function open64 that exists in the backtrace.

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Disassemble open64.
```sh
(gdb) disassemble open64
Dump of assembler code for function open64:
   0x00007ffff7d86bc0 <+0>:     endbr64
   0x00007ffff7d86bc4 <+4>:     push   %rbp
   0x00007ffff7d86bc5 <+5>:     mov    %rdi,%rax
   0x00007ffff7d86bc8 <+8>:     mov    %rsp,%rbp
   0x00007ffff7d86bcb <+11>:    sub    $0x50,%rsp
   0x00007ffff7d86bcf <+15>:    mov    %rdx,-0x20(%rbp)
   ...
```

Step 2: Find the register stores the filepath argument of open64.
```sh
(gdb) break *open64+0

(gdb) continue
Breakpoint 2, 0x00007ffff7d86bc0 in open64 () from /lib64/libc.so.6

(gdb) x $rdi
0x7fffe9c1d820: "data"
```

The register rdi seems like stores the filename argument of open64.

:::
::: {.column width=50%}

Step 3: Print rdi (filename) of all open64.
```sh
(gdb) break *open64+0
(gdb) commands
>x $rdi
>continue
>end

(gdb) run
Breakpoint 3, 0x00007ffff7d86bc0 in open64 () from /lib64/libc.so.6
0x7fffe9c39780: "/root/demo.py"

Breakpoint 3, 0x00007ffff7d86bc0 in open64 () from /lib64/libc.so.6
0x7fffe9c1d820: "data"
```

We can confirm that $rdi stores filename.

Step 4: Only pause when open64 the file named data.
```sh
(gdb) break open64 if $_streq((char*)$rdi, "data")

(gdb) run
Breakpoint 4, 0x00007ffff7d86bc0 in open64 () from /lib64/libc.so.6

(gdb) x $rdi
0x7fffe9c1d820: "data"

(gdb) py-bt
  File "/root/demo.py", line 4, in <module>
    f = open('data', 'w', encoding='utf-8')
```

:::
::::::::::::::


# References
- [Debugging C API extensions and CPython internals with GDB](https://docs.python.org/3/howto/gdb_helpers.html).
- [Syscall Table of x64](https://syscall.sh/x64/)
- [Syscall Table of x86_64](https://chromium.googlesource.com/chromiumos/docs/+/master/constants/syscalls.md)
- [GDB Convenience Functions](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Convenience-Funs.html)
