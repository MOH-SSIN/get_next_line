<div align="center">

# get_next_line

**A C function that reads a file descriptor one line at a time, whatever the size of the lines or of the file.**

![Language](https://img.shields.io/badge/language-C-00599C?style=flat-square&logo=c&logoColor=white)
![School](https://img.shields.io/badge/42-1337-000000?style=flat-square)
![Bonus](https://img.shields.io/badge/bonus-multiple%20fd-4c1?style=flat-square)
![Flags](https://img.shields.io/badge/flags-Wall%20Wextra%20Werror-orange?style=flat-square)

[Overview](#overview) ·
[Usage](#usage) ·
[How it works](#how-it-works) ·
[Bonus](#bonus) ·
[Structure](#project-structure)

</div>

---

## Overview

`get_next_line` returns the next line of a file descriptor each time it is called, including the trailing newline. It works with files, standard input and any other readable descriptor, and it is built to be reused in later projects.

| | |
| --- | --- |
| **Language** | C |
| **Prototype** | `char *get_next_line(int fd);` |
| **Return value** | The line that was read, or `NULL` at the end of the file or on error |
| **Allowed functions** | `read`, `malloc`, `free` |
| **Compiler flags** | `-Wall -Wextra -Werror` |
| **Style** | 42 Norm |

---

## Usage

The repository contains the source files only, so compile them with your own program. The buffer size is chosen at compile time with `-D BUFFER_SIZE=n`.

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("file.txt", O_RDONLY);
	line = get_next_line(fd);
	while (line)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

```sh
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c
./a.out
```

Given a file containing:

```
Hello, 42!
This is the second line.

The last line has no newline
```

the output is:

```
[1] Hello, 42!
[2] This is the second line.
[3] 
[4] The last line has no newline
```

> `BUFFER_SIZE` defaults to `10000000` when it is not defined. Always pass your own value, for example `-D BUFFER_SIZE=42`, so that the function does not allocate a 10 MB buffer on every call.

---

## How it works

```mermaid
flowchart TD
    A["get_next_line(fd)"] --> B{"fd and BUFFER_SIZE valid?"}
    B -- no --> N["return NULL"]
    B -- yes --> C["ft_lecteur: read BUFFER_SIZE bytes<br/>and append to the static reserve"]
    C --> D{"newline in the reserve<br/>or end of file?"}
    D -- no --> C
    D -- yes --> E["ft_cut_line: copy everything<br/>up to the newline"]
    E --> F["ft_cut_reste: keep what follows<br/>in the reserve"]
    F --> G["return the line"]
```

1. A **static variable** keeps the characters that were read but not returned yet, so nothing is lost between two calls.
2. The function reads from the file descriptor until the reserve contains a newline or the file ends.
3. `ft_cut_line` extracts the line, and `ft_cut_reste` stores the remainder for the next call.
4. All intermediate buffers are freed, and the reserve is released when the file is finished.

---

## Bonus

`get_next_line_bonus.c` supports **several file descriptors at the same time**. It replaces the single static reserve with an array of reserves, one per descriptor, so you can alternate between files without losing your place in any of them.

```c
int	a = open("a.txt", O_RDONLY);
int	b = open("b.txt", O_RDONLY);

get_next_line(a);   // a1
get_next_line(b);   // b1
get_next_line(a);   // a2
get_next_line(b);   // b2
```

```sh
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line_bonus.c get_next_line_utils_bonus.c
```

The bonus uses `OPEN_MAX` from `<limits.h>` to size the array. It is defined on macOS. On a system that does not define it, add `-D OPEN_MAX=1024`.

---

## Project structure

```
get_next_line/
├── get_next_line.c            Main function and helpers
├── get_next_line_utils.c      String utilities
├── get_next_line.h
├── get_next_line_bonus.c      Multiple file descriptors
├── get_next_line_utils_bonus.c
└── get_next_line_bonus.h
```

---

<div align="center">

Made by [**MOH-SSIN**](https://github.com/MOH-SSIN) · 1337 / 42 Network

</div>
