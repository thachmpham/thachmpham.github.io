---
title: 'File Size Keeps Growing'
subtitle: '(Reproduce & Troubleshoot Series)'
---


# Overview
- Problem: File size keeps growing through the time.
- Solution: Use audit rules to monitor write events to the file. Identify process related to the events.


# Lab
Step 1: Setup [Fedora 1 Node](/html/lab/fedora_1n.html).

Step 2: Install packages.
```sh
vm$ dnf install -y audit httpd
```


# Reproduce

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Create loop script.
```sh
vm$ vi /usr/bin/loop.sh
# -------------------- #
#!/usr/bin/bash

for i in {1..600}; do
    sleep 1
    echo abcd >> /tmp/data
done

systemd-notify --ready

exit 1
# -------------------- #

vm$ chmod +x /usr/bin/loop.sh
```

Step 2: Modify httpd service to start from loop.sh.
```sh
vm$ systemctl cat httpd.service
# /usr/lib/systemd/system/httpd.service

vm$ vi /usr/lib/systemd/system/httpd.service
[Service]
Type=simple
ExecStart=/usr/bin/loop.sh
ExecStop=pkill loop.sh
PrivateTmp=false
```

:::
::: {.column width=50%}

Step 3: Reload new configuration.
```sh
vm$ systemctl daemon-reload
```

Step 4: Start httpd service.
```sh
vm$ systemctl start httpd
```

Problem:

- Size of /tmp/data keeps growing.
```sh
vm$ ls -lh /tmp/data
-rw-r--r--. 1 root root 675 Dec 19 22:31 data

vm$ ls -lh /tmp/data
-rw-r--r--. 1 root root 840 Dec 19 22:32 data
```

- Cannot find the related processes by lsof.
```sh
vm$ lsof /tmp/data
# no output
```

:::
::::::::::::::


# Troubleshoot
## Use Temporary Audit Rules

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Add audit rules.
```sh
vm$ auditctl -D
vm$ auditctl -w /tmp/data -p w -k wfile

vm$ auditctl -l
-w /tmp/data -p w -k wfile
```

Step 2: Check audit log.
```sh
vm$ ausearch -k wfile
----
type=PATH msg=audit(1797738428.774:1860): item=0 name="/tmp/data" inode=65
dev=00:22 mode=0100644 ouid=0 ogid=0 rdev=00:00 obj=system_u:object_r:tmp_t:s0
nametype=NORMAL cap_fp=0 cap_fi=0 cap_fe=0 cap_fver=0 cap_frootid=0

type=SYSCALL msg=audit(1797738428.774:1860): arch=c000003e syscall=257
success=yes exit=3 a0=ffffffffffffff9c a1=5616858c13f0 a2=441 a3=1b6 items=1
ppid=1 pid=5425 auid=4294967295 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0
sgid=0 fsgid=0 tty=(none) ses=4294967295 comm="loop.sh"
exe="/usr/bin/bash" subj=system_u:system_r:unconfined_service_t:s0 key="wfile"
----
```

:::
::: {.column width=50%}

Useful details:

- syscall=257: openat.
- comm=loop.sh.
- pid=5425

Step 3: Check ps.
```sh
vm$ ps x | grep 5425
PID TTY      STAT   TIME COMMAND
5425 ?        Ss     0:01 /usr/bin/bash /usr/bin/loop.sh

vm$ systemd-cgls
  ├─httpd.service
  │ ├─5425 /usr/bin/bash /usr/bin/loop.sh
  │ └─5904 sleep 1
```


Analysis:

- /tmp/data is written by PID 5425.
- PID 5425 is /usr/bin/loop.sh that is started by httpd service.

:::
::::::::::::::


## Use Persistent Audit Rules
The temporary audit rules will be lost on reboot. In case need to persistent the rules, we can use the below steps.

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
-w /tmp/data -p w -k wfile
```

:::
::: {.column width=50%}

Step 3: Apply new rules.
```sh
vm$ augenrules --check
/usr/bin/augenrules: Rules have changed and should be updated

vm$ augenrules --load

vm$ auditctl -l
-w /tmp/data -p w -k wfile
```

:::
::::::::::::::


# References
- [Audit Rules](https://linux.die.net/man/7/audit.rules).
