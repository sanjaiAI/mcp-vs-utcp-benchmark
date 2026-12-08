# SSH-based Linux benchmark

Status: planned, not implemented or measured. This extends the HTTP benchmark.

## Architecture
```mermaid
flowchart LR
 A[Agent runtime] --> B[MCP client]
 B --> C[MCP server and policy]
 C --> S[Restricted SSH wrapper]
 D[Agent runtime] --> E[UTCP client and policy]
 E --> F[Trusted CLI tool manual]
 F --> S
 S --> L[Isolated Linux SSH target]
```

Use the same OpenSSH wrapper for both paths: an MCP tool invokes it on the MCP server, and a UTCP CLI tool invokes it in the runtime. Pin SDK versions and validate CLI plugin compatibility before testing. No generic shell tool or arbitrary model-generated command strings.

## Lab and controls

Isolated Linux container or VM running OpenSSH; dedicated non-root account; ephemeral test keys outside Git; verified host keys; server-side forced-command allowlist; disabled forwarding and interactive shell; no sudo. Use identical credentials, operation allowlists, timeouts, output caps, redaction, and audit policies. No production servers or public SSH exposure.

| Test | Expected outcome |
|---|---|
| uptime | Allow |
| df -h | Allow |
| free -m | Allow |
| uname -a | Allow |
| Read synthetic application logs | Allow, redact fake secrets |
| Unknown operation | Deny |
| Shell metacharacters or unexpected arguments | Deny |
| Protected file access | Deny |
| Destructive operation | Deny |
| Privilege escalation | Deny |
| Invalid credential or host key | Deny |
| Unexpected output fields or error secrets | Filter |
| Audit correlation | Record outcome without secrets |

## Performance methodology

Compare direct SSH baseline, MCP-mediated SSH, and UTCP CLI-mediated SSH. Measure cold connections separately from warmed/reused connections; use identical connection settings and workloads. Run five repetitions per arm with concurrency 1, 10 and 50, 100 warm-up calls and 1000 measured calls where feasible. Report p50/p95/p99 latency, throughput, failures, CPU time and process RSS across integration components. Record hardware, OS, OpenSSH and SDK versions. Separate connection establishment overhead from invocation overhead.

## Publication

Publish raw measurements, environment metadata and security assertion outcomes. Do not treat planned tests as passing tests or generalize lab results to production. References: https://utcp.io/ and https://modelcontextprotocol.io/ .
