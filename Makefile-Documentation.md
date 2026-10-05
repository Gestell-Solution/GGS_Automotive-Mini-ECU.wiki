
# 🔨 Makefile Documentation

**Embedded Build System**

_Developed by Gestell Company - Professional Embedded Solutions_

<br/>

![Status](https://img.shields.io/badge/Status-Draft-red) ![Category](https://img.shields.io/badge/Category-Embedded-blue) ![Version](https://img.shields.io/badge/Version-0.1-lightgrey) ![License](https://img.shields.io/badge/License-Gestell-orange) ![Type](https://img.shields.io/badge/Type-Build%20System-brightgreen)

</div>

---

<div align="center">

![Type](https://img.shields.io/badge/Type-Automation-blue)
![Status](https://img.shields.io/badge/Status-Standard-green)

**AVR Firmware Build, Test, Coverage & Static Analysis**

</div>

---

## 📋 Overview

This document provides a comprehensive guide to the professional build system (`Makefile`) implemented for the **Embedded Team** of the Gestell Automotive Mini-ECU project.

The `Makefile` is located at `Embedded/Makefile` and automates the entire embedded development lifecycle — from compilation and flashing to unit testing, coverage reporting, and MISRA-C static analysis.

> **Key Feature:** You do **not** need to manually list source files. The Makefile dynamically discovers all `.c` files and header directories in the source tree, eliminating the need for manual updates when adding new modules.

---

## 🏗️ Build System Architecture

```mermaid
graph TD
    MK[Embedded/Makefile] --> BD[Firmware Build]
    MK --> TD[Unit Test Build]
    MK --> SA[Static Analysis]

    BD --> SRCS["shell find Firmware/Src -name '*.c'"]
    BD --> INCS["shell find Firmware/Src -type d"]
    SRCS --> AVRCC[avr-gcc Cross Compiler]
    INCS --> AVRCC
    AVRCC --> ELF[.elf Binary]
    ELF --> HEX[.hex Flash Image]
    ELF --> LSS[.lss Disassembly]

    TD --> TESTS["shell find Firmware/Test -name 'test_*.c'"]
    TESTS --> HOSTCC[Host gcc-13 Compiler]
    HOSTCC --> BIN[Test Binary]
    BIN --> RUN[Execute Tests]
    RUN --> GCOV[gcov Coverage Data]
    GCOV --> HTML[HTML Coverage Report]

    SA --> CPP[cppcheck + misra.json]
    CPP --> RPT[misra_report.txt]
```

---

## 📁 Directory Structure Context

The build system expects the following relative paths within the `Embedded/` directory:

| Path                         | Description                                                    |
| :--------------------------- | :------------------------------------------------------------- |
| `Firmware/Src/`              | Root of all production C code (MCAL, HAL, OS, App, main.c)    |
| `Firmware/Test/`             | Root of all unit tests (Unity framework, mocks, test cases)    |
| `Firmware/Tools&Scripts/`    | Auxiliary tools (e.g., `misra.json` for cppcheck rules)       |
| `Firmware/Src/build/`        | Generated firmware artifacts (`.elf`, `.hex`, `.map`, `.lss`) |
| `Firmware/Test/build/`       | Generated test binaries and HTML coverage reports              |

---

## 🔧 Toolchain Requirements

All tools listed below are **pre-installed** in the provided Docker container. If running locally, ensure the following are available on your system:

| Tool                        | Purpose                                                      |
| :-------------------------- | :----------------------------------------------------------- |
| `make`                      | Build automation orchestrator                                |
| `avr-gcc` / `avr-libc`      | Cross-compiling C code for the ATmega128 MCU                 |
| `avrdude`                   | Flashing the `.hex` file to the physical microcontroller     |
| `gcc-13`                    | Host compiler for building and running Unity Unit Tests      |
| `cppcheck`                  | MISRA-C static code analysis                                 |
| `gcov-13` / `lcov` / `genhtml` | Code coverage tracking and HTML report generation         |

---

## 🎯 Make Targets

Run all targets from inside the `Embedded/` directory using `make <target>`.

### 1. Firmware Build Targets

| Target       | Description                                                                                                          |
| :----------- | :------------------------------------------------------------------------------------------------------------------- |
| `make all`   | Default target. Alias for `make build`. Compiles the entire firmware.                                                |
| `make build` | Compiles all source files → links into `.elf` → generates `.hex` (flash image) and `.lss` (disassembly).            |
| `make flash` | Uploads the compiled `.hex` to the ATmega128 via `avrdude`. Override with `PORT` and `PROGRAMMER` as needed.        |
| `make size`  | Prints a detailed Flash / EEPROM / RAM memory usage report for the compiled firmware.                                |

---

### 2. Testing & Quality Targets

| Target          | Description                                                                                                                           |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------ |
| `make test`     | Discovers all `test_*.c` files, resolves their production dependencies, compiles with Host GCC, and executes all tests.               |
| `make coverage` | Runs `make test`, collects `gcov` data, and generates a visual HTML report using `lcov` + `genhtml` at `Firmware/Test/build/coverage/html/index.html`. |
| `make misra`    | Runs MISRA-C static analysis on the production codebase using `cppcheck`. Saves the report to `Firmware/Src/build/misra_report.txt`.  |

---

### 3. Clean Targets

| Target             | Description                                                                      |
| :----------------- | :------------------------------------------------------------------------------- |
| `make clean`       | Deletes **all** generated build artifacts (both firmware and test builds).       |
| `make clean-build` | Deletes only the firmware build artifacts (`Firmware/Src/build/`).               |
| `make clean-test`  | Deletes only the test build artifacts and coverage reports (`Firmware/Test/build/`). |

---

### 4. Helper Targets

| Target       | Description                                                    |
| :----------- | :------------------------------------------------------------- |
| `make help`  | Prints an interactive cheat sheet of all available targets.   |

---

## ⚙️ Advanced Configuration

### 1. Auto-Discovery Mechanism

Instead of modifying the Makefile every time you add a new `.c` file or module folder, the Makefile uses shell commands to find them automatically:

```makefile
SRCS     := $(shell find $(SRC_DIR) -name '*.c')
INC_DIRS := $(shell find $(SRC_DIR) -type d)
```

Every directory under `Firmware/Src/` is automatically added as an include path (`-I`), so there is **no need to update header search paths manually**.

---

### 2. Unit Test Smart Resolution

When running `make test`, the Makefile parses each test file name (e.g., `test_Dio.c`), strips the `test_` prefix, and recursively searches `Firmware/Src/` to find the matching production file (`Dio.c` or `Dio_Program.c`). This ensures tests are always compiled against the correct source.

---

### 3. Incremental Builds

The Makefile automatically generates `.d` dependency files during compilation:

```makefile
-include $(DEPS)
```

This ensures that if you modify a `.h` header file, **only** the `.c` files that include it will be recompiled, saving significant build time during development.

---

### 4. Verbose Mode

By default, the Makefile suppresses long compiler commands and prints beautifully formatted, color-coded output (e.g., `[CC] main.c`). To see the exact GCC commands for debugging:

```bash
make build V=1
make test V=1
```

---

### 5. Flash Customization

The `flash` target defaults to Arduino as the programmer and `/dev/ttyUSB0` as the port. Override these inline:

```bash
make flash PORT=/dev/ttyUSB1 PROGRAMMER=usbasp
make flash PORT=COM3 PROGRAMMER=avrispmkII
```

---

## 📂 Output Artifacts Locations

After running the respective commands, find your generated files here:

| Artifact              | Path                                                        |
| :-------------------- | :---------------------------------------------------------- |
| **Flash Image**       | `Firmware/Src/build/bin/Gestell_Automotive_Mini_ECU.hex`   |
| **Disassembly**       | `Firmware/Src/build/bin/Gestell_Automotive_Mini_ECU.lss`   |
| **Coverage Report**   | `Firmware/Test/build/coverage/html/index.html`             |
| **MISRA Report**      | `Firmware/Src/build/misra_report.txt`                      |

---

<div align="center">

**Built with ❤️ by Gestell Team**

_Empowering the next generation of embedded systems engineers_

**Copyright © 2026 Gestell Co - All Rights Reserved**

</div>

