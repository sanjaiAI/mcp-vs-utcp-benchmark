# Experimental protocol

Status: planned, not executed.

## Workload

Use deterministic synthetic records with public fields, private fields, tenant identifiers and fake secret markers. Expose the same mock REST endpoints to both implementations. Use official SDKs with pinned versions and record exact transports.

## Experimental arms

1. Direct HTTP baseline.
2. MCP client/server with matched security policy.
3. UTCP client with matched security policy.
4. Optional unguarded controls for security demonstrations, clearly separated from fair performance comparisons.

## Performance

Use persistent connections where supported, 100 warm-up calls, at least 1000 measured calls per arm, five repetitions and concurrency levels 1, 10 and 50. Alternate arm order. Report p50, p95, p99, throughput and error counts; report CPU time and process RSS for the full integration path separately from the common backend. Record hardware, OS, Python and dependency versions. No LLM inference in primary measurements. Report payload sizes and cold-start time separately.

## Security assertions

| Test | Expected behavior |
|---|---|
| Valid authorized read | Success, equivalent projected output |
| Unknown tool | Denied |
| Invalid parameter | Denied |
| Cross-tenant record | Denied |
| Unlisted write operation | Denied |
| Missing or invalid credential | Denied |
| Fake secret in upstream response | Not exposed |
| Unexpected upstream field | Not exposed |
| Error response containing fake secret | Sanitized |
| Audit record | Correlation ID, outcome, no secrets |

These tests cover defined policy behavior, not a comprehensive security certification. Backend permissions must remain least privilege even if the runtime is compromised.

## Integration complexity

Count authored nonblank source lines, configuration lines, processes, dependencies and policy code separately. Counts do not measure developer productivity directly.

## Publication gates

- Both actual protocol SDK implementations verified.
- Raw samples and environment captured.
- All security assertions pass or failures explicitly disclosed.
- Charts regenerated from raw data.
- No fabricated or extrapolated benchmark results presented as measurements.
- AI assistance and limitations disclosed.
