# Reference architectures

These diagrams describe proposed deployments, not mandatory protocol topologies.

## MCP: server-mediated

```mermaid
flowchart LR
 A[Agent runtime] --> B[MCP client]
 B --> C[MCP server]
 C --> D[Native REST API]
 S[Secret store] --> C
 C --> E[Audit sink]
```

The server implements tool-specific validation, authorization, backend credential injection and output projection.

## UTCP: direct invocation

```mermaid
flowchart LR
 A[Agent runtime] --> B[UTCP client]
 M[Curated tool manual] --> B
 B --> P[Runtime policy and filtering]
 P --> D[Native REST API]
 S[Secret store] --> P
 P --> E[Audit sink]
```

The runtime implements equivalent policies. Tool discovery and tool visibility are not authorization boundaries.

## Hybrid

```mermaid
flowchart LR
 A[Agent] --> P[Policy router]
 P --> M[MCP client and server]
 P --> U[UTCP client and policy]
 M --> S[Sensitive API]
 U --> R[Scoped native API]
```

## Trust boundaries

The model receives approved tool definitions and filtered results, not backend secrets. The execution environment holds narrowly scoped synthetic credentials. Both paths must enforce endpoint allowlists, parameter validation, resource-level access checks and output projection. Test denied operations as well as successful operations. Network placement and process boundaries are deployment choices, not universal protocol requirements.
