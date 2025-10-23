# chrono-flow

An engineering engine for managing complex time-series data flow, integrating Kafka streams, sensor mapping, and dynamic message routing.

`chrono-flow` is a high-performance Rust-based engine designed to process, route, and manage complex time-series data originating from various sources. It provides a robust infrastructure for handling high-throughput data streams typical in IoT and sensor systems, integrating Kafka messaging with sophisticated transformation logic and dynamic routing capabilities.

## Features

*   **Time-Series Data Management:** Core functionality for materializing and scanning complex time-series data efficiently.
*   **Kafka Stream Integration:** Native integration for processing real-time data flows using Kafka messaging.
*   **Sensor Mapping:** Systems to map raw sensor inputs into standardized data structures.
*   **Dynamic Message Routing:** Advanced system for dynamically routing messages based on criteria.
*   **API and Networking:** Robust networking layers implemented through interfaces like WebSocket (terminal WS) and proprietary proxy handlers for interaction.
*   **Data Persistence:** Methods for persisting time-series and epoch data.
*   **Modular Core:** A structured engine built around core transformation logic and configuration settings.

## Technology Stack

*   **Language:** Rust
*   **Core Framework:** Designed for high-performance data flow and concurrency.
*   **Messaging:** Kafka Streams integration.
*   **Persistence:** Local database features for storing epoch data (e.g., Cookie Jar pattern).

## Setup and Installation

This project is written in Rust. Setup requires having the Rust toolchain installed.

### Prerequisites

Ensure you have Rust and Cargo installed:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Building the Project

Navigate to the root directory of the repository and build the project using Cargo:

```bash
cargo build --release
```

The compiled binary will be located in `target/release/chrono-flow`.

### Running the Engine

The `src/rust_main.rs` file acts as the entry point for the core application. Run the engine via:

```bash
./target/release/chrono-flow
```

**(Note: Specific operational setup, including Kafka configurations, API keys, and sensor mapping initialization, are governed by the configuration files located in the root and setting parameters in `src/app_settings.rs`.)**

## Project Structure

The engine architecture is organized into core, data management, networking, and testing layers:

*   `src/core/`: Contains the main transformation logic, models, and time-series scans.
*   `src/db/`: Handles data persistence layers, including the cookie jar pattern for data snapshots (e.g., `epoch_data.rs`).
*   `src/network/`: Manages communication protocols (e.g., Kafka interaction, WebSocket connections, proxy handlers).
*   `src/api/`: Implements the logic for dynamic message routing.
*   `src/utils/`: Provides utility functions for sensor mapping, authentication error handling, and synchronization primitives.
*   `src/tests/`: Contains integration and unit tests, including testing for cron jobs, SSE parsing, and Slack message conversion logic.
*   `mcp_config.rs` / `src/app_settings.rs`: Configuration and runtime settings management.
*   `src/engine.rs`: The main execution flow orchestrator.
*   `sct_codelist_tool.rs` / `sct_completions.rs`: Tools related to specific system codes/identifiers.