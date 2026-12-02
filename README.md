*This project has been created as part of the 42 curriculum by amaghari.*

# get_next_line

## Description

**get_next_line** is a project from the 42 School curriculum. Its goal is to write a function that reads a file or an input stream **one line at a time**.

The function returns one line per call, including the newline character (`\n`) if it is present. When there is nothing left to read (or an error occurs), it returns `NULL`.

The main objective of the project is to understand file descriptors, static variables, memory management and buffered reading in C.

### Main features

- Reads a file one line at a time.
- Supports reading from standard input (stdin).
- Works with different file descriptors.
- Preserves unread data between function calls.
- Handles any positive `BUFFER_SIZE`.
- Properly manages dynamically allocated memory.

## Instructions

### Compilation

To compile the project, use:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
get_next_line.c get_next_line_utils.c main.c -o get_next_line
```

`BUFFER_SIZE` can be any positive value. For example:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=1 \
get_next_line.c get_next_line_utils.c main.c -o get_next_line
```

### Execution

```bash
./get_next_line
```

### Usage

Include the header file in your C program:

```c
#include "get_next_line.h"
```

Call the function to read lines:

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int main(void)
{
    int     fd;
    char    *line;

    fd = open("test.txt", O_RDONLY);
    if (fd < 0)
        return (1);

    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }

    close(fd);
    return (0);
}
```

### Function prototype

```c
char *get_next_line(int fd);
```

**Parameters:**

- `fd` — the file descriptor from which the function reads data.

**Return value:**

- A string containing the next line, including `\n` if present.
- `NULL` when EOF is reached or an error occurs.

## Algorithm

The algorithm is based on **buffered reading** and a **static variable** that stores data between function calls.

### How it works

1. **Reading:** the function uses `read()` to retrieve data from the file descriptor in chunks of `BUFFER_SIZE` bytes.
2. **Storing:** the retrieved data is appended to a static buffer (`stash`). This buffer keeps the data that has been read but not yet returned.
3. **Searching:** the function searches the accumulated buffer for a newline character (`\n`). Reading continues until a newline is found or EOF is reached.
4. **Extracting:** when a newline is found, everything up to and including it is extracted and returned as a dynamically allocated string.
5. **Preserving:** the remaining characters stay in the static buffer for the next call.
6. **EOF handling:** if the end of the file is reached, the function returns the remaining characters if any exist. Otherwise, it returns `NULL`.

### Why this algorithm?

- It avoids reading the entire file into memory at once: only the necessary chunks are read, and the leftover data is kept for subsequent calls.
- A static variable lets the function keep its state between calls without forcing the user to manage an additional buffer.
- The memory usage depends on the line length and `BUFFER_SIZE`, not on the file size, so it works for files of any size.
- Reading in chunks reduces the number of `read()` system calls compared to reading byte by byte, while still working correctly with any `BUFFER_SIZE` (including `1`).

## Bonus part

The bonus part consists of supporting **multiple file descriptors simultaneously**.

Instead of creating a separate structure for each file descriptor, the file descriptor (`fd`) is used directly as an index in a static array:

```c
static char *stash[OPEN_MAX];
```

Each file descriptor has its own independent buffer:

```c
stash[fd]
```

This allows the function to remember the unread data associated with each file independently.

### Advantages

- Multiple files can be read at the same time.
- Each file descriptor keeps its own reading state.
- Switching between file descriptors does not overwrite previously stored data.
- No additional structure has to be created for each file descriptor.

For example, calling `get_next_line(fd1)`, then `get_next_line(fd2)`, and then `get_next_line(fd1)` again preserves the correct reading position for both files.

## Resources

### Documentation and references

- 42 `get_next_line` subject
- [`read(2)` — Linux manual page](https://man7.org/linux/man-pages/man2/read.2.html)
- [`open(2)` — Linux manual page](https://man7.org/linux/man-pages/man2/open.2.html)
- [`close(2)` — Linux manual page](https://man7.org/linux/man-pages/man2/close.2.html)
- [C storage duration and static variables — cppreference](https://en.cppreference.com/w/c/language/storage_duration)
- [GNU C Library documentation](https://www.gnu.org/software/libc/manual/)

### AI usage

AI was used as a learning and documentation helper for the following tasks:

- Understanding the requirements of the get_next_line project.
- Clarifying the buffered reading algorithm and the use of static variables.
- Understanding how to manage multiple file descriptors for the bonus part.
- Reviewing the README and improving its structure and clarity.

AI was **not** used to write the implementation. The code and the final understanding of the project remain the responsibility of the student.
