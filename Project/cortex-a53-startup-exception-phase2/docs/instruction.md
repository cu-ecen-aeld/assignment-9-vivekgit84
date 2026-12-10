# Cortex-A53 Bare Metal Learning Project

## Phase 1 - Startup and Exception Framework

---

# Objective

Create the smallest working Cortex-A53 bare-metal application that:

- Boots from `_start`
- Initializes stack
- Installs `VBAR_EL1`
- Enters `main()`
- Builds successfully into `kernel.elf`

No GIC.

No interrupts.

No timer.

No UART.

This phase establishes the foundation for all later interrupt work.

---

# Development Environment

## OS

```text
Windows 11
```

## IDE

```text
VS Code
```

## Compiler

```text
Arm GNU Toolchain

aarch64-none-elf-gcc
aarch64-none-elf-g++
```

Installed:

```text
arm-gnu-toolchain-16.2.rel1
```

## Build System

```text
CMake
Ninja
```

Verify:

```powershell
aarch64-none-elf-gcc --version
cmake --version
ninja --version
```

---

# Project Structure

```text
cortex-a53-phase1/

├── CMakeLists.txt
├── toolchain-aarch64.cmake
├── main.cpp

├── startup/
│   ├── startup.S
│   ├── vectors.S
│   ├── exception_entry.S
│   └── linker.ld

├── arch/
│   ├── exception_frame.hpp
│   ├── exception_manager.hpp
│   ├── exception_manager.cpp
│   └── exception_handlers.cpp

└── docs/
    └── PHASE1_BUILD_GUIDE.md
```

---

# Toolchain File

File:

```text
toolchain-aarch64.cmake
```

```cmake
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR aarch64)

set(CMAKE_C_COMPILER
    "C:/Program Files/Arm/GNU Toolchain mingw-w64-x86_64-aarch64-none-elf/16.2 rel1/bin/aarch64-none-elf-gcc.exe")

set(CMAKE_CXX_COMPILER
    "C:/Program Files/Arm/GNU Toolchain mingw-w64-x86_64-aarch64-none-elf/16.2 rel1/bin/aarch64-none-elf-g++.exe")

set(CMAKE_ASM_COMPILER
    "C:/Program Files/Arm/GNU Toolchain mingw-w64-x86_64-aarch64-none-elf/16.2 rel1/bin/aarch64-none-elf-gcc.exe")

set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)
```

---

# Build File

File:

```text
CMakeLists.txt
```

Important Points:

```cmake
cmake_minimum_required(VERSION 3.20)

project(
    CortexA53Phase1
    LANGUAGES C CXX ASM
)

set(CMAKE_EXECUTABLE_SUFFIX ".elf")

enable_language(ASM)
```

Add executable:

```cmake
add_executable(
    kernel

    main.cpp

    startup/startup.S
    startup/vectors.S
    startup/exception_entry.S

    arch/exception_manager.cpp
    arch/exception_handlers.cpp
)
```

Link options:

```cmake
target_link_options(
    kernel
    PRIVATE

        -nostdlib
        -nostartfiles

        -T${CMAKE_SOURCE_DIR}/startup/linker.ld
)
```

Why?

```text
Avoid CRT startup code.
Use our startup.S instead.
```

---

# Main Flow

```text
RESET
  |
  v

_start

  |
  v

Setup Stack

  |
  v

Install VBAR_EL1

  |
  v

main()

  |
  v

wfi loop
```

---

# startup.S

Responsibilities:

```text
Initialize SP
Install VBAR_EL1
Branch to main
```

---

# vectors.S

Phase-1 Simplification:

```text
Only Current EL IRQ vector used.

Everything else loops forever.
```

Purpose:

```text
Learn vector table structure.
```

---

# exception_entry.S

Phase-1:

```text
IRQ stub only

No context save
No dispatch
No GIC
```

Example:

```asm
IrqCurrentEL_SPX:
    b .
```

---

# main.cpp

```cpp
extern "C"
int main()
{
    while (true)
    {
        asm volatile("wfi");
    }

    return 0;
}
```

Purpose:

```text
Provide target for startup.S

bl main
```

---

# Linker Script

File:

```text
startup/linker.ld
```

Provides:

```text
Memory layout
Entry point
Stack symbol
```

Important symbol:

```ld
__stack_top
```

Used by:

```asm
ldr x0, =__stack_top
mov sp, x0
```

---

# Configure Project

From project root:

```powershell
cmake -S . -B build -G Ninja -DCMAKE_TOOLCHAIN_FILE="toolchain-aarch64.cmake"
```

Expected:

```text
Configuring done
Generating done
```

---

# Build Project

```powershell
cmake --build build
```

Expected:

```text
[7/7] Linking CXX executable kernel.elf
```

# Clean
cmake --build build --target clean

# Full clean
Remove-Item -Recurse -Force build

---

# Verify ELF

Size:

```powershell
aarch64-none-elf-size build\kernel.elf
```

Symbols:

```powershell
aarch64-none-elf-nm build\kernel.elf
```

Expected symbols:

```text
_start
main
vectors
IrqCurrentEL_SPX
```

---

# Expected Warning

```text
kernel.elf has a LOAD segment with RWX permissions
```

Status:

```text
WARNING ONLY
```

Acceptable for Phase‑1.

Will be fixed later when MMU and memory attributes are introduced.

---

# Phase-1 Success Criteria

Successful build produces:

```text
build/

├── kernel.elf
├── build.ninja
├── CMakeCache.txt
```

and:

```text
✅ startup.S works

✅ vectors.S works

✅ linker.ld works

✅ VBAR_EL1 setup exists

✅ kernel.elf generated
```

---

# Next Phase

Phase‑2 introduces:

```text
GIC Register Layer
        ↓
Distributor
        ↓
CPU Interface
        ↓
GIC Driver
        ↓
ExceptionManager Integration
        ↓
Timer PPI
```

Goal:

```text
Timer
   ↓
GIC
   ↓
IRQ
   ↓
VBAR_EL1
   ↓
IRQ Handler
```