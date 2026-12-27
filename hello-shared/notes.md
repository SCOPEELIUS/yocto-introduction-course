# Homework 1 notes

**Toolchain:** Bootlin aarch64 glibc stable 2026.08-1 (GCC 15.3.0), on Ubuntu in WSL.

**Build command:** `make CROSS_COMPILE=aarch64-linux-`

**Position-independent code:** `-fPIC` produces it. A shared library can be loaded at a different address in each program, so its code must work at any address.

**Why it cannot run on my PC:** the compiler runs on x86_64 but produces ARM64 instructions, which my PC's processor cannot execute.

**Dynamic linkage**
- `hello` has a NEEDED entry for `libmessage.so`.
- `print_message` is undefined (UND) in `hello` and defined in `libmessage.so`.
- The output routine comes from `libc.so.6`. It appears as `puts` because GCC replaces a simple `printf` with it.

**Finding the library at runtime:** I linked with `-Wl,-rpath,'$ORIGIN'`. The loader then looks in the folder containing `hello`, so both files can be copied anywhere together, with no path from my PC.

**Problems solved**
- `message.c` was missing `#include <stdio.h>`.
- `main.c` was missing its closing brace.
- `make` was not installed.

**Hardware run:** not done (optional).

**Help used:** I used an AI assistant for guidance, including the Makefile and these notes.
