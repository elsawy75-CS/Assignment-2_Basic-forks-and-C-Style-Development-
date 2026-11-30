# Assignment 2: Basic Forks and C Style Development

This repository contains the C programming exercises, Makefile, and theoretical explanations for **Assignment 2 (Lab-5)**, focusing on UNIX process creation using `fork()`, multi-file compilation, dynamic library inspection, and build automation.

## Description

The project demonstrates fundamental systems programming concepts in C on a Linux environment:
1. **Process Creation (`process_creation.c`)**: Uses the `fork()` system call to duplicate a parent process into a child process and prints their respective Process IDs (`PID`).
2. **Multi-File Linking (`file1.c` & `file2.c`)**: Demonstrates how the compiler and linker resolve function declarations and definitions across separate source files.
3. **Dynamic Linking & Loading (`simple_program.c`)**: Explores shared library dependencies (such as `libc.so.6`) using `ldd` and how the OS loader executes binaries.
4. **Build Automation (`Makefile`)**: Automates compiling, running, and cleaning all executable targets.

## Project Structure

```text
.
├── process_creation.c   # Demonstrates fork() system call
├── file1.c              # Contains the hello() function definition
├── file2.c              # Contains main() and calls hello()
├── simple_program.c     # Basic C program used to inspect shared libraries
├── Makefile             # Automates building, running, and cleaning executables
├── answers.txt          # Detailed explanations of the exercises, Linker, and Loader
├── README.md            # Project documentation
└── LICENSE              # Open-source MIT License
```

## Getting Started

### Prerequisites

To compile and run these programs on a Linux system (e.g., Ubuntu), ensure you have `gcc` and `make` installed:

```bash
sudo apt update
sudo apt install build-essential
```

### Installation & Compilation

1. Clone this repository to your local machine:
   ```bash
   https://github.com/elsawy75-CS/Assignment-2_Basic-forks-and-C-Style-Development-.git
   ```

2. Compile all programs using the provided `Makefile`:
   ```bash
   make
   ```

## Usage

You can run all compiled programs at once using the `Makefile`:

```bash
make run
```

Or run each executable individually:

```bash
./process_creation
./output_program
./simple_program
```

To inspect the shared libraries required by `simple_program`:

```bash
ldd simple_program
```

To remove all compiled binary files and clean the directory:

```bash
make clean
```

## Roadmap

- [x] Implement `fork()` process creation example.
- [x] Implement multi-file C program and link object files.
- [x] Inspect runtime shared libraries using `ldd`.
- [x] Create a working `Makefile` for automated builds.
- [x] Document explanations for code examples, Linker, and Loader.

## Contributing

This project is an academic assignment submission. Suggestions or improvements regarding C coding standards and Makefile optimizations are welcome via issues or pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE]([LICENSE](https://github.com/elsawy75-CS/Assignment-2_Basic-forks-and-C-Style-Development-/blob/main/_License.md)) file for details.
