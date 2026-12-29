# Microsoft Foundry and Remote MCP Tools

## Objective

Explore connecting MCP tools to an AI agent in Microsoft Foundry.

## Learning environment

The training work included an Azure AI Foundry project and an agent configured with a model and remote/local MCP tool options. Resource names, endpoint URLs, subscription identifiers, and credentials are deliberately omitted.

## Current status

Foundry project and agent configuration were explored. This repository does not yet include sanitized evidence proving a complete remote MCP invocation from the hosted agent, so no production deployment or end-to-end success is claimed here.

## Security considerations

- Never commit Foundry keys, bearer tokens, connection strings, or endpoint secrets.
- Prefer managed identity or supported secure connection mechanisms where available.
- Restrict tool permissions and network reachability.
- Review tool schemas and outputs before allowing agent actions.
- Separate development and production resources.

## To complete this lab

Record the Foundry project type, agent/model configuration, remote MCP transport, authentication method (without secret values), tool discovery evidence, a harmless tool invocation, and cleanup steps. Verify current Azure service behavior against official documentation before reproducing.
