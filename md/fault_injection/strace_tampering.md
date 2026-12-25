---
title: 'Injecting I/O Disk Error'
subtitle: '(Fault Injection Series)'
---


# Overview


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


# References
- [Exploit Race Conditions with Strace, Mike Salvatore](https://salvatoresecurity.com/exploiting-race-conditions-with-strace/).
- [CVE-2017-18018](https://www.cve.org/CVERecord?id=CVE-2017-18018).
