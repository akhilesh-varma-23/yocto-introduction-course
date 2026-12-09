# Cross-Compiled C Application and Shared Library

## 1. Project Overview

This project demonstrates cross-compilation of a C application and a shared library for the AArch64 Linux target architecture using the Bootlin AArch64 toolchain.

The application calls a function implemented inside a shared library (`libmessage.so`).

## 2. Project Structure

```text
assignment_1/
├── Makefile
├── main.c
├── message.c
├── message.h
├── hello
├── libmessage.so
├── main.o
├── message.o
├── build.log
└── notes.md
```

## 3. Toolchain Configuration

### Set the cross-compiler

```bash
export CROSS_COMPILE=aarch64-linux-
```

### Add the toolchain to PATH

```bash
export PATH=$HOME/workspace/toolchain/aarch64--glibc--stable-2024.05-1/bin:$PATH
```

### Verify the compiler

```bash
${CROSS_COMPILE}gcc --version
```

The compiler used is `aarch64-linux-gcc` (GCC 13.3.0).

## 4. Source Code Description

- `main.c` – Calls `print_message()` from the shared library.
- `message.c` – Implements `print_message()` and prints `Hello from a shared library!`.
- `message.h` – Contains the function declaration.
- `Makefile` – Automates compilation and linking.

## 5. Build Instructions

### Navigate to the project directory

```bash
cd ~/workspace/iomico_embedded_linux_yocto/assignment_1
```

### Clean previous build files

```bash
make clean
```

### Compile the application and shared library

```bash
make all
```

### Generated artifacts

- `main.o` – Main application object file.
- `message.o` – Position-independent object file.
- `libmessage.so` – Shared library.
- `hello` – AArch64 executable.

## 6. Build Log Generation

The following commands generate `build.log` with the compiler version, clean operation, build commands, and exit status.

```bash
export CROSS_COMPILE=aarch64-linux-
export PATH=$HOME/workspace/toolchain/aarch64--glibc--stable-2024.05-1/bin:$PATH

{
    echo "Cross Compilation Build Log"
    echo "CROSS_COMPILE=$CROSS_COMPILE"
    ${CROSS_COMPILE}gcc --version
    make clean
    make
} 2>&1 | tee build.log

build_status=${PIPESTATUS[0]}
echo "Build exit status: $build_status" | tee -a build.log
```

Expected result:

```text
Build exit status: 0
```

## 7. Binary Architecture Verification

### Check the executable and shared library

```bash
file hello libmessage.so
```

Expected architecture:

```text
ELF 64-bit LSB pie executable, ARM aarch64
ELF 64-bit LSB shared object, ARM aarch64
```

This confirms that both files were compiled for AArch64.

## 8. Dynamic Linking Verification

### Inspect dynamic dependencies

```bash
aarch64-linux-readelf -d hello
```

Expected important entries:

```text
NEEDED   Shared library: [libmessage.so]
NEEDED   Shared library: [libc.so.6]
RUNPATH  Library runpath: [$ORIGIN]
```

`NEEDED` identifies the shared libraries required by the executable.

`RUNPATH` specifies the runtime library search path. `$ORIGIN` refers to the directory containing the executable.

### Verify function symbols

Check the executable:

```bash
aarch64-linux-readelf -Ws hello | grep print_message
```

Expected:

```text
GLOBAL DEFAULT UND print_message
```

`UND` means the function is undefined in the executable and must be resolved from a shared library.

Check the shared library:

```bash
aarch64-linux-readelf -Ws libmessage.so | grep print_message
```

Expected:

```text
GLOBAL DEFAULT <section-index> print_message
```

This confirms that `print_message()` is defined and exported by the shared library.

## 9. Runtime Execution

Attempting to execute the AArch64 binary directly on the x86-64 WSL host:

```bash
./hello
```

produces:

```text
cannot execute binary file: Exec format error
```

This is expected because the host architecture is x86-64 while the generated executable targets AArch64.

Execution on an AArch64 Linux target, such as Raspberry Pi 4, is optional.

## 10. Useful Make Commands

Clean generated files:

```bash
make clean
```

Build everything:

```bash
make all
```

Build the default target:

```bash
make
```

Inspect the generated files:

```bash
ls -lh
```

## 11. Conclusion

Successfully cross-compiled a C application and shared library for AArch64 Linux using the Bootlin cross-compilation toolchain.

Verified the ELF architecture, dynamic dependencies, runtime library search path, and exported function symbols using `file` and `readelf`.
