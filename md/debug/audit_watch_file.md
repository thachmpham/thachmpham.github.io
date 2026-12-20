---
title: 'Audit: Which Process Created a Given File'
subtitle: '(Debug Series)'
---


# Overview
- Problem: Find which process, program created a given file.
- Solution: Use Linux Audit rules to monitor file creation events and capture the responsible process information.


# Lab
Step 1: Setup [Fedora 1 Node](/html/lab/fedora_1n.html).

Step 2: Install audit.
```sh
vm$ dnf install -y audit
```


# Watch Directory

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Add audit rules to watch changes in directory /root.
```sh
vm$ auditctl -D
vm$ auditctl -w /root -p w -k watchdir

vm$ auditctl -l
-w /root -p w -k watchdir
```

Step 2: Create a file.
```sh
vm$ touch /root/hello
```

:::
::: {.column width=50%}

Step 3: Check audit log.
```sh
vm$ tail -f /var/log/audit/audit.log

type=PATH msg=audit(1796995654.868:226): item=1 name="/root/hello" inode=4360389 dev=fc:00
mode=0100644 ouid=0 ogid=0 rdev=00:00 obj=unconfined_u:object_r:admin_home_t:s0
nametype=CREATE cap_fp=0 cap_fi=0 cap_fe=0 cap_fver=0 cap_frootid=0

type=SYSCALL msg=audit(1796995654.868:226): arch=c000003e syscall=257 success=yes exit=3
a0=ffffffffffffff9c a1=7ffdfd40a4ec a2=941 a3=1b6 items=2 ppid=1575 pid=1999 auid=0 uid=0
gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=pts1 ses=4
comm="touch" exe="/usr/bin/touch" subj=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023 key="watchdir"

# ausearch -k watchdir
```

The log shows that /root/hello is created by /usr/bin/touch.

:::
::::::::::::::


# Watch File

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Add audit rules to watch changes in file /root/hello.
```sh
vm$ auditctl -D
vm$ auditctl -w /root/hello -p w -k watchfile

vm$ auditctl -l
-w /root -p w -k watchfile
```

Step 2: Change file.
```sh
vm$ truncate -s 0 /root/hello
```

:::
::: {.column width=50%}

Step 3: Check audit log.
```sh
vm$ tail -f /var/log/audit/audit.log
type=SYSCALL msg=audit(1796998745.225:254): arch=c000003e syscall=257 success=yes exit=3
a0=ffffffffffffff9c a1=7fffda7e24cc a2=841 a3=1b6 items=1 ppid=1575 pid=2728 auid=0 uid=0
gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=pts1 ses=4
comm="truncate" exe="/usr/bin/truncate" subj=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
key="watchfile"ARCH=x86_64 SYSCALL=openat AUID="root" UID="root" GID="root" EUID="root"
SUID="root" FSUID="root" EGID="root" SGID="root" FSGID="root"

type=PATH msg=audit(1796998745.225:254): item=0 name="/root/hello" inode=4360389 dev=fc:00
mode=0100644 ouid=0 ogid=0 rdev=00:00 obj=unconfined_u:object_r:admin_home_t:s0 nametype=NORMAL
cap_fp=0 cap_fi=0 cap_fe=0 cap_fver=0 cap_frootid=0OUID="root" OGID="root"

# ausearch -k watchfile
```

The log shows that /root/hello is changed by /usr/bin/truncate.

:::
::::::::::::::


# Persistent Rules

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Edit default rules.
```sh
vm$ vi /etc/audit/rules.d/audit.rules
-D
# -a task,never
```

Step 2: Create a new rule file.
```sh
vm$ vi /etc/audit/rules.d/watch.rules
-w /root -p w -k watchdir
```

:::
::: {.column width=50%}

Step 3: Apply new rules.
```sh
vm$ augenrules --check
/usr/bin/augenrules: Rules have changed and should be updated

vm$ augenrules --load

vm$ auditctl -l
-w /root -p w -k watchdir
```

:::
::::::::::::::


# References
- [Audit Rules](https://linux.die.net/man/7/audit.rules).
