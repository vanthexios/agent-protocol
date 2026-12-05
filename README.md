> **Upstream Attribution:** Vanthex English Edition of [openJiuwen-ai/agent-protocol](https://github.com/openJiuwen-ai/agent-protocol), originally developed by its upstream authors and distributed under the **Apache-2.0** license. All original `LICENSE`, `NOTICE`, and copyright notices are preserved intact.

<p align="center">
  <a href="https://vanthex.io">
    <img src="./assets/vanthex-logo.png" alt="Vanthex Logo" width="220" />
  </a>
</p>

<h1 align="center">Agent Protocol — Vanthex English Edition</h1>

<p align="center">
  C++ SDKs and registry services for Model Context Protocol (MCP) and Agent-to-Agent (A2A) communication.<br />
  <strong>Maintained English Distribution by <a href="https://vanthex.io">Vanthex Labs, Inc.</a></strong>
</p>

<p align="center">
  <a href="https://vanthex.io"><img src="https://img.shields.io/badge/Website-vanthex.io-111111?style=flat-square" alt="Website" /></a>
  <a href="https://vanthex.io/docs/"><img src="https://img.shields.io/badge/Docs-vanthex.io%2Fdocs-111111?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/vanthexios"><img src="https://img.shields.io/badge/GitHub-vanthexios-181717?style=flat-square&logo=github" alt="GitHub" /></a>
  <a href="https://x.com/vanthex"><img src="https://img.shields.io/badge/X-@vanthex-000000?style=flat-square&logo=x" alt="X" /></a>
  <a href="https://www.linkedin.com/company/vanthex/"><img src="https://img.shields.io/badge/LinkedIn-Vanthex-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-2563EB?style=flat-square" alt="License" /></a>
</p>

---

## Overview

Agent Protocol delivers high-performance interoperability components for distributed agent ecosystems, including native C++ client/server SDKs for MCP and A2A along with an agent discovery registry and web UI.

## Key Capabilities

- **MCP C++ SDK (`MCP/cpp-sdk/`)**: Native C++ client and server implementation of Model Context Protocol.
- **A2A C++ SDK (`A2A/cpp-sdk/`)**: Native C++ Agent-to-Agent protocol library and examples.
- **Agent Registry (`AgentRegistry/`)**: Service discovery registry with Python client and web UI.
- **Cross-Language Interop**: Enables low-latency C++ services to communicate cleanly with Python/TS agents.

## Quick Start

### Clone Repository

```bash
git clone https://github.com/vanthexios/agent-protocol.git
cd agent-protocol
```

### Installation & Setup

Inspect build instructions inside each sub-module:

- `MCP/cpp-sdk/` — CMake build for the MCP C++ SDK
- `A2A/cpp-sdk/` — CMake build for the A2A C++ SDK
- `AgentRegistry/` — Python registry service and web interface

### Basic Usage

Navigate into the target protocol directory (`MCP/cpp-sdk`, `A2A/cpp-sdk`, or `AgentRegistry`) and follow its module build/run configuration.

## License

Distributed under the **Apache-2.0** license. See [`LICENSE`](./LICENSE) and `Third_Party_Open_Source_Software_Notice.txt` for full legal terms and preserved original copyright notices.

---

## Vanthex Official Links & Support

| Channel | Link |
| --- | --- |
| Website | [https://vanthex.io](https://vanthex.io) |
| Documentation | [https://vanthex.io/docs/](https://vanthex.io/docs/) |
| GitHub | [https://github.com/vanthexios](https://github.com/vanthexios) |
| X (Twitter) | [https://x.com/vanthex](https://x.com/vanthex) |
| LinkedIn | [https://www.linkedin.com/company/vanthex/](https://www.linkedin.com/company/vanthex/) |
| Community | [https://vanthex.io/community/](https://vanthex.io/community/) |
| System Status | [https://status.vanthex.io/](https://status.vanthex.io/) |
| Contact | [founder@vanthex.io](mailto:founder@vanthex.io) · [support@vanthex.io](mailto:support@vanthex.io) |
