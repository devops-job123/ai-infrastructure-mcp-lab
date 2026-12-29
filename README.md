# AI Infrastructure & MCP Labs

Hands-on learning notes and reproducible experiments exploring the Model Context Protocol (MCP), AI-agent integrations, and secure AI infrastructure.

> **Portfolio scope:** This repository documents guided, hands-on labs and personal experiments. It is not a claim of commercial production experience. Each lab distinguishes verified execution from planned or incomplete work.

## Labs

| Lab | Focus | Current evidence / status |
|---|---|---|
| [Linux MCP Server](01-linux-mcp-server/README.md) | Host observability tools for logs, processes, services, networking, and storage | Ran Linux MCP Server 1.8.0 locally; read-only / local-only configuration was explored. |
| [Kubeflow MCP Server](02-kubeflow-mcp-server/README.md) | ML-platform discovery and training-job tools | Ran the container and verified health; tool discovery worked. Runtime listing reported no kube-config, so cluster-backed workflows are not claimed. |
| [Trivy MCP Server](03-trivy-mcp-server/README.md) | Image/filesystem vulnerability scanning through MCP | Trivy 0.77.0 MCP endpoint initialized; tools discovered and an image scan was submitted. |
| [MCP Client & Agent Integration](04-mcp-client-agent-integration/README.md) | MCP discovery/calls from clients and agent workflows | Learning area; exact client, agent, and end-to-end execution details will be added only when verified. |
| [Microsoft Foundry Remote MCP](05-microsoft-foundry-remote-mcp/README.md) | Connecting remote MCP tools to a hosted AI agent | Foundry project/agent configuration was explored; this page records the scope without claiming a production deployment. |

## Related small MCP project

A separate introductory remote MCP exercise is available at [mcp-01-hello-remote](https://github.com/devops-job123/mcp-01-hello-remote). It is a small educational Cloudflare Workers example, not a production service.

## Repository structure

- `01-linux-mcp-server/` — Linux host tools
- `02-kubeflow-mcp-server/` — Kubeflow tools
- `03-trivy-mcp-server/` — vulnerability scanning
- `04-mcp-client-agent-integration/` — client and agent integration notes
- `05-microsoft-foundry-remote-mcp/` — Microsoft Foundry and remote tools
- `06-architecture/` — architecture overview

## What each lab aims to document

1. Goal and architecture
2. Environment and prerequisites
3. Setup and run commands (with secrets omitted)
4. MCP initialization, `tools/list`, and representative `tools/call` examples
5. Observed results and verification evidence
6. Security considerations, limitations, and cleanup

## Security

Never commit API keys, access tokens, kubeconfig files, cloud credentials, private endpoints, personal data, or unredacted logs. See [SECURITY.md](SECURITY.md).

## Attribution and learning context

Some separate repositories in this GitHub account (including course-provided AI-agent and AKS demo projects) are instructor-provided training material. They are not represented here as independently authored projects. This repository focuses on documenting the hands-on MCP experiments and the learner's actual work with them.

## Status

This is an evolving learning portfolio. Sections marked as exploratory or incomplete should not be interpreted as completed end-to-end implementations. Further details will be added after rechecking the original environments and command history.
