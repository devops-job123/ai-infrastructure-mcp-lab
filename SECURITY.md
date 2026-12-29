# Security Policy

This repository contains educational labs and configuration notes. It is not a supported production security product.

## Reporting

Do not publish secrets, credentials, private keys, kubeconfig files, access tokens, or sensitive logs in issues or pull requests. If sensitive material is accidentally committed, revoke or rotate the exposed credential immediately; deleting the file in a later commit does not invalidate leaked credentials.

## Safe lab operation

- Prefer read-only MCP tools and least-privilege access.
- Bind local development services to loopback unless remote access is explicitly required and protected.
- Do not expose unauthenticated MCP endpoints to the public internet.
- Use test workloads and non-production credentials.
- Review container images, permissions, mounted volumes, and network exposure before running them.
- Redact hostnames, usernames, IP addresses, tokens, and customer data from examples.

## Scope

Issues about educational content and reproducibility are welcome. No production SLA or security warranty is provided.
