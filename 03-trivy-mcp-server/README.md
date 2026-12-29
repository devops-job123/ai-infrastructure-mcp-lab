# Trivy MCP Server Lab

## Objective

Explore vulnerability scanning capabilities exposed through MCP.

## Environment used

- Trivy: `0.77.0`
- MCP transport: Streamable HTTP
- Local bind address used: `127.0.0.1:8080`

## Tools discovered

- `scan_image`
- `scan_filesystem`
- `findings_list`
- `findings_get`

## Verification status

MCP initialization succeeded using protocol version `2025-03-26`. Tool discovery was successful, and an image scan was submitted against a public training image. The returned batch identifier and initial finding counts were observed during the exercise.

This record does not claim that every finding was triaged, remediated, or independently validated. Do not treat the sample scan as a security certification.

## Security notes

Keep the service bound to loopback for local experiments. Grant only the filesystem and container-runtime access needed for the specific test. Do not expose the endpoint publicly without authentication and network controls.

## Reproducibility

Exact sanitized requests, responses, and pinned image digests should be added after re-running the scan. Avoid relying on mutable `:latest` tags for repeatable comparisons.
