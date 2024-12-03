# Minishell Function Categorization

This document categorizes various functions that can be used in a minimal shell (minishell) implementation. These functions fall under different parts of the shell like input handling, process management, file handling, and more.

## 1. Input Handling

These functions are responsible for reading input from the user and managing the command history and input line editing:

- **`readline`**: Reads a line of input from the user (typically used with GNU Readline for interactive command-line editing).
- **`rl_clear_history`**: Clears the history of commands stored by Readline.
- **`rl_on_new_line`**: Notifies Readline that a new line is being entered (helps with line editing).
- **`rl_replace_line`**: Replaces the current line being edited with the provided string.
- **`rl_redisplay`**: Redisplays the current input line in the terminal.
- **`add_history`**: Adds the current input line to the Readline history list.

## 2. System Calls and Process Management

These functions handle process control, system calls, and process management like forking, waiting for processes, and managing signals:

- **`fork`**: Creates a new child process.
- **`wait`, `waitpid`, `wait3`, `wait4`**: Wait for child processes to finish.
- **`exit`**: Exits the shell or a process.
- **`kill`**: Sends signals to processes (e.g., kill a process).
- **`signal`, `sigaction`, `sigemptyset`, `sigaddset`**: Signal handling and configuring signal actions.
- **`execve`**: Executes a program in a new process (central to running shell commands).
- **`dup`, `dup2`**: Duplicate file descriptors (commonly used for redirecting input/output).
- **`pipe`**: Creates a pipe, a way to communicate between processes.
- **`waitpid`**: Waits for a specific child process to terminate.

## 3. File Handling

These functions manage files, directories, and file I/O:

- **`open`**: Opens a file.
- **`read`**: Reads data from a file descriptor.
- **`write`**: Writes data to a file descriptor.
- **`close`**: Closes an open file descriptor.
- **`access`**: Checks the existence and permissions of a file.
- **`unlink`**: Deletes a file.
- **`stat`, `lstat`, `fstat`**: Gets information about a file (e.g., size, permissions, type).
- **`opendir`, `readdir`, `closedir`**: Directory handling (e.g., reading the contents of a directory).

## 4. Terminal and TTY Control

These functions manage terminal I/O, control, and settings:

- **`isatty`**: Checks if a file descriptor refers to a terminal.
- **`ttyname`**: Gets the terminal name.
- **`ttyslot`**: Gets the terminal slot number.
- **`ioctl`**: Performs terminal-specific I/O control operations.
- **`tcsetattr`, `tcgetattr`**: Set and get terminal attributes (for controlling terminal behavior).
- **`tgetent`, `tgetflag`, `tgetnum`, `tgetstr`, `tgoto`, `tputs`**: Termcap (terminal capability) library functions to control the terminal, used for things like handling cursor positioning, colors, etc.

## 5. Environment Management

These functions manage the environment variables and the current working directory:

- **`getcwd`**: Gets the current working directory.
- **`chdir`**: Changes the current working directory.
- **`getenv`**: Retrieves the value of an environment variable.
