# tpm-ledger

**Core system framework and cryptographic operations for managing hardware root-of-trust, key states, and secure platform configuration data.**

tpm-ledger is a foundational system framework designed to manage the secure interaction between a host platform and its hardware root-of-trust, particularly focusing on Trusted Platform Module (TPM) functionality and secure configuration management. It provides low-level abstraction and cryptographic primitives necessary for ensuring platform integrity, managing key states, and maintaining secure system configuration.

### Features

*   **Hardware Root-of-Trust Management:** Facilitates secure communication and management of hardware security modules (e.g., TPM interfaces).
*   **Secure State and Configuration:** Provides mechanisms for securely storing and managing platform configuration data and key states.
*   **Cryptographic Operations:** Implements essential cryptographic utilities for integrity checking and data sealing.
*   **Platform Monitoring:** Includes components for assessing system health and reporting diagnostic information.
*   **System Context Handling:** Manages diverse system-specific definitions, runtime environments, and localized settings.
*   **Low-Level Data Structures:** Includes optimized structures for mathematical operations and data management (e.g., heap management).
*   **Protocol and External Interface Layer:** Provides bindings and functions for interacting with external systems and tools.

### Setup and Build

This repository consists primarily of C code and configuration files, suggesting it functions as embedded firmware, a driver framework, or a core platform library.

**Prerequisites:**
*   A capable C compiler (e.g., GCC).
*   Platform-specific headers and libraries, especially those related to TPM access.

**Building the Framework:**
Compilation typically involves gathering the source files within the `src/` directory, compiling them with the appropriate hardware/target specifications found in `src/*.h` and configuration files, and linking against necessary system libraries.

*(Detailed Makefile or build instructions for a specific operating environment are defined in the `release.yml` file.)*

### File Structure Overview

The framework components are organized to separate low-level systems interfaces, core cryptography, system monitoring, and specialized applications logic:

*   `src/`: Contains the core C source code modules implementing system logic, cryptographic primitives (e.g., `seal.c`), hardware interactions, and utility functions.
*   `src/runtime_diagnostic.c`, `src/systems_health_signal_monitor.yml`: Implement system operational checks and monitoring.
*   `src/c_platform.c`, `src/hardware/*.c`: Modules responsible for interacting with the core platform and hardware devices (e.g., TPM/psmc).
*   `src/crypto_compat.h`, `src/math_operations.c`: Dedicated files handling cryptographic and numerical algorithms.
*   `src/manifest_link_check.c`, `src/tpm_test_keys.c`: Functions for verifying manifest integrity and managing TPM keys/state attestation.
*   `src/lua_bindings.c`, `src/redismodule.c`, `src/network/curl_bindings.h`: Components linking the core ledger logic to higher-level functional interfaces (e.g., scripting and network interaction).
*   `release.yml`, `workflow.yaml`, `post-release_smoke.yml`: Configuration and Continuous Integration/Deployment pipeline definitions.