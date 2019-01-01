# Chronos-Core

A robust framework designed for orchestrating complex system state management, advanced data handling, security policy migration, and sophisticated execution workflows. Chronos-Core acts as a central nervous system for reliable, monitored, and auditable system operations.

## Overview

Chronos-Core is built to provide a structured, centralized mechanism for managing the lifecycle of system states, defining security constraints, and executing coordinated tasks across distributed components. The framework utilizes strong module separation across core, utility, data model, and network layers to ensure modularity, extensibility, and high performance.

## Features

*   **System State Orchestration:** Manages and tracks the comprehensive state of the system using workspace trackers and core state registers.
*   **Policy Migration:** Provides dedicated modules for sophisticated migration strategies for security and operational policies (e.g., `policy_migration.rs`).
*   **Data and Configuration Management:** Facilitates structured data modeling and granular configuration settings for persistent operations.
*   **Execution Workflow Engine:** Core logic for planning, processing, and executing complex workflows.
*   **Security and Auditing Utilities:** Includes components for hash verification (`hmac_verify_bench.rs`), shell checking (`shell_checker.rs`), file searching (`file_search.rs`), and establishing secure environments.
*   **API Interaction:** Comprehensive handling for session management, alerts, and server management via dedicated API modules.
*   **Distributed Communication:** Integration with external systems and internal components via networking primitives, including Kafka production (`kafka_producer.rs`) and token extraction.
*   **Schema and Agent Design:** Includes components for designing data structures (`schema_designer_agent.rs`) and identifying crucial entity types (`id_type.rs`).

## Architecture and Modules

Chronos-Core is structured into interconnected modules to separate concerns and enhance maintainability:

### Core Modules
These modules handle the primary business logic, planning, and existential identity management of the system.
*   `core/`: Contains the core orchestration logic (`execution.rs`, `plan_processing.rs`, `semantic_model_builder.rs`) and fundamental identity structures (`id_type.rs`, `geofence_registry.rs`).
*   `repo_state.rs` & `workspace_state_tracker.rs`: Components dedicated to tracking the dynamic state of the repository and workspaces.

### Utility Modules
Provides essential, highly focused tools for system operations and external interactions.
*   `utils/`: Central hub for non-core logic, including interaction checking (`execv_checker.rs`, `shell_checker.rs`), operational state tracking, process hardening, file discovery, and communication abstractions (`event_mappings.rs`, `conversation.rs`).
*   `db/`: Dedicated functional grouping for sophisticated data manipulation routines, primarily policy migration logic.

### API & Network Modules
Handles all external communication protocols.
*   `api/`: Defines handlers for server interaction, session management (`session_handler.rs`), and alert management.
*   `network/`: Manages external system connections, including token extraction (`token_extractor.rs`), bridge clients, and message queuing (`kafka_producer.rs`).

## Setup and Installation

Chronos-Core is primarily developed using Rust (implied by `Cargo.toml`).

**Prerequisites:**
*   Rust toolchain
*   A modern compiler environment

**Installation:**

1.  Clone the repository:
    ```bash
    git clone https://github.com/rfergy191/Chronos-Core.git
    cd Chronos-Core
    ```

2.  Build the project using Cargo:
    ```bash
    cargo build
    ```

## Testing

The repository includes robust testing mechanisms designed to ensure the stability and correctness of the complex state management and orchestration logic.

*   Unit tests covering mathematical and security functionalities (`symbol_tests.rs`, `hmac_verify_bench.rs`).
*   Storage operations and migration checks (`storage_tests.rs`, `migration_test.rs`).
*   Comprehensive coverage included in dedicated golden test sets (`golden_tests.rs`).
*   Proof-of-concept performance checks (`nproc_test.rs`).