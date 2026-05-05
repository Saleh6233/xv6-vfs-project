# xv6 Project: Minimal FAT16 and `head` Command

## Overview

This project extends the MIT xv6-riscv operating system with two main features:

1. **Minimal FAT16 File System**
   - Adds a new file system type while keeping the existing xv6 file system intact.
   - Supports basic file operations: reading files, listing directories, and optionally creating files.
   - The FAT16 implementation is minimal, focusing on core functionality for experimentation and learning.

2. **Minimal `head` Command**
   - A user-level program (`_head`) that displays the first N lines of a file.
   - Works with both the existing xv6 file system and the new FAT16 file system.
   - Default behavior is to show the first 10 lines of a file.

---

## Getting Started

### Prerequisites
- Ubuntu Linux (or WSL/other Linux environment)
- QEMU for running xv6
- GNU Make and GCC toolchain for RISC-V

### Running xv6
```bash
# Clone the repository
git clone https://github.com/Saleh6233/xv6-vfs-project.git
cd xv6-vfs-project

# Switch to the working branch
git checkout main   # stable branch with merged xv6 code

# Build and run xv6
make qemu