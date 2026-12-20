---
title: 'Bash: Redirect Output to File'
subtitle: '(Debug Series)'
---


# Overview
In some cases, the program discards the output of the bash script, as the below C program.
```c
system("run.sh > /dev/null 2>&1");
```
If we cannot rebuild the C program, but still want to capture the bash output, we can do so by redirect the output to a file.


# Reproduce

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Bash script, run.sh.
```sh
#!/usr/bin/bash

for i in {1..300}; do
    echo $i
    sleep 5
done
```

Step 2: C program, main.c.
```c
#include <stdlib.h>

int main() {
    // execute run.sh
    // discard stdout and stderr of the script
    system("./run.sh > /dev/null 2>&1");

    return 0;
}
```

```sh
$ gcc main.c -o main
```

:::
::: {.column width=50%}

Step 3: Run the program.
```sh
$ ./main

$ ps f
3583 pts/0    S+     0:00  \_ ./main
3584 pts/0    S+     0:00      \_ sh -c -- ./run.sh > /dev/null 2>&1
3585 pts/0    S+     0:00          \_ /usr/bin/bash ./run.sh
3586 pts/0    S+     0:00              \_ sleep 5
```

Problem: The output of run.sh is discarded, we do not know what happen within it, why the main program seems stuck.

:::
::::::::::::::


# Troubleshoot
## Redirect Stdout to File

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Edit run.sh.
```sh
#!/usr/bin/bash

# redirect stdout and stderr to file
exec >> /var/log/debug 2>&1

for i in {1..300}; do
        echo $i
        sleep 5
done
```

:::
::: {.column width=50%}

Step 2: Start the program.
```sh
$ ./main
```

Step 3: Check log file.
```sh
$ tail -f /var/log/debug
1
2
3
```

:::
::::::::::::::


## Redirect Trace to File

:::::::::::::: {.columns}
::: {.column width=50%}

Step 1: Edit run.sh.
```sh
#!/usr/bin/bash

# redirect trace to file
exec 3> /var/log/debug
BASH_XTRACEFD=3
PS4='$BASH_SOURCE:$LINENO:${FUNCNAME[0]}: '
set -x

for i in {1..300}; do
    echo $i
    sleep 5
done
```

Step 2: Start the program.
```sh
$ ./main
```

:::
::: {.column width=50%}

Step 3: Check log file.
```sh
$ tail -f /var/log/debug
./run.sh:8: for i in {1..300}
./run.sh:9: echo 74
./run.sh:10: sleep 5
./run.sh:8: for i in {1..300}
./run.sh:9: echo 75
./run.sh:10: sleep 5
```

With the trace, we can find that the script stuck at line 8-10.

:::
::::::::::::::


# Reference
- [Bash Variables](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html)
