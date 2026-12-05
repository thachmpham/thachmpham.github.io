---
title: 'Building OpenSSL'
subtitle: '(Open Source Rebuild Series)'
---


# Overview
Build and run tests of the [OpenSSL library](https://openssl-library.org).


# Lab
- Setup container.
```sh
host$ git clone https://github.com/thachmpham/build.git

host$ cd build/openssl

host$ docker build --tag openssl .
host$ docker create --name h1 --hostname h1 openssl
host$ docker start h1
```

- Access container.
```sh
host$ docker exec -it h1 bash
```


# Build
Build.
```sh
$ cd openssl
$ ./Configure
$ make
```

Install
```sh
$ make install
```


# Test
## SSL Echo

:::::::::::::: {.columns}
::: {.column width=50%}

- Start server.
```sh
h1$ cd openssl/demos/sslecho
h1$ ./sslecho s
```

:::
::: {.column width=50%}

- Start client.
```sh
h1$ ./sshecho c 127.0.0.1
```

:::
::::::::::::::
