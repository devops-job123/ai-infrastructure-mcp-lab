# Linux MCP Server Lab

## Objective

Explore a ready-made MCP server that exposes selected Linux host-inspection capabilities to an MCP client.

## Environment used

- Linux host: Ubuntu on AWS EC2 (training environment)
- Server: Red Hat Quay `linux-mcp-server:latest`, reported version 1.8.0
- Local endpoint used during the exercise: `127.0.0.1:8001`
- Installation was also explored with `uv`.

## Tools explored

The discovered tool areas included system information, logs, processes, services, networking, and storage.

## Security observations

The exercise explored fixed toolset selection, local-only host mode, read-only defaults, allowed log paths, host-key verification, and output redaction. These controls must be checked against the exact server version and configuration before reuse.

## Verification status

The server was run in the training environment and its tool surface was inspected. This README is a summary, not a complete reproducible runbook. Exact commands, sanitized outputs, and version-pinned configuration should be added after rechecking the original host.

## Limitations

No claim is made that this server was deployed as a hardened production service or connected to a production fleet.
