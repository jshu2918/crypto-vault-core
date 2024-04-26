# crypto-vault-core

Framework for managing hardware security modules, cryptographic operations, and system module communication across embedded platforms.

This repository provides the core components for developing embedded security systems, focusing on direct interaction with hardware security modules (HSMs), mathematical computation, and communication protocols within constrained environments.

## Features

*   **Hardware Security Module (HSM) Management:** Provides interfaces for interacting with and managing embedded hardware security elements.
*   **Cryptographic Operations:** Implements core functions necessary for cryptographic processes, including demonstrations and physical operations.
*   **System Communication:** Facilitates module communication across embedded platforms via dedicated system and IO functions.
*   **Mathematical Acceleration:** Includes modules for advanced mathematical operations and comparisons required for algorithm implementation.
*   **Platform Abstraction:** Features abstraction layer for system configuration, defining logic, and reading/writing settings.

## Structure

The core repository contains C source files and headers organized into logical modules:

*   **Source Files (`src/`):** Contain the implemented logic for all core functions, including driver APIs, mathematical operations, data handling, and security demonstrations (e.g., `src/tpm_example.c`, `src/encrypt0_demo.c`, `src/math_operations.c`).
*   **Configuration and System Interfaces:** Files handling settings, definitions, and low-level system access (e.g., `src/settings.c`, `src/csr.h`, `src/tgmath.h`).
*   **Data Management:** Files for interacting with persistent or internal data structures (`json_data.*`).

## Installation and Setup

This framework is primarily a C-based software library intended for embedded systems.

**Prerequisites:**

*   A standard C compiler (e.g., GCC).
*   An environment capable of compiling low-level hardware-specific code.

**Setup:**

1.  **Cloning the repository:**
    ```bash
    git clone https://github.com/jshu2918/crypto-vault-core.git
    cd crypto-vault-core
    ```

2.  **Compilation:** Compile the core C source files using a toolchain setup appropriate for your target embedded platform. All module dependencies must be compiled together to ensure correct linking of the hardware communication layers and mathematical functions.

    *Instructions for compilation depend on your specific embedded build system (e.g., Makefile, CMake configuration).*

## Usage

The functionalities in `crypto-vault-core` are intended to be integrated into larger embedded projects that manage hardware interactions and cryptographic services:

1.  **Hardware Interaction:** Utilize the modules (e.g., based on `src/pqc_mssim_e2e.c` or specific driver files like `src/wmbus_apator_drivers.c`) to read or write commands and states from physical hardware modules (e.g., TPM, specialized I/O systems).
2.  **Cryptographic Flow:** Implement full cryptographic routines by leveraging the mathematical and system function modules (`src/math_operations.c`, `src/string_compare.c`) to handle key/data processing.
3.  **System Configuration:** Use the settings and control definitions to manage operating parameters and system capabilities.

*Note: Detailed examples and specific setup instructions for integrating this core framework require application-specific implementation and reference to the architecture documentation.**