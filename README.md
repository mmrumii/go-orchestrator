## Go-Orchestrator: Distributed Task Execution System
A high-performance, distributed task orchestration system built in Golang. This project demonstrates the implementation of a Master-Worker architecture using gRPC for low-latency communication and Concurrency patterns for efficient task execution.

🏗 Architecture Overview

The system consists of two primary components:

The Manager (Control Plane): Acts as the central brain. It maintains a registry of active workers, handles task scheduling via Round-Robin, and monitors worker health via heartbeats.

The Worker (Data Plane): Connects to the Manager, registers its capabilities, and executes shell-based tasks in isolated goroutines with resource constraints.

🚀 Key Features

gRPC Communication: Uses Protocol Buffers for structured, type-safe, and efficient networking.

Service Discovery: Automated worker registration and health-check monitoring.

Concurrency Control: Implementation of worker pools to limit simultaneous task execution.

Graceful Shutdown: Handles SIGINT/SIGTERM to ensure tasks are finalized before nodes exit.

Cloud-Ready: Multi-stage Docker builds and Kubernetes manifests included.

📂 Project Structure

Following the Standard Go Project Layout, this project enforces strict encapsulation:

/api: Protobuf definitions and generated gRPC code.

/cmd: Minimal entry points for the Manager and Worker binaries.

/internal: Private business logic (Scheduler, Executor, Heartbeat logic).

/pkg: Reusable utilities like custom structured logging.

🛠 Tech Stack

Language: Go 1.21+

Communication: gRPC / Protocol Buffers

Observability: Structured Logging (slog)

Containerization: Docker, Docker-Compose

🏃 Getting Started

Prerequisites

Go 1.21 or higher

Protobuf Compiler (protoc)

Docker & Docker-Compose

Local Development

Clone the repository:

Run via Docker Compose: This will spin up 1 Manager and 3 Worker nodes.

Manual Build:

📝 Design Decisions

Why gRPC? Chosen over REST for its bidirectional streaming capabilities, allowing the Manager to push tasks to Workers instantly.

Internal Package Pattern: I used the /internal directory to prevent external projects from importing private orchestration logic, adhering to Go's "Accept interfaces, return structs" philosophy.

Health Monitoring: Implemented a TTL-based registry where workers are marked "Offline" if a heartbeat isn't received within 30 seconds.

🤝 Contact

Masud Rumii - Senior Software Engineer

LinkedIn:

Blog: