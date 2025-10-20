# GDB Commands Reference

This document provides comprehensive reference for all GDB commands and techniques documented in the 100 GDB Tips project.

## Table of Contents

1. [Information Display Commands](#information-display-commands)
2. [Function Commands](#function-commands)
3. [Breakpoint Commands](#breakpoint-commands)
4. [Watchpoint Commands](#watchpoint-commands)
5. [Catchpoint Commands](#catchpoint-commands)
6. [Print Commands](#print-commands)
7. [Multi-process/Thread Commands](#multi-processthread-commands)
8. [Core Dump Commands](#core-dump-commands)
9. [Assembly Commands](#assembly-commands)
10. [Program Execution Commands](#program-execution-commands)
11. [Signal Commands](#signal-commands)
12. [Shared Library Commands](#shared-library-commands)
13. [Script Commands](#script-commands)
14. [Source File Commands](#source-file-commands)
15. [Graphical Interface Commands](#graphical-interface-commands)
16. [Miscellaneous Commands](#miscellaneous-commands)

---

## Information Display Commands

### `show version`
**Purpose**: Display GDB version and build information
**Syntax**: `show version`
**Example**:
```gdb
(gdb) show version
GNU gdb (GDB) 7.7.1
Copyright (C) 2014 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later
```

### `show copying`
**Purpose**: Display GDB copyright and warranty information
**Syntax**: `show copying`
**Example**:
```gdb
(gdb) show copying
GNU GDB is free software, covered by the GNU General Public License.
```

### `-q` (Quiet Mode)
**Purpose**: Start GDB without displaying version and copyright information
**Syntax**: `gdb -q [program]`
**Example**:
```bash
gdb -q myprogram
```

### `-batch` (Batch Mode)
**Purpose**: Exit GDB without prompting for confirmation
**Syntax**: `gdb -batch -ex "quit"`
**Example**:
```bash
gdb -batch -ex "quit" myprogram
```

### `set pagination off`
**Purpose**: Disable output pausing for large outputs
**Syntax**: `set pagination off`
**Example**:
```gdb
(gdb) set pagination off
(gdb) info functions
```

---

## Function Commands

### `info functions`
**Purpose**: List all function names
**Syntax**: `info functions [regex]`
**Examples**:
```gdb
# List all functions
(gdb) info functions

# List functions matching pattern
(gdb) info functions main
(gdb) info functions print.*
```

### `step` / `s`
**Purpose**: Step into function calls (with debug info)
**Syntax**: `step [count]`
**Example**:
```gdb
(gdb) step
(gdb) s 3  # Step 3 times
```

### `next` / `n`
**Purpose**: Step over function calls
**Syntax**: `next [count]`
**Example**:
```gdb
(gdb) next
(gdb) n 2  # Next 2 lines
```

### `set step-mode on`
**Purpose**: Step into functions without debug information
**Syntax**: `set step-mode on`
**Example**:
```gdb
(gdb) set step-mode on
(gdb) step
```

### `finish` / `fin`
**Purpose**: Execute until current function returns
**Syntax**: `finish`
**Example**:
```gdb
(gdb) finish
```

### `call` / `print`
**Purpose**: Execute function directly
**Syntax**: `call function(args)` or `print function(args)`
**Example**:
```gdb
(gdb) call my_function(10, "test")
(gdb) print strlen("hello")
```

### `info frame`
**Purpose**: Display current stack frame information
**Syntax**: `info frame [frame-number]`
**Example**:
```gdb
(gdb) info frame
(gdb) info frame 2
```

### `set debug entry-values`
**Purpose**: Enable debug output for entry values
**Syntax**: `set debug entry-values on`
**Example**:
```gdb
(gdb) set debug entry-values on
```

### `frame` / `f`
**Purpose**: Select stack frame
**Syntax**: `frame [frame-number]`
**Example**:
```gdb
(gdb) frame 1
(gdb) f 0
```

### `up` / `down`
**Purpose**: Navigate up/down stack frames
**Syntax**: `up [count]` / `down [count]`
**Example**:
```gdb
(gdb) up
(gdb) down 2
```

---

## Breakpoint Commands

### `break` / `b`
**Purpose**: Set breakpoints
**Syntax**: `break [location]`
**Examples**:
```gdb
# Break on line number
(gdb) break 10
(gdb) break file.c:10

# Break on function
(gdb) break main
(gdb) break function_name

# Break on address
(gdb) break *0x400522

# Break in anonymous namespace
(gdb) break 'namespace::function'
```

### `tbreak` / `tb`
**Purpose**: Set temporary breakpoint (deleted after hit)
**Syntax**: `tbreak [location]`
**Example**:
```gdb
(gdb) tbreak main
```

### `break ... if condition`
**Purpose**: Set conditional breakpoint
**Syntax**: `break [location] if condition`
**Example**:
```gdb
(gdb) break main if argc > 1
(gdb) break 10 if i == 5
```

### `ignore`
**Purpose**: Ignore breakpoint for specified number of hits
**Syntax**: `ignore breakpoint-number count`
**Example**:
```gdb
(gdb) ignore 1 5  # Ignore breakpoint 1 for 5 hits
```

### `save breakpoints`
**Purpose**: Save breakpoints to file
**Syntax**: `save breakpoints filename`
**Example**:
```gdb
(gdb) save breakpoints my_breakpoints.txt
```

---

## Watchpoint Commands

### `watch`
**Purpose**: Set watchpoint on variable
**Syntax**: `watch variable`
**Example**:
```gdb
(gdb) watch my_variable
(gdb) watch *pointer
```

### `watch ... thread thread-id`
**Purpose**: Set thread-specific watchpoint
**Syntax**: `watch variable thread thread-id`
**Example**:
```gdb
(gdb) watch my_var thread 2
```

### `rwatch`
**Purpose**: Set read watchpoint
**Syntax**: `rwatch variable`
**Example**:
```gdb
(gdb) rwatch my_variable
```

### `awatch`
**Purpose**: Set read/write watchpoint
**Syntax**: `awatch variable`
**Example**:
```gdb
(gdb) awatch my_variable
```

---

## Catchpoint Commands

### `tcatch`
**Purpose**: Set catchpoint that triggers only once
**Syntax**: `tcatch event`
**Example**:
```gdb
(gdb) tcatch fork
```

### `catch fork`
**Purpose**: Catch fork system calls
**Syntax**: `catch fork`
**Example**:
```gdb
(gdb) catch fork
```

### `catch vfork`
**Purpose**: Catch vfork system calls
**Syntax**: `catch vfork`
**Example**:
```gdb
(gdb) catch vfork
```

### `catch exec`
**Purpose**: Catch exec system calls
**Syntax**: `catch exec`
**Example**:
```gdb
(gdb) catch exec
```

### `catch syscall`
**Purpose**: Catch system calls
**Syntax**: `catch syscall [syscall-name]`
**Example**:
```gdb
(gdb) catch syscall
(gdb) catch syscall open
```

### `catch syscall ptrace`
**Purpose**: Catch ptrace calls (anti-debugging)
**Syntax**: `catch syscall ptrace`
**Example**:
```gdb
(gdb) catch syscall ptrace
```

---

## Print Commands

### `print` / `p`
**Purpose**: Print variable values
**Syntax**: `print [format] expression`
**Examples**:
```gdb
# Print variable
(gdb) print my_variable
(gdb) p my_variable

# Print with format
(gdb) print/x my_variable  # Hexadecimal
(gdb) print/c my_variable  # Character
(gdb) print/s my_variable  # String
```

### `print ...@count`
**Purpose**: Print array elements
**Syntax**: `print array@count`
**Example**:
```gdb
(gdb) print array@10
(gdb) print *ptr@5
```

### `print ...[start:end]`
**Purpose**: Print array slice
**Syntax**: `print array[start:end]`
**Example**:
```gdb
(gdb) print array[2:5]
```

### `print ...{type}`
**Purpose**: Print with specific type
**Syntax**: `print {type}expression`
**Example**:
```gdb
(gdb) print {int}0x400000
```

### `info locals`
**Purpose**: Print local variables
**Syntax**: `info locals`
**Example**:
```gdb
(gdb) info locals
```

### `info variables`
**Purpose**: Print global variables
**Syntax**: `info variables [regex]`
**Example**:
```gdb
(gdb) info variables
(gdb) info variables global_*
```

### `info static`
**Purpose**: Print static variables
**Syntax**: `info static`
**Example**:
```gdb
(gdb) info static
```

### `x` (Examine)
**Purpose**: Examine memory
**Syntax**: `x/[count][format][size] address`
**Examples**:
```gdb
# Examine memory as integers
(gdb) x/10i 0x400000

# Examine as strings
(gdb) x/s 0x400000

# Examine as characters
(gdb) x/20c 0x400000
```

### `list` / `l`
**Purpose**: Print source code lines
**Syntax**: `list [location]`
**Example**:
```gdb
(gdb) list
(gdb) list 10
(gdb) list function_name
```

### `set print pretty on`
**Purpose**: Pretty print structures
**Syntax**: `set print pretty on`
**Example**:
```gdb
(gdb) set print pretty on
(gdb) print my_struct
```

### `set print object on`
**Purpose**: Print derived type information
**Syntax**: `set print object on`
**Example**:
```gdb
(gdb) set print object on
(gdb) print base_ptr
```

### `set print array on`
**Purpose**: Print array indexes
**Syntax**: `set print array on`
**Example**:
```gdb
(gdb) set print array on
(gdb) print my_array
```

### `set print elements`
**Purpose**: Set maximum elements to print
**Syntax**: `set print elements count`
**Example**:
```gdb
(gdb) set print elements 100
```

---

## Multi-process/Thread Commands

### `attach`
**Purpose**: Attach to running process
**Syntax**: `attach process-id`
**Example**:
```gdb
(gdb) attach 1234
```

### `set follow-fork-mode child`
**Purpose**: Follow child process after fork
**Syntax**: `set follow-fork-mode child`
**Example**:
```gdb
(gdb) set follow-fork-mode child
```

### `set detach-on-fork off`
**Purpose**: Keep both processes after fork
**Syntax**: `set detach-on-fork off`
**Example**:
```gdb
(gdb) set detach-on-fork off
```

### `info threads`
**Purpose**: List all threads
**Syntax**: `info threads`
**Example**:
```gdb
(gdb) info threads
```

### `thread`
**Purpose**: Switch to thread
**Syntax**: `thread thread-id`
**Example**:
```gdb
(gdb) thread 2
```

### `thread apply all`
**Purpose**: Apply command to all threads
**Syntax**: `thread apply all command`
**Example**:
```gdb
(gdb) thread apply all bt
(gdb) thread apply all print variable
```

### `set scheduler-locking on`
**Purpose**: Lock scheduler to current thread
**Syntax**: `set scheduler-locking on`
**Example**:
```gdb
(gdb) set scheduler-locking on
```

### `add-inferior`
**Purpose**: Add new inferior
**Syntax**: `add-inferior [-copies n] [-exec executable]`
**Example**:
```gdb
(gdb) add-inferior
(gdb) add-inferior -exec myprogram
```

### `inferior`
**Purpose**: Switch to inferior
**Syntax**: `inferior inferior-id`
**Example**:
```gdb
(gdb) inferior 2
```

---

## Core Dump Commands

### `generate-core-file`
**Purpose**: Generate core dump file
**Syntax**: `generate-core-file [filename]`
**Example**:
```gdb
(gdb) generate-core-file
(gdb) generate-core-file my_core
```

### `core-file`
**Purpose**: Load core dump file
**Syntax**: `core-file filename`
**Example**:
```gdb
(gdb) core-file core.1234
```

---

## Assembly Commands

### `set disassembly-flavor`
**Purpose**: Set assembly syntax
**Syntax**: `set disassembly-flavor flavor`
**Example**:
```gdb
(gdb) set disassembly-flavor intel
(gdb) set disassembly-flavor att
```

### `disassemble` / `disas`
**Purpose**: Disassemble code
**Syntax**: `disassemble [location]`
**Example**:
```gdb
(gdb) disassemble main
(gdb) disas 0x400000,0x400010
```

### `set disassemble-next-line on`
**Purpose**: Auto-disassemble next line
**Syntax**: `set disassemble-next-line on`
**Example**:
```gdb
(gdb) set disassemble-next-line on
```

### `layout asm`
**Purpose**: Show assembly window
**Syntax**: `layout asm`
**Example**:
```gdb
(gdb) layout asm
```

### `info registers`
**Purpose**: Print register values
**Syntax**: `info registers [register-name]`
**Example**:
```gdb
(gdb) info registers
(gdb) info registers eax
```

---

## Program Execution Commands

### `set var`
**Purpose**: Set variable value
**Syntax**: `set var variable = value`
**Example**:
```gdb
(gdb) set var my_var = 10
(gdb) set var $eax = 0
```

### `set {type}address = value`
**Purpose**: Set memory value
**Syntax**: `set {type}address = value`
**Example**:
```gdb
(gdb) set {int}0x400000 = 42
```

### `jump`
**Purpose**: Jump to location
**Syntax**: `jump location`
**Example**:
```gdb
(gdb) jump 10
(gdb) jump *0x400000
```

### `commands`
**Purpose**: Set breakpoint commands
**Syntax**: `commands [breakpoint-number]`
**Example**:
```gdb
(gdb) commands 1
> print my_var
> continue
> end
```

---

## Signal Commands

### `info signals`
**Purpose**: List signal information
**Syntax**: `info signals [signal-name]`
**Example**:
```gdb
(gdb) info signals
(gdb) info signals SIGINT
```

### `handle`
**Purpose**: Set signal handling
**Syntax**: `handle signal action`
**Example**:
```gdb
(gdb) handle SIGINT stop
(gdb) handle SIGUSR1 print
```

### `signal`
**Purpose**: Send signal to program
**Syntax**: `signal signal-name`
**Example**:
```gdb
(gdb) signal SIGUSR1
```

---

## Shared Library Commands

### `info sharedlibrary`
**Purpose**: List shared libraries
**Syntax**: `info sharedlibrary [regex]`
**Example**:
```gdb
(gdb) info sharedlibrary
(gdb) info sharedlibrary libc
```

---

## Script Commands

### `source`
**Purpose**: Execute script file
**Syntax**: `source filename`
**Example**:
```gdb
(gdb) source my_script.gdb
```

### `define`
**Purpose**: Define command
**Syntax**: `define command-name`
**Example**:
```gdb
(gdb) define my_command
> print $arg0
> end
```

### `set history save on`
**Purpose**: Save command history
**Syntax**: `set history save on`
**Example**:
```gdb
(gdb) set history save on
```

---

## Source File Commands

### `directory`
**Purpose**: Add source directory
**Syntax**: `directory directory-path`
**Example**:
```gdb
(gdb) directory /path/to/source
```

### `set substitute-path`
**Purpose**: Replace source path
**Syntax**: `set substitute-path from to`
**Example**:
```gdb
(gdb) set substitute-path /old/path /new/path
```

---

## Graphical Interface Commands

### `tui enable`
**Purpose**: Enable TUI mode
**Syntax**: `tui enable`
**Example**:
```gdb
(gdb) tui enable
```

### `layout`
**Purpose**: Set layout
**Syntax**: `layout layout-name`
**Example**:
```gdb
(gdb) layout src
(gdb) layout asm
(gdb) layout regs
```

### `winheight`
**Purpose**: Set window height
**Syntax**: `winheight window-name height`
**Example**:
```gdb
(gdb) winheight src 20
```

---

## Miscellaneous Commands

### `help`
**Purpose**: Get command help
**Syntax**: `help [command]`
**Example**:
```gdb
(gdb) help
(gdb) help break
```

### `apropos`
**Purpose**: Search commands
**Syntax**: `apropos word`
**Example**:
```gdb
(gdb) apropos breakpoint
```

### `set prompt`
**Purpose**: Set command prompt
**Syntax**: `set prompt string`
**Example**:
```gdb
(gdb) set prompt (gdb) >
```

### `set logging on`
**Purpose**: Enable logging
**Syntax**: `set logging on [filename]`
**Example**:
```gdb
(gdb) set logging on debug.log
```

### `set args`
**Purpose**: Set program arguments
**Syntax**: `set args arguments`
**Example**:
```gdb
(gdb) set args arg1 arg2
```

### `set environment`
**Purpose**: Set environment variable
**Syntax**: `set environment variable=value`
**Example**:
```gdb
(gdb) set environment PATH=/new/path
```

### `shell`
**Purpose**: Execute shell command
**Syntax**: `shell command`
**Example**:
```gdb
(gdb) shell ls -la
(gdb) shell make
```

---

## Special Variables

### `$_` and `$__`
**Purpose**: Convenience variables
**Usage**:
```gdb
(gdb) print $_
(gdb) print $__
```

### `$_thread`
**Purpose**: Current thread number
**Usage**:
```gdb
(gdb) print $_thread
```

### `$_exitcode`
**Purpose**: Program exit code
**Usage**:
```gdb
(gdb) print $_exitcode
```

### `$_siginfo`
**Purpose**: Signal information
**Usage**:
```gdb
(gdb) print $_siginfo
```

---

## Command Shortcuts

### Common Shortcuts
- `s` = `step`
- `n` = `next`
- `c` = `continue`
- `b` = `break`
- `p` = `print`
- `l` = `list`
- `f` = `frame`
- `bt` = `backtrace`
- `r` = `run`
- `q` = `quit`

### Abbreviation Rules
- Commands can be abbreviated to unique prefix
- Use `help` to see all commands starting with prefix
- Use `Tab` completion for command names

---

## Configuration Files

### `.gdbinit`
**Location**: `~/.gdbinit` or `./.gdbinit`
**Purpose**: GDB initialization commands
**Example**:
```gdb
# .gdbinit file
set history save on
set print pretty on
set print object on
set disassembly-flavor intel
```

---

*This reference covers all GDB commands documented in the 100 GDB Tips project. For more information, see the individual tip files in the `src/` directory.*