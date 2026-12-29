# Kubeflow MCP Server Lab

## Objective

Explore MCP tools for discovering Kubeflow runtimes and inspecting training jobs.

## Environment used

- Container image: `ghcr.io/kubeflow/mcp-server:latest`
- Local endpoint used during the exercise: `127.0.0.1:8000`

## Tools discovered

- `check_compatibility`
- `list_runtimes`
- `get_runtime`
- `list_training_jobs`
- `get_training_job`
- `get_training_logs`

## Verification status

The container health endpoint returned healthy and MCP tool discovery was exercised. A runtime-list request reported **“No kube-config”**. Therefore, successful interaction with a configured Kubeflow cluster and retrieval of real training jobs are not claimed.

## Next reproducibility work

Document a sanitized configuration using a dedicated test cluster and least-privilege Kubernetes credentials. Never commit a kubeconfig or token.
