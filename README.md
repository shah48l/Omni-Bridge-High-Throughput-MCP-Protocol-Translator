# Omni-Bridge: High-Throughput MCP Protocol Translator

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/release/python-3110/)
[![Strict Type Checking: mypy](https://img.shields.io/badge/type--checking-mypy--strict-green.svg)](https://mypy.readthedocs.io/en/stable/getting_started.html)

**Omni-Bridge** is an asynchronous protocol translator that bridges cloud-based AI agents to local system tools using the **Model Context Protocol (MCP)**. 

Designed for **inference economics** and **zero-trust execution**, Omni-Bridge moves beyond simple automation scripts to provide a production-grade gateway for autonomous agents. It handles the "Secure Cloud-to-Local Gap" by strictly isolating tool execution within transient, resource-constrained environments.

---

## 🏗 System Architecture

Omni-Bridge acts as a high-performance proxy, managing stateful multiplexing between bi-directional transport layers.



### Core Engineering Pillars:
* **Protocol Integrity:** A from-scratch implementation of **JSON-RPC 2.0**, ensuring zero dependency on high-level abstractions and strict adherence to message framing.
* **Asynchronous Orchestration:** Leverages `asyncio` TaskGroups to manage the lifecycle of parallel agent sessions across **SSE (Ingress)** and **stdio (Egress)**.
* **Execution Isolation:** A pluggable sandboxing layer that programmatically orchestrates **Docker containers** for every tool call, ensuring "burnable" environments for untrusted AI-generated code.

---

## 🚀 Key Features

* **Stateful Multiplexing:** Registry-based tracking to map asynchronous responses back to unique `request_id`s, supporting out-of-order execution.
* **Adaptive Backpressure:** Signal-based rate limiting (Token Bucket) that prevents local system exhaustion by throttling upstream AI clients.
* **Strict Type Safety:** Comprehensive validation layer using **Pydantic v2** to prevent malformed protocol injections.
* **Observability:** Native **OpenTelemetry** integration for distributed tracing of the full execution path: `Prompt -> Bridge -> Sandbox -> Result`.

---

## 🛠 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Python 3.11+ (Strict typing with `mypy`) |
| **Networking** | `FastAPI` (Ingress), `asyncio.Streams` (Egress) |
| **Validation** | `Pydantic v2` |
| **Sandbox** | `Docker SDK` / `gVisor` |
| **Testing** | `Pytest` + `Hypothesis` (Property-based testing) |

---

## 📐 Design Decisions (`DECISIONS.md`)

Senior engineers can find detailed architectural trade-offs in the [DECISIONS.md](./docs/DECISIONS.md) file, including:
1.  **Transport Choice:** Why we prioritized SSE over WebSockets for uni-directional state stability.
2.  **Concurrency Model:** Handling context switching overhead in high-throughput I/O.
3.  **Sandbox Lifecycle:** The rationale behind transient vs. persistent tool environments.

---

## 🚦 Quick Start

### Prerequisites
* Python 3.11+
* Docker Desktop (required for sandboxed execution)

### Installation
```bash
git clone [https://github.com/yourusername/omni-bridge.git](https://github.com/yourusername/omni-bridge.git)
cd omni-bridge
pip install -r requirements.txt
