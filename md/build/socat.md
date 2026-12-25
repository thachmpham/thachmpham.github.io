---
title: 'Build Socat from SRPM'
subtitle: '(Open Source Rebuild Series)'
---


# Overview
Build [socat](https://src.fedoraproject.org/rpms/socat) from Fedora source rpm.


# Lab

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Set up a fedora container to build and run the rpm.
```sh
host$ git clone https://github.com/thachmpham/lab.git

host$ cd build/rpm
host$ docker compose build
host$ docker compose up --detach
```

:::
::: {.column width=50%}

To access the container.
```sh
host$ docker exec -it rpm bash
```

Step 2: Install dependencies.
```sh
$ dnf install -y net-tools openssl
```

:::
::::::::::::::


# Build

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Clone code.
```sh
$ git clone https://src.fedoraproject.org/rpms/socat.git
$ cd socat
$ git switch f44

$ spectool -g socat.spec
Downloading: http://www.dest-unreach.org/socat/download/socat-1.8.1.3.tar.gz
Downloaded: socat-1.8.1.3.tar.gz

$ tree
├── socat-1.8.1.3.tar.gz
├── socat-1.8.1.0-openssl4.patch
├── socat.spec
```

Step 2: Prepare rpmbuild directory.
```sh
$ rpmdev-setuptree
$ cp socat-1.8.1.3.tar.gz ~/rpmbuild/SOURCES/
$ cp socat-1.8.1.0-openssl4.patch /root/rpmbuild/SOURCES/

$ rpmbuild -bp socat.spec
# above cmd extracts ~/rpmbuild/SOURCES/socat-1.8.1.3.tar.gz
#                 to ~/rpmbuild/BUILD

$ tree ~/rpmbuild/
├── BUILD
│   └── socat-1.8.1.3-build
│       └── socat-1.8.1.3
│           ├── README
│           ├── configure
│           ├── fdname.c
│           ├── filan.c
│           ├── socat.c
|           └── ...
├── RPMS
├── SOURCES
│   ├── socat-1.8.1.0-openssl4.patch
│   └── socat-1.8.1.3.tar.gz
├── SPECS
└── SRPMS
```

:::
::: {.column width=50%}


Step 3: Build rpm.
```sh
$ rpmbuild -bb --noprep --noclean socat.spec

$ tree ~/rpmbuild/
└── aarch64
    ├── socat-1.8.1.3-1.fc44.aarch64.rpm
    ├── socat-debuginfo-1.8.1.3-1.fc44.aarch64.rpm
    └── socat-debugsource-1.8.1.3-1.fc44.aarch64.rpm
```

Step 4: Install rpm.
```sh
$ rpm -iv ~/rpmbuild/RPMS/aarch64/socat-1.8.1.3-1.fc44.aarch64.rpm
$ rpm -iv ~/rpmbuild/RPMS/aarch64/socat-debuginfo-1.8.1.3-1.fc44.aarch64.rpm

$ rpm -ql socat
/usr/bin/filan
/usr/bin/procan
/usr/bin/socat

$ rpm -ql socat-debuginfo
/usr/lib/debug/usr/bin/filan-1.8.1.3-1.fc44.aarch64.debug
/usr/lib/debug/usr/bin/procan-1.8.1.3-1.fc44.aarch64.debug
/usr/lib/debug/usr/bin/socat1-1.8.1.3-1.fc44.aarch64.debug
```

:::
::::::::::::::


# Run

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Unix socket server.
```sh
$ socket unix-listen:/tmp/hello.sock stdout
hello
world
```

:::
::: {.column width=50%}

Step 2: Unix socket client.
```sh
$ socat stdin unix-connect:/tmp/hello.sock
hello
world
```

:::
::::::::::::::


# References
- [Fedora Package Sources](https://src.fedoraproject.org)
- [RPM Homepage](https://rpm.org).
- [RPM Github](https://github.com/rpm-software-management/rpm).
- [RPM Spec Format](https://rpm.org/docs/4.20.x/manual/spec.html).
