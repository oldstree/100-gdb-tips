# Comprehensive API Documentation

This document provides comprehensive documentation for all public APIs, functions, and components in the 100 GDB Tips project.

## Table of Contents

1. [Build System APIs](#build-system-apis)
2. [GDB Command APIs](#gdb-command-apis)
3. [Documentation Generation APIs](#documentation-generation-apis)
4. [Usage Examples](#usage-examples)
5. [Contributing Guidelines](#contributing-guidelines)

---

## Build System APIs

### Overview
The build system consists of a shell script (`build.sh`) and a Go program (`utils/build.go`) that converts Markdown documentation files to HTML format.

### `build.sh` - Build Script

**Purpose**: Main build entry point that orchestrates the HTML generation process.

**Dependencies**:
- Go programming language
- md2min tool (Markdown to minimal HTML converter)

**Usage**:
```bash
./build.sh
```

**Functions**:
- Validates required dependencies (go, md2min)
- Creates output directory (`html/`)
- Sets environment variables for source and output paths
- Invokes the Go build program

**Environment Variables**:
- `SRC`: Source directory (default: `$TOPDIR/src`)
- `HTML`: HTML output directory (default: `$TOPDIR/html`)

### `utils/build.go` - Go Build Program

**Package**: `main`

**Purpose**: Converts Markdown files to HTML using md2min library.

#### Functions

##### `main()`
**Signature**: `func main()`
**Purpose**: Entry point that sets up environment and invokes the markdown conversion process.

**Environment Variables**:
- `HTML`: Output directory for HTML files
- `WORKDIR`: Source directory for Markdown files

**Returns**: None (exits on error)

##### `md2html(arg map[string]string) error`
**Signature**: `func (self *Visitor) md2html(arg map[string]string) error`
**Purpose**: Recursively processes all `.md` files in the source directory and converts them to HTML.

**Parameters**:
- `arg["from"]`: Source directory path
- `arg["to"]`: Destination directory path

**Process**:
1. Walks through all files in source directory
2. Filters for `.md` files only
3. Processes markdown links to convert `.md` references to `.html`
4. Applies header formatting fixes
5. Removes footer links
6. Converts to HTML using md2min

**Returns**: `error` if file processing fails

##### `FixHeader(input string) string`
**Signature**: `func FixHeader(input string) string`
**Purpose**: Ensures proper spacing in markdown headers.

**Process**:
- Finds all lines starting with `#`
- Ensures exactly one space after `#` characters
- Removes extra spaces

**Parameters**:
- `input`: Raw markdown content

**Returns**: Formatted markdown content

##### `RemoveFooterLink(input string) string`
**Signature**: `func RemoveFooterLink(input string) string`
**Purpose**: Removes footer link sections from markdown content.

**Process**:
- Uses regex to find and remove sections starting with `## links` or higher
- Removes all content until the next section

**Parameters**:
- `input`: Markdown content

**Returns**: Content with footer links removed

---

## GDB Command APIs

### Overview
The project contains 100+ GDB debugging tips organized into categories. Each tip represents a specific GDB command or technique.

### Categories

#### 1. Information Display (`信息显示`)
- **show-version**: Display GDB version information
- **show-copying-warranty**: Display GDB copyright information
- **start-gdb-silently**: Start GDB without prompt information
- **quit-gdb-silently**: Exit GDB without prompt information
- **set-pagination-off**: Disable output pausing for large outputs

#### 2. Functions (`函数`)
- **info-function**: List function names
- **step-and-next-function**: Control stepping into functions with debug info
- **set-step-mode-on**: Step into functions without debug info
- **finish-and-return**: Exit current function being debugged
- **call-func**: Execute functions directly
- **info-frame**: Print function stack frame information
- **set-debug-entry-values**: Print tail call stack frame information
- **select-frame**: Select function stack frame
- **up-down-select-frame**: Navigate up/down stack frames

#### 3. Breakpoints (`断点`)
- **break-anonymous-namespace**: Set breakpoints in anonymous namespaces
- **break-on-address**: Set breakpoints on program addresses
- **break-on-entry**: Set breakpoints at program entry point
- **break-on-linenum**: Set breakpoints on file line numbers
- **save-breakpoints**: Save configured breakpoints
- **set-tbreak**: Set temporary breakpoints
- **set-condition-break**: Set conditional breakpoints
- **ignore-break**: Ignore breakpoints

#### 4. Watchpoints (`观察点`)
- **set-watchpoint**: Set watchpoints
- **set-watchpoint-on-specified-thread**: Set thread-specific watchpoints
- **set-read-watchpoint**: Set read watchpoints
- **set-read-write-watchpoint**: Set read/write watchpoints

#### 5. Catchpoints (`Catchpoint`)
- **tcatch**: Set catchpoints that trigger only once
- **catch-fork**: Set catchpoints for fork calls
- **catch-vfork**: Set catchpoints for vfork calls
- **catch-exec**: Set catchpoints for exec calls
- **catch-syscall**: Set catchpoints for system calls
- **catch-ptrace**: Set catchpoints for ptrace calls (anti-debugging)

#### 6. Printing (`打印`)
- **print-ascii-and-wide-string**: Print ASCII and wide character strings
- **print-STL-container**: Print STL container contents
- **print-large-array**: Print large array contents
- **print-consecutive-array-elements**: Print consecutive array elements
- **print-array-indexes**: Print array index values
- **print-formatted-array**: Format array printing
- **print-local-variables**: Print function local variables
- **print-process-memory**: Print process memory information
- **print-static-variables**: Print static variable values
- **print-variable-info**: Print variable type and file location
- **examine-memory**: Print memory values
- **print-source-lines**: Print source code lines
- **set-print-pretty-on**: Print one struct member per line
- **print-derived-type**: Print objects by derived type
- **set-io-tty**: Specify program input/output device
- **use-$_-$__-variables**: Use `$_` and `$__` variables
- **print-malloc-memory**: Print dynamically allocated memory info
- **print-frame-variables**: Print variables in call stack frames

#### 7. Multi-process/Thread (`多进程/线程`)
- **attach-process**: Debug already running processes
- **set-follow-fork-mode-child**: Debug child processes
- **set-detach-on-fork**: Debug both parent and child processes
- **print-threads**: View thread information
- **print-all-threads-bt**: Print all thread stack information
- **maint-info-sol-threads**: Use maintenance commands to view thread info on Solaris
- **show-print-thread-events**: Hide thread start/exit information
- **set-scheduler-locking-on**: Allow only one thread to run
- **use-$_thread-variable**: Use `$_thread` variable
- **add-copy-inferiors**: Debug multiple programs in one GDB session
- **maint-info-program-space**: Print program process space information
- **use-$_exitcode-variable**: Use `$_exitcode` variable

#### 8. Core Dump Files (`core dump文件`)
- **generate-core-dump-file**: Generate core dump files for debugging processes
- **load-executable-and-coredump-file**: Load executable and core dump files

#### 9. Assembly (`汇编`)
- **set-disassembly-flavor**: Set assembly instruction format
- **break-on-first-assembly-code**: Set breakpoints on first assembly instruction of functions
- **disassemble-next-line**: Auto-disassemble next code to execute
- **map-source-code-and-assembly**: Map source code and assembly instructions
- **display-instruction-pc**: Display next assembly instruction to execute
- **print-registers**: Print register values
- **disassemble-raw-machine-code**: Display raw machine code

#### 10. Program Execution Changes (`改变程序的执行`)
- **change-string**: Change string values
- **set-var**: Set variable values
- **modify-pc-register**: Modify PC register values
- **jump**: Jump to specified location for execution
- **breakpoint-command**: Use breakpoint commands to change program execution
- **patch-program**: Modify debugged program binary files

#### 11. Signals (`信号`)
- **info-signals**: View signal handling information
- **stop-signal**: Control whether program pauses on signals
- **print-signal**: Control whether signal information is printed
- **pass-signal**: Control whether signals are passed to program
- **send-signal**: Send signals to program
- **use-$_siginfo-variable**: Use `$_siginfo` variable

#### 12. Shared Libraries (`共享库`)
- **info_sharedlibrary**: Display shared library information

#### 13. Scripts (`脚本`)
- **config-gdbinit**: Configure GDB init file
- **set-script-extension**: Set script file parsing method
- **save-history-commands**: Save command history

#### 14. Source Files (`源文件`)
- **directory**: Set source file search path
- **substitute-path**: Replace source file search directories

#### 15. Graphical Interface (`图形化界面`)
- **tui-mode**: Enter and exit graphical debugging interface
- **layout-asm**: Display assembly code window
- **layout-regs**: Display register window
- **winheight**: Adjust window size

#### 16. Miscellaneous (`其它`)
- **option-format**: Command line option format
- **preprocessor-macro**: Support preprocessor macro information
- **keep-unused-types**: Keep unused types
- **use-short-command**: Use command abbreviations
- **run-shell-command**: Execute shell commands and make in GDB
- **run-cd-pwd**: Execute cd and pwd commands in GDB
- **set-prompt**: Set command prompt
- **set-program-args**: Set debugged program arguments
- **set-program-env**: Set debugged program environment variables
- **help**: Get command help information
- **set-logging**: Record GDB execution process
- **show-vtbl-content**: Print C++ virtual table and contents

---

## Documentation Generation APIs

### Markdown Processing Pipeline

The documentation generation system processes markdown files through several stages:

1. **File Discovery**: Recursively finds all `.md` files
2. **Link Processing**: Converts internal markdown links to HTML links
3. **Header Formatting**: Ensures proper header spacing
4. **Footer Cleanup**: Removes unwanted footer links
5. **HTML Conversion**: Uses md2min to convert to minimal HTML

### Link Processing

**Pattern**: `\[(.*?)\]\(<?(.*?)\.md>?\)`
**Replacement**: `[$1](<$2.html>)`

This converts markdown internal links to HTML links.

### Header Formatting

**Pattern**: `^(#+)\s*(.+)$`
**Replacement**: `$1 $2`

Ensures exactly one space after `#` characters in headers.

### Footer Removal

**Pattern**: `^#{2,} links.*?\n(.+\n)*`
**Replacement**: (empty string)

Removes sections starting with `## links` or higher.

---

## Usage Examples

### Building the Documentation

```bash
# Prerequisites
# 1. Install Go: https://golang.org/dl/
# 2. Install md2min: go get github.com/fairlyblank/md2min

# Build HTML documentation
./build.sh

# Output will be in html/ directory
ls html/
```

### Using GDB Commands

#### Basic Information Display
```gdb
# Show GDB version
(gdb) show version

# Start GDB silently
gdb -q program

# Exit GDB silently
(gdb) quit
```

#### Function Debugging
```gdb
# List all functions
(gdb) info functions

# Step into function with debug info
(gdb) step

# Step over function
(gdb) next

# Call function directly
(gdb) call function_name()

# Print stack frame info
(gdb) info frame
```

#### Breakpoint Management
```gdb
# Set breakpoint on line
(gdb) break filename.c:10

# Set breakpoint on address
(gdb) break *0x400522

# Set temporary breakpoint
(gdb) tbreak main

# Set conditional breakpoint
(gdb) break main if argc > 1

# Save breakpoints to file
(gdb) save breakpoints breakpoints.txt
```

#### Variable Inspection
```gdb
# Print local variables
(gdb) info locals

# Print all variables in stack frames
(gdb) bt full

# Print specific variable
(gdb) print variable_name

# Set variable value
(gdb) set var variable_name = new_value

# Print STL container (with pretty printer)
(gdb) print vector_name
```

#### Multi-threaded Debugging
```gdb
# List all threads
(gdb) info threads

# Switch to specific thread
(gdb) thread 2

# Print all thread stacks
(gdb) thread apply all bt

# Lock scheduler to current thread
(gdb) set scheduler-locking on
```

### Customizing GDB

#### .gdbinit Configuration
```gdb
# Set pretty printing for STL
python
import sys
sys.path.insert(0, '/path/to/gdb_printers')
from libstdcxx.v6.printers import register_libstdcxx_printers
register_libstdcxx_printers(None)
end

# Set custom prompt
(gdb) set prompt (gdb) >

# Enable logging
(gdb) set logging on
(gdb) set logging file debug.log
```

---

## Contributing Guidelines

### Adding New GDB Tips

1. **Create Markdown File**: Add a new `.md` file in the `src/` directory
2. **Follow Naming Convention**: Use descriptive names like `tip-name.md`
3. **Use Standard Format**:
   ```markdown
   # Tip Title
   
   ## 例子 (Example)
   [Code example here]
   
   ## 技巧 (Technique)
   [Explanation and GDB commands]
   
   ## 贡献者 (Contributors)
   [Your name]
   ```

4. **Update Index**: Add the new tip to `src/index.md` in the appropriate category
5. **Test Build**: Run `./build.sh` to ensure the new tip builds correctly

### Build System Modifications

When modifying the build system:

1. **Test Dependencies**: Ensure Go and md2min are available
2. **Validate Output**: Check that HTML output is correct
3. **Update Documentation**: Update this API documentation if needed

### Code Style

- **Go Code**: Follow standard Go formatting (`gofmt`)
- **Shell Scripts**: Use POSIX-compliant shell syntax
- **Markdown**: Follow the established format in existing files

---

## Dependencies

### Required Tools
- **Go**: Version 1.11+ (for build system)
- **md2min**: Markdown to minimal HTML converter
- **Bash**: For build script execution

### Installation Commands
```bash
# Install Go
# Download from https://golang.org/dl/

# Install md2min
go get github.com/fairlyblank/md2min

# Verify installation
go version
md2min --help
```

---

## License

This project uses the GNU Free Documentation License. See the LICENSE file for details.

---

## Support

- **Website**: http://www.hellogcc.org
- **IRC**: #hellogcc on freenode
- **Mailing List**: http://www.freelists.org/list/hellogcc
- **GDB Manual**: https://sourceware.org/gdb/onlinedocs/gdb

---

*This documentation was generated automatically from the project source code and markdown files.*