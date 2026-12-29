# Architecture Notes

This directory contains architecture diagrams and design notes for the MCP labs.

## Conceptual topology

```mermaid
flowchart LR
    U[User / Operator] --> A[AI Agent]
    A <--> C[MCP Client]
    C <--> L[Linux MCP Server]
    C <--> K[Kubeflow MCP Server]
    C <--> T[Trivy MCP Server]
    A <--> F[Microsoft Foundry]
    F <--> R[Remote MCP Tools]
```

This is a conceptual learning map, not a claim that all components were deployed together in one integrated system. Each lab has its own environment and verification status.
