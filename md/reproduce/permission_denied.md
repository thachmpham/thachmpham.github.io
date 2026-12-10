---
title: 'Permission Denied'
subtitle: '(Reproduce & Troubleshoot Series)'
---


# Overview
Investigate the 'permission denied' issue when executing a file in Linux.
```sh
-bash: ./run.sh: Permission denied
```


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

To access container.
```sh
host$ docker exec -it f1 bash
```

:::
::: {.column width=50%}

Step 2: Create users.
```sh
$ useradd --create-home user1
$ passwd user1

$ useradd --create-home user2
$ passwd user2
```

Step 3: Create shared directory.
```sh
$ mkdir /home/share
$ chmod 777 /home/share
```

:::
::::::::::::::


# Reproduce

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Create a script by user1.
```sh
$ su -l user1

user1$ cd /home/share/
user1$ touch run.sh
user1$ chmod u+x run.sh

user1$ vi run.sh
echo "hello $USER"

user1$ ./run.sh
hello user1
```

:::
::: {.column width=50%}

Step 2: Run the script by user2.
```sh
$ su -l user2

user2$ cd /home/share
user2$ ./run.sh
-bash: ./run.sh: Permission denied
```

Analysis: The permission flag of run.sh is '-rwxr--r--'. Only the owner (user1) able to run the script.
```sh
$ -lh /home/share/
-rwxr--r-- 1 user1 user1 19 Dec 10 09:19 run.sh
```

:::
::::::::::::::


# Troubleshoot
## Allow Other to Execute
The simplest way to let user2 able to run the script is to grant execution permission to user2 (other user).

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Grant permission.
```sh
user1$ chmod o+x run.sh

user1$ ls -lh
-rwxr--r-x 1 user1 user1 19 Dec 10 09:19 run.sh
```

Step 2: Run the script.
```sh
user2$ ./run.sh
hello user2
```

:::
::: {.column width=50%}

Step 3: Reset.
```sh
# revoke the permission.
user1$ chmod u-x run.sh

user1$ ls -lh
-rwxr--r-- 1 user1 user1 19 Dec 10 09:19 run.sh
```

:::
::::::::::::::


## Allow Group to Execute
Grant execution to the user1 group. And add user2 to group user1.

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Grant permission to user1 group.
```sh
user1$ chmod g+x run.sh

user1$ ls -lh
-rwxr-xr-- 1 user1 user1 19 Dec 10 09:19 run.sh
```

Step 2: Add user2 to group user1.
```sh
$ usermod -aG user1 user2

$ id user2
uid=1001(user2) gid=1001(user2) groups=1001(user2),1000(user1)
```

:::
::: {.column width=50%}

Step 3: Run the script.
```sh
user2$ ./run.sh
hello user2
```

Step 4: Reset.
```sh
# revoke permission
$ chmod g-x run.sh

$ ls -lh
-rwxr--r-- 1 user1 user1 19 Dec 10 09:19 run.sh

# reset group of user2.
$ usermod -G user2 user2

$ id user2
uid=1001(user2) gid=1001(user2) groups=1001(user2)
```

:::
::::::::::::::


## Sudoer Rules
In case we don't want to change the permissions of run.sh, we can add sudoer rules to allow user2 able to execute run.sh as user1.

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Add sudoer rules.
```sh
$ visudo
user2 ALL=(user1) /home/share/run.sh
```

Step 2: Check user2 rights.
```sh
user2$ sudo -l
User user2 may run the following commands on f1:
    (user1) /home/share/run.sh
```

:::
::: {.column width=50%}

Step 3: Run the script.
```sh
user2$ sudo -u user1 /home/share/run.sh
```

Step 4: Reset.
```sh
$ visudo
# user2 ALL=(user1) /home/share/run.sh
```

```sh
user2$ sudo -l
Sorry, user user2 may not run sudo on f1.
```

:::
::::::::::::::


# References
- [Sudoer File Guide](https://hojat-gazestani.github.io/blogs/Linux-sudoers-file-guide).
