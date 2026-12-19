---
title: 'Build CPython'
subtitle: '(Open Source Rebuild Series)'
---


# Overview
CPython is the source code to build python interpreter (/usr/bin/python, /usr/bin/python3) in the system.

Why rebuild CPython?

- Enable custom options, such as:
    - Enable debug symbols, `--with-pydebug`, to debug python program under gdb.
- To use unreleased features.


# Lab

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Setup container.
```sh
host$ git clone https://github.com/thachmpham/lab.git
host$ cd lab/docker/fedora/1-node
host$ docker compose build
host$ docker compose up --detach
```

To access container.
```sh
host$ docker exec -it f1 bash
```

:::
::: {.column width=50%}

Step 2: Install packages.
```sh
cont$ dnf install git pkg-config
cont$ dnf install dnf-plugins-core
cont$ dnf builddep python3
```

:::
::::::::::::::


# Build

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Clone code.
```sh
cont$ git clone https://github.com/python/cpython.git
cont$ cd cpython
```

:::
::: {.column width=50%}

Step 2: Build.
```sh
cont$ ./configure --with-pydebug
cont$ make -j4
# output: ./python
```

:::
::::::::::::::


# Run

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: File hello.py
```python
import time

while True:
    print('hello')
    time.sleep(5)
```

:::
::: {.column width=50%}

Step 2: Run.
```sh
cont$ ./python hello.py
```

:::
::::::::::::::


# References
- [Python Developer Guide: Building CPython](https://devguide.python.org/getting-started/setup-building/).
