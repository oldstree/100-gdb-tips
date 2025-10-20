# Usage Examples

This document provides practical usage examples for all APIs, functions, and components in the 100 GDB Tips project.

## Table of Contents

1. [Build System Examples](#build-system-examples)
2. [GDB Debugging Examples](#gdb-debugging-examples)
3. [Documentation Generation Examples](#documentation-generation-examples)
4. [Advanced Usage Scenarios](#advanced-usage-scenarios)
5. [Troubleshooting Examples](#troubleshooting-examples)

---

## Build System Examples

### Basic Build Process

#### Example 1: Standard Build
```bash
# Navigate to project directory
cd /workspace

# Run build script
./build.sh

# Expected output
mkdir -p "/workspace/html"
html/index.html
html/show-version.html
html/show-copying-warranty.html
# ... (all markdown files converted to HTML)
```

#### Example 2: Custom Build Directory
```bash
# Set custom output directory
export HTML="/tmp/gdb_docs"
./build.sh

# Verify output
ls /tmp/gdb_docs/
# Should contain: index.html, show-version.html, etc.
```

#### Example 3: Custom Source Directory
```bash
# Set custom source directory
export WORKDIR="/path/to/custom/src"
./build.sh
```

### Build System Function Examples

#### Example 1: Using md2html Function
```go
// Example Go code using the md2html function
package main

import (
    "fmt"
    "os"
)

func main() {
    visitor := &Visitor{}
    arg := map[string]string{
        "from": "/path/to/source",
        "to":   "/path/to/output",
    }
    
    err := visitor.md2html(arg)
    if err != nil {
        fmt.Printf("Error: %v\n", err)
        os.Exit(1)
    }
    
    fmt.Println("Conversion completed successfully")
}
```

#### Example 2: Header Fixing Function
```go
// Example of FixHeader function usage
input := `#Header
##  Header
###   Header`

fixed := FixHeader(input)
fmt.Println(fixed)
// Output:
// # Header
// ## Header
// ### Header
```

#### Example 3: Footer Link Removal
```go
// Example of RemoveFooterLink function usage
input := `# Main Content
Some content here.

## links
- [Link1](url1)
- [Link2](url2)

## Other Section
More content here.`

cleaned := RemoveFooterLink(input)
fmt.Println(cleaned)
// Output:
// # Main Content
// Some content here.
//
// ## Other Section
// More content here.
```

---

## GDB Debugging Examples

### Basic Debugging Workflow

#### Example 1: Simple C Program Debugging
```c
// debug_example.c
#include <stdio.h>
#include <stdlib.h>

int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

int main(int argc, char *argv[]) {
    int num = 5;
    if (argc > 1) {
        num = atoi(argv[1]);
    }
    
    printf("Factorial of %d is %d\n", num, factorial(num));
    return 0;
}
```

**Compilation and Debugging**:
```bash
# Compile with debug info
gcc -g -o debug_example debug_example.c

# Start GDB
gdb ./debug_example

# Set breakpoint and run
(gdb) break main
(gdb) run 10
(gdb) step
(gdb) print num
(gdb) call factorial(5)
(gdb) continue
```

#### Example 2: Multi-threaded Program Debugging
```c
// thread_example.c
#include <stdio.h>
#include <pthread.h>
#include <unistd.h>

void* thread_function(void* arg) {
    int thread_id = *(int*)arg;
    printf("Thread %d starting\n", thread_id);
    sleep(2);
    printf("Thread %d finishing\n", thread_id);
    return NULL;
}

int main() {
    pthread_t threads[3];
    int thread_ids[3] = {1, 2, 3};
    
    for (int i = 0; i < 3; i++) {
        pthread_create(&threads[i], NULL, thread_function, &thread_ids[i]);
    }
    
    for (int i = 0; i < 3; i++) {
        pthread_join(threads[i], NULL);
    }
    
    return 0;
}
```

**Multi-threaded Debugging**:
```bash
# Compile with pthread support
gcc -g -pthread -o thread_example thread_example.c

# Debug with GDB
gdb ./thread_example

# Set breakpoint and run
(gdb) break thread_function
(gdb) run

# Thread debugging commands
(gdb) info threads
(gdb) thread 2
(gdb) thread apply all bt
(gdb) set scheduler-locking on
```

### Advanced GDB Techniques

#### Example 1: STL Container Debugging
```cpp
// stl_example.cpp
#include <iostream>
#include <vector>
#include <map>
#include <string>

int main() {
    std::vector<int> vec = {1, 2, 3, 4, 5};
    std::map<std::string, int> my_map;
    my_map["apple"] = 10;
    my_map["banana"] = 20;
    
    // Debug with pretty printing
    return 0;
}
```

**STL Debugging Setup**:
```gdb
# Enable pretty printing
(gdb) python
import sys
sys.path.insert(0, '/usr/share/gcc-*/python')
from libstdcxx.v6.printers import register_libstdcxx_printers
register_libstdcxx_printers(None)
end

# Debug STL containers
(gdb) break main
(gdb) run
(gdb) print vec
# Output: std::vector of length 5 = {1, 2, 3, 4, 5}
(gdb) print my_map
# Output: std::map with 2 elements = {["apple"] = 10, ["banana"] = 20}
```

#### Example 2: Assembly Level Debugging
```c
// asm_example.c
int add_numbers(int a, int b) {
    return a + b;
}

int main() {
    int result = add_numbers(10, 20);
    return result;
}
```

**Assembly Debugging**:
```bash
# Compile
gcc -g -o asm_example asm_example.c

# Debug with assembly
gdb ./asm_example

# Assembly debugging commands
(gdb) set disassembly-flavor intel
(gdb) break add_numbers
(gdb) run
(gdb) disassemble add_numbers
(gdb) layout asm
(gdb) info registers
(gdb) stepi
```

#### Example 3: Core Dump Analysis
```c
// core_example.c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *ptr = NULL;
    *ptr = 42;  // This will cause a segfault
    return 0;
}
```

**Core Dump Generation and Analysis**:
```bash
# Enable core dumps
ulimit -c unlimited

# Run program (will crash)
./core_example
# Output: Segmentation fault (core dumped)

# Analyze core dump
gdb ./core_example core
(gdb) bt
(gdb) info registers
(gdb) print ptr
```

### Signal Handling Examples

#### Example 1: Signal Debugging
```c
// signal_example.c
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

void signal_handler(int sig) {
    printf("Received signal %d\n", sig);
}

int main() {
    signal(SIGUSR1, signal_handler);
    signal(SIGINT, signal_handler);
    
    printf("PID: %d\n", getpid());
    printf("Send SIGUSR1: kill -USR1 %d\n", getpid());
    
    while(1) {
        sleep(1);
    }
    
    return 0;
}
```

**Signal Debugging**:
```bash
# Compile and run
gcc -g -o signal_example signal_example.c
gdb ./signal_example

# Signal debugging commands
(gdb) break signal_handler
(gdb) run
# In another terminal: kill -USR1 <pid>
(gdb) info signals
(gdb) handle SIGUSR1 print
(gdb) signal SIGUSR1
```

---

## Documentation Generation Examples

### Markdown Processing Examples

#### Example 1: Basic Markdown File
```markdown
# My GDB Tip

## 例子 (Example)
```c
#include <stdio.h>
int main() {
    printf("Hello, World!\n");
    return 0;
}
```

## 技巧 (Technique)
Use `print` command to display variable values:
```gdb
(gdb) print my_variable
```

## 贡献者 (Contributors)
John Doe
```

**Processing Result**:
- Links converted: `[text](file.md)` → `[text](<file.html>)`
- Headers formatted: `#Header` → `# Header`
- Footer links removed
- Converted to HTML with GitHub CSS

#### Example 2: Complex Markdown with Links
```markdown
# Advanced Debugging

See also [Basic Commands](basic-commands.md) and [Troubleshooting](troubleshooting.md).

## 例子 (Example)
```c
// Complex example with multiple functions
int complex_function(int *array, int size) {
    int sum = 0;
    for (int i = 0; i < size; i++) {
        sum += array[i];
    }
    return sum;
}
```

## 技巧 (Technique)
Use `x` command to examine memory:
```gdb
(gdb) x/10i complex_function
(gdb) x/10x array
```

## 贡献者 (Contributors)
Jane Smith
```

### Build System Integration Examples

#### Example 1: Custom Build Script
```bash
#!/bin/bash
# custom_build.sh

# Set custom directories
export SRC="/path/to/source"
export HTML="/path/to/output"

# Run build
./build.sh

# Post-process HTML files
find "$HTML" -name "*.html" -exec sed -i 's/old_text/new_text/g' {} \;

# Generate index
echo "Build completed at $(date)" > "$HTML/build_info.txt"
```

#### Example 2: Automated Documentation Updates
```bash
#!/bin/bash
# auto_update.sh

# Check for changes
if [ -n "$(git diff --name-only src/)" ]; then
    echo "Changes detected in src/, rebuilding..."
    ./build.sh
    
    # Commit changes
    git add html/
    git commit -m "Update documentation: $(date)"
    git push
else
    echo "No changes detected"
fi
```

---

## Advanced Usage Scenarios

### Example 1: Custom GDB Configuration

#### .gdbinit Configuration
```gdb
# ~/.gdbinit
# Enable pretty printing
python
import sys
sys.path.insert(0, '/usr/share/gcc-*/python')
from libstdcxx.v6.printers import register_libstdcxx_printers
register_libstdcxx_printers(None)
end

# Set custom prompt
set prompt (gdb) >

# Enable logging
set logging on
set logging file debug.log

# Set disassembly flavor
set disassembly-flavor intel

# Enable history
set history save on
set history size 1000

# Custom commands
define my_bt
    bt full
    info registers
end

define my_vars
    info locals
    info args
end
```

### Example 2: Automated Testing with GDB

#### Test Script
```bash
#!/bin/bash
# test_debug.sh

PROGRAM="my_program"
TEST_CASES=(
    "test_case_1"
    "test_case_2"
    "test_case_3"
)

for test_case in "${TEST_CASES[@]}"; do
    echo "Testing: $test_case"
    
    # Create GDB script
    cat > gdb_script.gdb << EOF
break main
run $test_case
bt
info locals
quit
EOF
    
    # Run GDB with script
    gdb -batch -x gdb_script.gdb ./$PROGRAM
    
    # Clean up
    rm gdb_script.gdb
done
```

### Example 3: Memory Leak Detection

#### Memory Debugging Script
```bash
#!/bin/bash
# memory_debug.sh

PROGRAM="memory_program"

# Set up memory debugging
export MALLOC_CHECK_=2
export MALLOC_PERTURB_=42

# Run with Valgrind
valgrind --leak-check=full --show-leak-kinds=all ./$PROGRAM

# Or use GDB for memory debugging
gdb ./$PROGRAM << EOF
break malloc
break free
run
info breakpoints
continue
bt
quit
EOF
```

---

## Troubleshooting Examples

### Example 1: Build System Issues

#### Missing Dependencies
```bash
# Error: can't find go
# Solution: Install Go
wget https://golang.org/dl/go1.19.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.19.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin

# Error: can't find md2min
# Solution: Install md2min
go get github.com/fairlyblank/md2min
```

#### Permission Issues
```bash
# Error: Permission denied
# Solution: Fix permissions
chmod +x build.sh
chmod 755 html/
```

### Example 2: GDB Debugging Issues

#### No Debug Information
```bash
# Problem: No debug info
gcc -o program program.c  # Missing -g flag

# Solution: Recompile with debug info
gcc -g -o program program.c
```

#### Symbol Loading Issues
```bash
# Problem: Symbols not loaded
# Solution: Load symbols manually
(gdb) file program
(gdb) symbol-file program
```

#### Thread Issues
```bash
# Problem: Thread debugging not working
# Solution: Enable thread debugging
(gdb) set scheduler-locking off
(gdb) info threads
(gdb) thread apply all bt
```

### Example 3: Documentation Issues

#### Broken Links
```bash
# Problem: HTML links not working
# Solution: Check markdown link format
# Correct: [text](file.md)
# Incorrect: [text](file)

# Fix in source files
sed -i 's/\[\(.*\)\](\([^.]*\))/[\1](\2.md)/g' src/*.md
```

#### Header Formatting Issues
```bash
# Problem: Headers not formatted correctly
# Solution: Fix header spacing
sed -i 's/^#\([^ ]\)/# \1/g' src/*.md
```

---

## Integration Examples

### Example 1: CI/CD Integration

#### GitHub Actions Workflow
```yaml
# .github/workflows/docs.yml
name: Build Documentation

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Set up Go
      uses: actions/setup-go@v2
      with:
        go-version: 1.19
    
    - name: Install md2min
      run: go get github.com/fairlyblank/md2min
    
    - name: Build documentation
      run: ./build.sh
    
    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./html
```

### Example 2: Docker Integration

#### Dockerfile
```dockerfile
FROM golang:1.19-alpine

# Install dependencies
RUN apk add --no-cache bash git

# Install md2min
RUN go get github.com/fairlyblank/md2min

# Copy project
COPY . /workspace
WORKDIR /workspace

# Build documentation
RUN ./build.sh

# Expose port for web server
EXPOSE 8000

# Start web server
CMD ["python3", "-m", "http.server", "8000", "--directory", "html"]
```

#### Docker Compose
```yaml
# docker-compose.yml
version: '3.8'

services:
  gdb-docs:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - ./src:/workspace/src
    command: >
      sh -c "
        ./build.sh &&
        python3 -m http.server 8000 --directory html
      "
```

---

*These examples demonstrate practical usage of all APIs, functions, and components in the 100 GDB Tips project. For more specific examples, refer to the individual tip files in the `src/` directory.*