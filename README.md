*This project has been created as part of the 42 curriculum by bkaras-g.*

# 42 common core: C projects

## Description

My first projects at [42 Paris](https://42.fr/en/homepage/), written in C under the school's coding standard. The library written in `libft` is reused in `ft_printf`, `pipex`, `push_swap` and `so_long`.

| Project | What it is | Main topics |
|---|---|---|
| [`libft`](libft) | My own C library: string, memory and linked list functions | Pointers, memory allocation |
| [`ft_printf`](ft_printf) | A simplified `printf`, with the conversions `c s p d i u x X %` | Variadic functions |
| [`get_next_line`](get_next_line) | A function that reads a file one line at a time | File descriptors, static variables |
| [`push_swap`](push_swap) | Sorts numbers with two stacks and few operations, plus a `checker` program | Sorting algorithms, complexity |
| [`pipex`](pipex) | Reproduces the shell command `< infile cmd1 \| cmd2 > outfile`, with any number of commands in the bonus | Processes, pipes, redirections |
| [`so_long`](so_long) | A small 2D game: collect everything, then reach the exit | Graphics, events, map validation |
| [`piscine-reloaded`](piscine-reloaded) | Short C and shell exercises from the entrance exam | C and shell basics |

Other 42 projects have their own repository: [philosophers](https://github.com/Komorebi-32/42-philosophers), [minishell](https://github.com/Victoriaaaaaa2/Minishell), [ft_irc](https://github.com/atea-autret/IRC), [Inception](https://github.com/Komorebi-32/Inception) and the C++ modules, from [cpp00](https://github.com/Komorebi-32/cpp00) to [cpp09](https://github.com/Komorebi-32/cpp09).

### How push_swap sorts

Numbers are pushed to stack B until three remain in stack A. Then, at each step, the program computes the cost of moving every number of B back to its place in A, and moves the cheapest one. On random lists, it needs about 580 operations for 100 numbers and 5,160 for 500 (average of 10 runs).

## Instructions

You need Linux, a C compiler and `make`.

```bash
git clone https://github.com/Komorebi-32/42.git
cd 42/push_swap
make
```

Every project with a `Makefile` supports `make`, `make clean`, `make fclean` and `make re`. `libft`, `push_swap` and `pipex` also have `make bonus`.

**push_swap**

```bash
./push_swap 2 1 3                          # prints the operations: sa
make bonus
./push_swap 5 2 9 1 | ./checker 5 2 9 1    # prints OK if the list is sorted
```

**pipex**

```bash
./pipex infile "grep hello" "wc -l" outfile
```

**get_next_line** has no `Makefile`. Compile its files with yours, and choose the size of the buffer:

```bash
cc -D BUFFER_SIZE=42 your_main.c get_next_line.c get_next_line_utils.c
```

**so_long** needs X11 (`libx11-dev` and `libxext-dev` on Debian or Ubuntu) and the MiniLibX library, in the version used for the project:

```bash
cd so_long
git clone https://github.com/42Paris/minilibx-linux.git minilibx-linux
git -C minilibx-linux checkout 7dc53a411a7d4ae286c60c6229bd1e395b0efb82
make -C minilibx-linux
make
./so_long 'valid_map_10*10.ber'            # move with WASD or the arrows, Escape to quit
```

## Resources

- Michael Kerrisk, [*The Linux Programming Interface*](https://man7.org/tlpi/)
- [Linux manual pages](https://man7.org/linux/man-pages/)
- [MiniLibX documentation](https://harm-smits.github.io/42docs/libs/minilibx)
- The subject of each project is in its folder (PDF)

The folders `libft/libftTester`, `push_swap/push_swap_tester` and `pipex/pipex_tester` contain testers written by other students.

### How AI was used

This README was drafted with Claude (Anthropic) from the source code and the subject.

<!-- TODO (bkaras-g): the 42 subject asks how AI was used, for which tasks and which parts. Complete this section before merging. -->

## License

[GPL-3.0](LICENSE)
