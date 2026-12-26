---
title: "A Developer Diary"
---

:::::::::::::: {.columns}
::: {.column width=40%}


## Lab Setup

* * * * *

**QEMU**

- [Alpine 1 Node](/html/lab/alpine_1n.html).
- [Alpine 2 Nodes](/html/lab/alpine_2n.html).
- [Fedora 1 Node](html/lab/fedora_1n.html).
- [Preboot Execution Environment (PXE)](/html/lab/pxeboot.html).
- [Network File System (NFS)](/html/lab/nfs.html).
- [Distributed Replicated Block Device (DRBD)](/html/lab/drbd.html).

**Docker**

- [Iproute: 2 Nodes + 1 Router](/html/lab/iproute_2n1r.html).
- [Use OpenSSL](/html/lab/openssl.html).

<br>


## Open Source Rebuild

* * * * *

- [Build Banner from SRPM](/html/build/srpm_banner.html).
- [Build OpenSSL](/html/build/openssl.html).
- [Build CPython](/html/build/cpython.html).
- [Build Socat](/html/build/socat.html).

<br>


## Debug

* * * * *

- [C/C++: Reverse Stack Frame](/html/debug/reverse_stack.html).
- [Bash: Redirect Output to File](/html/debug/bash_output_redirect.html).
- [python-gdb: Syscall to Python Line](/html/debug/python-gdb-line-syscall.html).

<br>


## Fault Injection

* * * * *

- [Inject I/O Disk Error](/html/fault_injection/disk_eio.html).
- [Strace Tampering](/html/fault_injection/strace_tampering.html).


:::
::: {.column width=60%}


## CVE
- [[CVE-2017-18018] CHOWN: Race Condition with Symlink](/html/cve/cve-2017-18018-chown-race-condition.html)

<br>


## Reproduce & Troubleshoot

* * * * *

**Boot**

- [Systemd: Service Hang During Boot](/html/reproduce/systemd_unit_hang_during_boot.html).

**File System**

- [Corrupted Filesystems](/html/reproduce/filesystem_corrupt.html).
- [NFS: Stale File Handle](/html/reproduce/nfs_stale_file_handle.html).
- [NFS: Server Not Responding](/html/reproduce/nfs_server_not_responding.html).

**Adminstration**

- [RPM: Failed Dependencies](/html/reproduce/rpm_failed_dependencies.html).
- [Permission Denied](/html/reproduce/permission_denied.html).
- [File Size Keeps Growing](/html/reproduce/file_size_keeps_growing.html).

**Multithreading**

- [C/C++: pthread Deadlock](/html/reproduce/pthread_deadlock.html).

**Compile**

- [GCC: GLIBC Version Not Found](/html/reproduce/gcc_glibc_version_not_found.html).
- [SIGSEGV: Segmentation Fault](html/reproduce/segmentation_fault.html)




:::
::::::::::::::
