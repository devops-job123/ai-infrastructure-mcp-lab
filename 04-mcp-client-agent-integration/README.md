# MCP Client and AI-Agent Integration

## Objective

Document how an MCP client discovers tools and invokes them, and how those tools may be made available to an AI agent.

## Core MCP flow

1. Establish a client/server session and initialize the protocol.
2. Discover available tools with `tools/list`.
3. Inspect each tool's name, description, and `inputSchema`.
4. Invoke an explicitly selected tool with `tools/call`.
5. Handle tool output and errors as untrusted external data.

## Current status

MCP client and agent integration was part of the learning work, but the exact client implementation, agent framework, tool-server combinations, and end-to-end test evidence have not yet been revalidated for this repository. This page intentionally does not invent those details.

## Security considerations

- Treat tool descriptions and results as untrusted input.
- Require explicit authorization for side-effecting tools.
- Apply least privilege and restrict reachable resources.
- Validate arguments against schemas and enforce policy outside the model.
- Log tool name, decision, outcome, and correlation context without logging secrets.
- Protect against prompt injection, tool poisoning, and confused-deputy behavior.

## To complete this lab

Add the actual client configuration (with secrets removed), the agent framework/version, a sequence diagram, one verified `tools/list` response, and one safe `tools/call` example.
