*This project has been created as part of the 42 curriculum by amaghari.*

# get_next_line
## Description

get_next_line is a project from the 42 School curriculum. Its goal is to create a function that reads a file or input stream one line at a time.

The function returns one line per call, including the newline character (\n) if it is present. When there is nothing left to read, it returns NULL.

The main objective of this project is to understand file descriptors, static variables, memory management, and buffered reading in C.

Main Features
Reads a file one line at a time.
Supports reading from standard input (stdin).
Works with different file descriptors.
Preserves unread data between function calls.
Handles different buffer sizes.
Properly manages dynamically allocated memory.
Instructions
Compilation

To compile the project, use:

bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
get_next_line.c get_next_line_utils.c main.c -o get_next_line


You can change BUFFER_SIZE to any positive value.

For example:

bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=1 \
get_next_line.c get_next_line_utils.c main.c -o get_next_line

Usage

Include the header file in your C program:

c
#include "get_next_line.h"


Call the function to read lines:

c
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

Function Prototype
c
char *get_next_line(int fd);


Parameters:

fd: The file descriptor from which the function reads data.

Return value:

A string containing the next line, including \n if present.
NULL when EOF is reached or an error occurs.
Algorithm

The algorithm is based on buffered reading and a static variable that stores data between function calls.

How It Works
Reading: The function uses read() to retrieve data from the file descriptor in chunks of BUFFER_SIZE bytes.
Storing: The retrieved data is appended to a static buffer. This buffer preserves previously read data that has not yet been returned.
Searching: The function searches the accumulated buffer for a newline character (\n).
Extracting: When a newline is found, the function extracts everything up to and including that newline and returns it as a dynamically allocated string.
Preserving: The remaining characters are kept in the static buffer for the next function call.
EOF handling: If the end of the file is reached, the function returns the remaining characters if any exist. Otherwise, it returns NULL.
Why This Algorithm?

This approach avoids reading the entire file into memory at once.

Instead, it reads only the necessary chunks and keeps the remaining data for subsequent calls.

The use of a static variable allows the function to preserve its state between calls without requiring the user to manage an additional buffer.

This makes the implementation memory-efficient and suitable for reading files of different sizes.

Bonus Part

The bonus part of the project consists of supporting multiple file descriptors simultaneously.

Instead of creating a separate structure for each file descriptor, I implemented the solution by using the file descriptor (fd) directly as an index in a static array.

Conceptually:

c
static char *stash[OPEN_MAX];


Each file descriptor has its own independent buffer:

c
stash[fd]


This allows the function to remember the unread data associated with each file independently.

Advantages
Multiple files can be read simultaneously.
Each file descriptor maintains its own reading state.
Switching between file descriptors does not overwrite previously stored data.
No additional structure needs to be created for each file descriptor.

For example, calling get_next_line(fd1), then get_next_line(fd2), and then get_next_line(fd1) again will preserve the correct reading position for both files.

This implementation satisfies the bonus requirement of handling multiple file descriptors at the same time.

Resources
Documentation and References
42 get_next_line subject
Linux read() documentation
Linux open() documentation
Linux close() documentation
C documentation - Static variables
GNU C Library documentation
AI Usage

They helped with:

Understanding the requirements of the get_next_line project.
Clarifying the buffered reading algorithm and the use of static variables.
Understanding how to manage multiple file descriptors for the bonus part.
Reviewing the README documentation and improving its structure and clarity.

The implementation and final understanding of the project remain the responsibility of the student.
