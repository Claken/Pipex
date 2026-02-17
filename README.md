# PIPEX

`pipex` is a 42 project that recreates a shell-like pipeline between two commands:

```bash
< file1 cmd1 | cmd2 > file2
```

The program takes 4 arguments and internally uses `fork`, `pipe`, `dup2`, and `execve` to reproduce this behavior.

## 👩🏻‍🏫 What I gained from the project

- Better understanding of Unix process management (`fork`, parent/child synchronization with `wait`).
- Practical use of file descriptors and redirections with `open` and `dup2`.
- Building and connecting processes through `pipe`.
- Command resolution from `$PATH` and handling absolute/relative executable paths.
- Robust error handling with correct exit codes (`126`, `127`, etc.) and clear stderr messages.
- Improved memory management discipline in C (allocation checks and cleanup paths).

## 📦 Prerequisites

- Unix-like environment (Linux/macOS)
- C compiler (`clang` or `gcc`)
- `make`

## 🚀 Usage

Build the project:

```bash
make
```

Run it:

```bash
./pipex file1 "cmd1" "cmd2" file2
```

Example:

```bash
./pipex infile "grep hello" "wc -l" outfile
```

This is equivalent to:

```bash
< infile grep hello | wc -l > outfile
```
