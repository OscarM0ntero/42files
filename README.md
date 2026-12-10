# 42 Málaga – Piscine and Common Core

My work from [42 Málaga](https://www.42malaga.com/) (2022–2024): the C Piscine and the first circles of
the Common Core. 42 has no teachers and no lectures. Every project is a specification that you implement on
your own, in C or C++, then defend in peer review against other students and an automated grader.

Each project follows the school's rules:

- **The Norm:** a strict coding standard. Functions have at most 25 lines, and `for`, ternaries and variable-length arrays are not allowed.
- **Restricted libc:** usually only `write`, `malloc` and `free`, plus the syscalls a project explicitly allows.
- **No memory leaks and no crashes:** a segfault or a leak fails the evaluation.

## Common Core

| Project | What it is | Main topics |
|---|---|---|
| [`libft`](cursus_42/0.0_libft) | My own C standard library: string, memory and conversion functions plus a linked-list API. It is reused by every later project. | Memory management, pointers, static libraries, Makefiles |
| [`get_next_line`](cursus_42/1.0_get_next_line) | Reads a file descriptor one line at a time with any buffer size, including several descriptors at once (bonus). | Static variables, buffering, `read(2)` |
| [`ft_printf`](cursus_42/1.1_ft_printf) | A reimplementation of `printf` with `%c %s %p %d %i %u %x %X %%`. | Variadic functions, number formatting |
| [`born2beroot`](cursus_42/1.2_born2beroot) | A Debian server virtual machine set up to the subject's system administration and security rules. Only the disk signature and my notes are stored here. | Linux administration, virtualisation |
| [`push_swap`](cursus_42/2.0_push_swap) | Sorts a stack of integers with a limited set of stack operations, using as few moves as possible. | Algorithms, complexity, input validation |
| [`minitalk`](cursus_42/2.1_minitalk) | A client and a server that exchange text using only the UNIX signals `SIGUSR1` and `SIGUSR2`, one bit at a time. | Signals, inter-process communication |
| [`so_long`](cursus_42/2.2_so_long) | A small 2D tile game built with the MLX42 graphics library. It reads and validates a `.ber` map, and has animated sprites, enemies, an on-screen move counter and a timer. | Graphics, event loop, map parsing |
| [`philosophers`](cursus_42/3.0_philo) | The dining philosophers problem, solved with threads and mutexes (`philo`) and with processes and semaphores (`philo_bonus`), with no data races and accurate death detection. | Concurrency, threads, mutexes, semaphores |
| [`net_practice`](cursus_42/4.0_net_practice) | Ten exercises on configuring small networks: IP addressing, subnet masks and routing tables. | TCP/IP, subnetting, routing |
| [`cpp`](cursus_42/4.2_cpp) | The first C++ module: `megaphone` and a phone book. | C++ classes, I/O streams |

## C Piscine

The four-week selection bootcamp, done in [`42_picine_projects`](42_picine_projects):

- **`Shell00`–`Shell01`:** shell basics, permissions, `find`, pipes and `git`.
- **`C00`–`C06`:** C from scratch: pointers, strings, recursion, `argc`/`argv`.
- **`Rush00`–`Rush02`:** weekend team projects.
- **`BSQ`:** the final project. It finds the largest square in a map of obstacles using dynamic programming.

[`practice_exam`](practice_exam) has my practice for the timed exams (rank 02 and rank 03).

## Building

Every project has a `Makefile` with the usual `all`, `clean`, `fclean` and `re` rules:

```bash
cd cursus_42/2.0_push_swap/push_swap && make
./push_swap 3 2 5 1 4
```

`so_long` links against MLX42 and GLFW, whose sources are in the project folder. On Linux it needs the X11
and OpenGL development packages, for example `libglfw3-dev`.

Compiled binaries, object files and the official subject PDFs are not kept in the repository.
