# Get_next_line

Reads a file descriptor line by line, one call at a time.

    char *get_next_line(int fd);

## How it works
Static buffer keeps the leftover between calls; works with any `BUFFER_SIZE`
and several file descriptors at once (bonus).

## Build & test
    cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c

## What I learned
Static variables, file descriptors, `read()`, memory leaks (checked with valgrind).
