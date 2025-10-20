# Build System Function Reference

This document provides detailed technical reference for all functions and components in the build system.

## File Structure

```
/workspace/
├── build.sh                 # Main build script
├── utils/
│   └── build.go            # Go build program
└── src/                    # Markdown source files
    ├── index.md           # Main index file
    └── *.md              # Individual tip files
```

---

## build.sh - Shell Script Reference

### Script Overview
- **File**: `build.sh`
- **Purpose**: Main build entry point
- **Shell**: POSIX-compliant shell (`#!/bin/sh`)
- **Dependencies**: Go, md2min

### Functions

#### `main()` (implicit)
**Purpose**: Main execution flow
**Parameters**: None
**Returns**: Exit code (0 for success, non-zero for failure)

**Execution Flow**:
1. Sets `TOPDIR` to script directory
2. Validates Go installation
3. Validates md2min installation
4. Creates output directory
5. Sets environment variables
6. Invokes Go build program

**Environment Variables Set**:
- `SRC`: Source directory (`$TOPDIR/src`)
- `HTML`: HTML output directory (`$TOPDIR/html`)

**Error Handling**:
- Exits with code 0 if Go not found (non-fatal)
- Exits with code 0 if md2min not found (non-fatal)
- Creates output directory if it doesn't exist

---

## utils/build.go - Go Program Reference

### Package Declaration
```go
package main
```

### Imports
```go
import (
    "fmt"
    "github.com/fairlyblank/md2min"
    "io/ioutil"
    "os"
    "path/filepath"
    "regexp"
    "strings"
)
```

### Types

#### `Visitor` struct
```go
type Visitor struct{}
```
**Purpose**: Implements the visitor pattern for file processing
**Methods**: `md2html()`

---

### Functions

#### `main()`
```go
func main()
```

**Purpose**: Program entry point
**Parameters**: None
**Returns**: None (exits on error)

**Process**:
1. Gets environment variables
2. Sets default values if not provided
3. Creates argument map
4. Instantiates Visitor
5. Calls md2html method
6. Handles errors

**Environment Variables**:
- `HTML`: Output directory (default: ".")
- `WORKDIR`: Source directory (default: ".")

**Error Handling**:
- Prints error message if filepath.Walk() fails
- Exits program on error

---

#### `md2html(arg map[string]string) error`
```go
func (self *Visitor) md2html(arg map[string]string) error
```

**Purpose**: Converts all markdown files to HTML
**Receiver**: `*Visitor`
**Parameters**:
- `arg["from"]`: Source directory path
- `arg["to"]`: Destination directory path

**Returns**: `error` if processing fails

**Process**:
1. Walks source directory recursively
2. Filters for `.md` files only
3. Skips directories and symlinks
4. Opens and reads each file
5. Processes markdown content:
   - Converts internal links
   - Fixes headers
   - Removes footer links
6. Creates corresponding HTML file
7. Converts markdown to HTML using md2min
8. Closes files

**File Processing**:
- **Input**: `.md` files in source directory
- **Output**: `.html` files in destination directory
- **Link Conversion**: `[text](file.md)` → `[text](<file.html>)`

**Error Handling**:
- Returns error from filepath.Walk()
- Exits program on file creation error
- Exits program on markdown parsing error

---

#### `FixHeader(input string) string`
```go
func FixHeader(input string) string
```

**Purpose**: Ensures proper spacing in markdown headers
**Parameters**:
- `input`: Raw markdown content

**Returns**: Formatted markdown content

**Process**:
1. Finds all lines starting with `#`
2. Uses regex to capture header level and content
3. Ensures exactly one space after `#` characters
4. Returns formatted content

**Regex Patterns**:
- **Find Headers**: `(?m)^#.+$`
- **Capture Groups**: `^(#+)\s*(.+)$`
  - Group 1: `#` characters
  - Group 2: Header content

**Example**:
```markdown
#Header    → # Header
##  Header → ## Header
```

---

#### `RemoveFooterLink(input string) string`
```go
func RemoveFooterLink(input string) string
```

**Purpose**: Removes footer link sections from markdown
**Parameters**:
- `input`: Markdown content

**Returns**: Content with footer links removed

**Process**:
1. Uses regex to find footer sections
2. Matches sections starting with `## links` or higher
3. Removes entire section including content

**Regex Pattern**:
```
(?m)^#{2,} links.*?\n(.+\n)*
```

**Explanation**:
- `(?m)`: Multiline mode
- `^#{2,}`: Two or more `#` at start of line
- ` links`: Literal " links" text
- `.*?\n`: Non-greedy match to end of line
- `(.+\n)*`: Match additional lines

**Example**:
```markdown
## links
- [Link1](url1)
- [Link2](url2)

## Other Section
Content here
```

Becomes:
```markdown
## Other Section
Content here
```

---

## Markdown Processing Pipeline

### Stage 1: File Discovery
- **Function**: `filepath.Walk()`
- **Filter**: `.md` files only
- **Exclusions**: Directories, symlinks, non-markdown files

### Stage 2: Link Processing
- **Pattern**: `\[(.*?)\]\(<?(.*?)\.md>?\)`
- **Replacement**: `[$1](<$2.html>)`
- **Purpose**: Convert internal markdown links to HTML links

**Examples**:
```markdown
[Show Version](show-version.md) → [Show Version](<show-version.html>)
[Index](index.md) → [Index](<index.html>)
```

### Stage 3: Header Formatting
- **Function**: `FixHeader()`
- **Purpose**: Ensure consistent header spacing
- **Pattern**: `^(#+)\s*(.+)$`
- **Replacement**: `$1 $2`

### Stage 4: Footer Cleanup
- **Function**: `RemoveFooterLink()`
- **Purpose**: Remove unwanted footer sections
- **Pattern**: `^#{2,} links.*?\n(.+\n)*`

### Stage 5: HTML Conversion
- **Library**: `github.com/fairlyblank/md2min`
- **Method**: `md.Parse([]byte(input), out)`
- **Output**: Minimal HTML with GitHub CSS

---

## Error Handling

### Build Script Errors
- **Missing Go**: Non-fatal, exits with code 0
- **Missing md2min**: Non-fatal, exits with code 0
- **Directory Creation**: Fatal, script continues

### Go Program Errors
- **File Walk Error**: Fatal, program exits
- **File Creation Error**: Fatal, program exits with code -1
- **Markdown Parse Error**: Fatal, program exits with code -1

### Error Messages
```bash
# Missing Go
error: can't find go, which is necessary for building html

# Missing md2min
error: can't find md2min, which is necessary for building html

# File creation error
Error creating filename: error details

# Parse error
Parsing Error: error details
```

---

## Environment Variables

### Build Script Variables
- **TOPDIR**: Script directory (`dirname $0`)
- **SRC**: Source directory (`$TOPDIR/src`)
- **HTML**: HTML output directory (`$TOPDIR/html`)

### Go Program Variables
- **HTML**: Output directory (default: ".")
- **WORKDIR**: Source directory (default: ".")

### Setting Variables
```bash
# In build.sh
export SRC="$TOPDIR/src"
export HTML="$TOPDIR/html"

# In Go program
html := os.Getenv("HTML")
if html == "" {
    html = "."
}
```

---

## Dependencies

### External Dependencies
1. **Go**: Programming language
   - **Version**: 1.11+
   - **Installation**: https://golang.org/dl/
   - **Verification**: `go version`

2. **md2min**: Markdown to HTML converter
   - **Installation**: `go get github.com/fairlyblank/md2min`
   - **Verification**: `md2min --help`

### Internal Dependencies
- **Standard Library**: `fmt`, `io/ioutil`, `os`, `path/filepath`, `regexp`, `strings`
- **External Library**: `github.com/fairlyblank/md2min`

---

## Build Process Flow

```mermaid
graph TD
    A[build.sh] --> B{Check Go}
    B -->|Not Found| C[Exit 0]
    B -->|Found| D{Check md2min}
    D -->|Not Found| E[Exit 0]
    D -->|Found| F[Create html/]
    F --> G[Set Environment]
    G --> H[Run build.go]
    H --> I[filepath.Walk]
    I --> J{Is .md file?}
    J -->|No| K[Skip]
    J -->|Yes| L[Read File]
    L --> M[Process Links]
    M --> N[Fix Headers]
    N --> O[Remove Footer]
    O --> P[Convert to HTML]
    P --> Q[Write HTML File]
    Q --> R[Next File]
    K --> R
    R --> S{More Files?}
    S -->|Yes| J
    S -->|No| T[Complete]
```

---

## Testing and Validation

### Build Validation
```bash
# Test build process
./build.sh

# Verify output
ls html/
# Should contain: index.html, show-version.html, etc.

# Check HTML validity
file html/*.html
# Should show: HTML document text
```

### Content Validation
```bash
# Check link conversion
grep -r "\.html" html/
# Should show converted links

# Check header formatting
grep -r "^# " html/
# Should show properly formatted headers
```

### Error Testing
```bash
# Test missing Go
mv /usr/bin/go /usr/bin/go.bak
./build.sh
# Should exit with code 0

# Test missing md2min
mv /usr/bin/md2min /usr/bin/md2min.bak
./build.sh
# Should exit with code 0
```

---

## Performance Considerations

### File Processing
- **Sequential Processing**: Files processed one at a time
- **Memory Usage**: Each file loaded entirely into memory
- **I/O Operations**: Read file, process, write file

### Optimization Opportunities
1. **Parallel Processing**: Process multiple files concurrently
2. **Streaming**: Process large files without loading entirely into memory
3. **Caching**: Skip unchanged files
4. **Batch Operations**: Reduce I/O operations

### Current Limitations
- **Single-threaded**: No parallel processing
- **Memory**: All content loaded into memory
- **No Caching**: All files processed on each build

---

## Troubleshooting

### Common Issues

#### 1. "can't find go" Error
**Cause**: Go not installed or not in PATH
**Solution**:
```bash
# Install Go
# Download from https://golang.org/dl/

# Add to PATH
export PATH=$PATH:/usr/local/go/bin
```

#### 2. "can't find md2min" Error
**Cause**: md2min not installed
**Solution**:
```bash
go get github.com/fairlyblank/md2min
```

#### 3. "Error creating" Error
**Cause**: Permission issues or disk full
**Solution**:
```bash
# Check permissions
ls -la html/

# Check disk space
df -h

# Fix permissions
chmod 755 html/
```

#### 4. "Parsing Error" Error
**Cause**: Invalid markdown syntax
**Solution**:
- Check markdown file syntax
- Validate UTF-8 encoding
- Check for special characters

### Debug Mode
```bash
# Enable verbose output
set -x
./build.sh
```

---

## Future Enhancements

### Potential Improvements
1. **Configuration File**: YAML/JSON config for build options
2. **Template System**: Customizable HTML templates
3. **CSS Themes**: Multiple CSS theme options
4. **Search Index**: Generate search index for documentation
5. **PDF Export**: Generate PDF versions
6. **Live Reload**: Watch for changes and rebuild automatically

### API Extensions
1. **Plugin System**: Support for custom processors
2. **Hook System**: Pre/post processing hooks
3. **Custom Filters**: Additional markdown processing filters
4. **Output Formats**: Support for other output formats

---

*This reference was generated from the build system source code and testing.*