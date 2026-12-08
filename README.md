# MCP vs UTCP: Eliminating Middleware or Relocating Complexity?

An AI-assisted, reproducible comparative study using synthetic workloads. This repository is a work in progress; no performance or security results have yet been measured.

## Research questions
1. Does direct tool invocation reduce infrastructure and integration overhead?
2. Where do authentication, authorization, validation, sanitization and audit responsibilities reside?
3. When is a server-mediated, direct, or hybrid architecture appropriate?

## Study design
Compare an MCP server-mediated HTTP API integration with a UTCP client invoking the same mock HTTP API. Use identical datasets, least-privilege credentials, allowed operations, response filtering and security requirements. Record SDK versions, environment, transport, connection reuse, warm-up, concurrency, raw timings, errors and resource usage. Separate protocol overhead from policy implementation costs. No LLM inference in the primary timing loop.

## Architecture
```mermaid
flowchart LR
  A[Tool caller] --> B[MCP client]
  B --> C[MCP server: policy and adapter]
  C --> D[Mock REST API]
  E[Tool caller] --> F[UTCP client: manual and policy]
  F --> D
```

## Comparison framework
| Dimension | MCP deployment | UTCP deployment |
|---|---|---|
| Tool contract | Server advertises tools | Manual describes tool calls |
| Invocation | Client calls MCP server | Client invokes native endpoint |
| Credentials | Typically held by server for backend access | Typically injected by execution runtime |
| Policy | Server, gateway or backend | Runtime, gateway or backend |
| Sanitization | Explicit implementation | Explicit implementation |
| Latency and resource use | To be measured | To be measured |

Neither protocol automatically guarantees application-level security. Results will be specific to the chosen implementations and deployment topology.

## References
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Universal Tool Calling Protocol](https://utcp.io/)

## Status
Research design initialized. Implementation, measurements and publication are pending. Synthetic inputs will be clearly distinguished from measured outputs. No company data or real credentials will be used.
