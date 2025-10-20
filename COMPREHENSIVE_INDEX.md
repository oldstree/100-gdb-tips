# Comprehensive Documentation Index

This document serves as the master index for all documentation generated for the 100 GDB Tips project.

## Documentation Overview

This project contains comprehensive documentation for:
- **Build System APIs** - Go-based markdown to HTML conversion system
- **GDB Command APIs** - 100+ debugging tips and commands
- **Documentation Generation APIs** - Automated documentation processing

## Documentation Files

### 1. Main Documentation
- **[API_DOCUMENTATION.md](API_DOCUMENTATION.md)** - Complete API documentation with examples
- **[BUILD_SYSTEM_REFERENCE.md](BUILD_SYSTEM_REFERENCE.md)** - Detailed technical reference for build system
- **[GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md)** - Comprehensive GDB commands reference
- **[USAGE_EXAMPLES.md](USAGE_EXAMPLES.md)** - Practical usage examples for all APIs

### 2. Source Documentation
- **[src/index.md](src/index.md)** - Original Chinese index of GDB tips
- **[src/](src/)** - 100+ individual GDB tip files (Chinese)

### 3. Build System
- **[build.sh](build.sh)** - Main build script
- **[utils/build.go](utils/build.go)** - Go build program

## Quick Start Guide

### For Users
1. **Read API Documentation**: Start with [API_DOCUMENTATION.md](API_DOCUMENTATION.md)
2. **Browse GDB Commands**: Use [GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md)
3. **Try Examples**: Follow [USAGE_EXAMPLES.md](USAGE_EXAMPLES.md)

### For Developers
1. **Build System**: Study [BUILD_SYSTEM_REFERENCE.md](BUILD_SYSTEM_REFERENCE.md)
2. **Function Reference**: Review detailed function documentation
3. **Integration**: Use examples for CI/CD and Docker integration

### For Contributors
1. **Project Structure**: Understand the build system and documentation format
2. **Adding Tips**: Follow the format in existing tip files
3. **Build Process**: Use `./build.sh` to test changes

## API Categories

### Build System APIs
| Component | Purpose | Documentation |
|-----------|---------|---------------|
| `build.sh` | Main build entry point | [API_DOCUMENTATION.md](API_DOCUMENTATION.md#build-system-apis) |
| `build.go` | Markdown to HTML conversion | [BUILD_SYSTEM_REFERENCE.md](BUILD_SYSTEM_REFERENCE.md) |
| `md2html()` | File processing function | [BUILD_SYSTEM_REFERENCE.md](BUILD_SYSTEM_REFERENCE.md#md2html) |
| `FixHeader()` | Header formatting | [BUILD_SYSTEM_REFERENCE.md](BUILD_SYSTEM_REFERENCE.md#fixheader) |
| `RemoveFooterLink()` | Footer cleanup | [BUILD_SYSTEM_REFERENCE.md](BUILD_SYSTEM_REFERENCE.md#removefooterlink) |

### GDB Command Categories
| Category | Commands | Documentation |
|----------|----------|---------------|
| Information Display | `show version`, `show copying`, `-q`, `-batch` | [GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md#information-display-commands) |
| Functions | `info functions`, `step`, `next`, `call`, `finish` | [GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md#function-commands) |
| Breakpoints | `break`, `tbreak`, `ignore`, `save breakpoints` | [GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md#breakpoint-commands) |
| Watchpoints | `watch`, `rwatch`, `awatch` | [GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md#watchpoint-commands) |
| Catchpoints | `catch fork`, `catch exec`, `catch syscall` | [GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md#catchpoint-commands) |
| Printing | `print`, `x`, `info locals`, `info variables` | [GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md#print-commands) |
| Multi-threading | `info threads`, `thread`, `set scheduler-locking` | [GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md#multi-processthread-commands) |
| Assembly | `disassemble`, `info registers`, `layout asm` | [GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md#assembly-commands) |
| Signals | `info signals`, `handle`, `signal` | [GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md#signal-commands) |

## Usage Patterns

### Common GDB Workflows
1. **Basic Debugging**: `gdb program` → `break main` → `run` → `step` → `print`
2. **Multi-threaded**: `info threads` → `thread N` → `bt` → `set scheduler-locking on`
3. **Assembly Level**: `set disassembly-flavor intel` → `layout asm` → `stepi`
4. **Memory Debugging**: `x/10i function` → `x/10x address` → `info registers`

### Build System Workflows
1. **Standard Build**: `./build.sh` → HTML files in `html/`
2. **Custom Directories**: `export HTML=/path` → `./build.sh`
3. **CI/CD Integration**: Use examples in [USAGE_EXAMPLES.md](USAGE_EXAMPLES.md)

## File Structure

```
/workspace/
├── API_DOCUMENTATION.md          # Main API documentation
├── BUILD_SYSTEM_REFERENCE.md     # Build system technical reference
├── GDB_COMMANDS_REFERENCE.md     # GDB commands reference
├── USAGE_EXAMPLES.md             # Practical usage examples
├── COMPREHENSIVE_INDEX.md        # This index file
├── build.sh                      # Build script
├── utils/
│   └── build.go                  # Go build program
├── src/                          # Source markdown files
│   ├── index.md                  # Chinese index
│   ├── show-version.md           # GDB version tip
│   ├── break-on-address.md       # Breakpoint tip
│   └── ...                       # 100+ more tips
└── html/                         # Generated HTML files
    ├── index.html
    ├── show-version.html
    └── ...
```

## Dependencies

### Required Tools
- **Go**: Version 1.11+ (for build system)
- **md2min**: Markdown to HTML converter
- **Bash**: For build script execution

### Installation
```bash
# Install Go
# Download from https://golang.org/dl/

# Install md2min
go get github.com/fairlyblank/md2min

# Verify installation
go version
md2min --help
```

## Examples by Use Case

### Learning GDB
1. Start with [GDB_COMMANDS_REFERENCE.md](GDB_COMMANDS_REFERENCE.md)
2. Follow examples in [USAGE_EXAMPLES.md](USAGE_EXAMPLES.md)
3. Practice with the provided code examples

### Building Documentation
1. Study [BUILD_SYSTEM_REFERENCE.md](BUILD_SYSTEM_REFERENCE.md)
2. Run `./build.sh` to generate HTML
3. Customize build process as needed

### Contributing New Tips
1. Read existing tips in `src/` directory
2. Follow the established format
3. Update `src/index.md` with new tip
4. Test with `./build.sh`

### Integration Development
1. Review [USAGE_EXAMPLES.md](USAGE_EXAMPLES.md#integration-examples)
2. Use Docker and CI/CD examples
3. Customize for your environment

## Troubleshooting

### Common Issues
1. **Build Errors**: Check dependencies and permissions
2. **GDB Issues**: Verify debug symbols and compilation flags
3. **Documentation**: Ensure proper markdown format

### Getting Help
- **Build System**: See [BUILD_SYSTEM_REFERENCE.md](BUILD_SYSTEM_REFERENCE.md#troubleshooting)
- **GDB Commands**: Use `help` command in GDB
- **Examples**: Check [USAGE_EXAMPLES.md](USAGE_EXAMPLES.md#troubleshooting-examples)

## License and Credits

- **Project**: 100 GDB Tips
- **License**: GNU Free Documentation License
- **Website**: http://www.hellogcc.org
- **Contributors**: See individual tip files

## Maintenance

### Regular Tasks
1. **Update Dependencies**: Keep Go and md2min current
2. **Test Build**: Run `./build.sh` regularly
3. **Review Documentation**: Keep examples current

### Adding New Features
1. **Document APIs**: Update all relevant documentation
2. **Provide Examples**: Add usage examples
3. **Test Integration**: Verify with build system

---

*This comprehensive index provides access to all documentation for the 100 GDB Tips project. For specific information, refer to the individual documentation files listed above.*