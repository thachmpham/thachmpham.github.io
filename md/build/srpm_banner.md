---
title: 'Build Banner from SRPM'
subtitle: '(Open Source Rebuild Series)'
---


# Overview
[src.fedoraproject.org](https://src.fedoraproject.org) hosts the source rpm (srpm) of fedora. In this post, we build the banner rpm from source.


# Lab
Set up a fedora container to build and run the rpm.
```sh
host$ git clone https://github.com/thachmpham/lab.git

host$ cd build/rpm
host$ docker compose build
host$ docker compose up --detach
```

To access the container.
```sh
host$ docker exec -it rpm bash
```


# Build

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Clone code.
```sh
$ git clone https://src.fedoraproject.org/rpms/banner.git
$ cd banner
$ git switch f44

$ tree
.
├── banner.spec
└── sources

$ spectool -g banner.spec
Downloaded: banner-1.3.6.tar.gz
```

Step 2: Prepare rpmbuild directory.
```sh
$ rpmdev-setuptree
$ cp banner-1.3.6.tar.gz ~/rpmbuild/SOURCES/

$ rpmbuild -bp banner.spec
# above cmd extracts ~/rpmbuild/SOURCES/banner-1.3.6.tar.gz
#                 to ~/rpmbuild/BUILD

$ tree ~/rpmbuild/
/root/rpmbuild/
├── BUILD
│   └── banner-1.3.6-build
│       └── banner-1.3.6
│           ├── Makefile.in
│           ├── banner.c
│           └── configure
├── RPMS
├── SOURCES
    └── banner-1.3.6.tar.gz
```

:::
::: {.column width=50%}


Step 3: Build rpm.
```sh
$ rpmbuild -bb --noprep --noclean banner.spec

$ tree ~/rpmbuild/
/root/rpmbuild/
├── BUILD
│   └── banner-1.3.6-build
│       └── banner-1.3.6
│           ├── Makefile.in
│           ├── banner.c
│           └── configure
├── RPMS
│   └── aarch64
│       ├── banner-1.3.6-1.fc44.aarch64.rpm
│       ├── banner-debuginfo-1.3.6-1.fc44.aarch64.rpm
│       └── banner-debugsource-1.3.6-1.fc44.aarch64.rpm
├── SOURCES
    └── banner-1.3.6.tar.gz
```

Step 4: Install rpm.
```sh
$ rpm -iv ~/rpmbuild/RPMS/aarch64/banner-1.3.6-1.fc44.aarch64.rpm
banner-1.3.6-1.fc44.aarch64

$ rpm -ql banner-1.3.6-1.fc44.aarch64
/usr/bin/banner
/usr/share/doc/banner
/usr/share/man/man1/banner.1.gz
```

:::
::::::::::::::


# Run
```sh
$ /usr/bin/banner 'hello'

#     #  #######  #        #        #######
#     #  #        #        #        #     #
#     #  #        #        #        #     #
#######  #####    #        #        #     #
#     #  #        #        #        #     #
#     #  #        #        #        #     #
#     #  #######  #######  #######  #######

$ man banner
NAME
       banner - prints a short string to the console in very large letters
```


# References
- [Fedora Package Sources](https://src.fedoraproject.org)
- [SRPM Banner](https://docs.fedoraproject.org/en-US/package-maintainers/Packaging_Tutorial_1_banner)
- [SRPM Hello](https://docs.fedoraproject.org/en-US/package-maintainers/Packaging_Tutorial_2_GNU_Hello)
- [RPM Homepage](https://rpm.org).
- [RPM Github](https://github.com/rpm-software-management/rpm).
- [RPM Spec Format](https://rpm.org/docs/4.20.x/manual/spec.html).
