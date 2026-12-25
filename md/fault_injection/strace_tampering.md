---
title: 'Injecting I/O Disk Error'
subtitle: '(Fault Injection Series)'
---


# Overview
- Start a unix socket server.
- Start a unix socket client.
- Inject EAGAIN error to the client when it sends messages to server.


# Lab

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Setup container where we reproduce the issue.
```sh
host$ git clone https://github.com/thachmpham/lab.git
host$ cd lab/docker/fedora/1-node
host$ docker compose build
host$ docker compose up --detach
```

:::
::: {.column width=50%}

To access container.
```sh
host$ docker exec -it f1 bash
```

Step 2: Install packages.
```sh
cont$ dnf -y socat strace
```

:::
::::::::::::::


# Inject EAGAIN

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Start unix socket server.
```sh
server$ socat unix-listen:/tmp/hello.sock,unlink-early stdout
```

Step 2: Start unix socket client.
```sh
client$ socat stdin unix-connect:/tmp/hello.sock
```

Step 3: Check PIDs.
```sh
$ ps x | grep socat
9444 pts/0    S+     0:00 socat unix-listen:/tmp/hello.sock,unlink-early stdout
9447 pts/4    S+     0:00 socat stdin unix-connect:/tmp/hello.sock
```

Step 4: Inject EAGAIN to the first write syscalls made by client.
```sh
client$ strace -e inject=write:error=EAGAIN:when=1 -f -yy -p 9447
```

Step 5: From client, send hello to server.
```sh
#client$ socat stdin unix-connect:/tmp/hello.sock

hello
2026/12/25 09:18:14 socat[9447] W write(5, 0xaaaae24bc000, 6): Resource temporarily unavailable
```

On EAGAIN, client prints the warning message "Resource temporarily unavailable" and retry to send the message to server.

:::
::: {.column width=50%}

**Code Review**

The client transfers data to server by function writefull that will invoke write syscall.
```c
// socat/sysutils.c

ssize_t writefull(int fd, const void *buff, size_t bytes) {
   size_t writt = 0;
   ssize_t chk;
   while (1) {
        chk = Write(fd, (const char *)buff + writt, bytes - writt);
        if (chk < 0) {
            switch (errno) {
                case EINTR:
                case EAGAIN:
                    Warn4("write(%d, %p, "F_Zu"): %s", fd, (const char *)buff+writt, bytes-writt, strerror(errno));
                    Sleep(1);
                    continue;
                default:
                    return -1;
	        }
        }
        else if (writt+chk < bytes) {
	        Warn4("write(%d, %p, "F_Zu"): only wrote "F_Zu" bytes, trying to continue ",
	                fd, (const char *)buff+writt, bytes-writt, chk);
	        writt += chk;
        }
        else {
	        writt = bytes;
	        break;
        }
   }

   return writt;
}
```

:::
::::::::::::::

# References
- [Strace Manual](https://man7.org/linux/man-pages/man1/strace.1.html).
- [Exploit Race Conditions with Strace, Mike Salvatore](https://salvatoresecurity.com/exploiting-race-conditions-with-strace/).
- [CVE-2017-18018](https://www.cve.org/CVERecord?id=CVE-2017-18018).
