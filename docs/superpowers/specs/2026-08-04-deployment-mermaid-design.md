# Deployment Mermaid Diagram Design

## Goal

Add GitHub-compatible Mermaid diagrams to `Deployment.md` so a reader can understand both the GitOps control path and the runtime request/data path without reading every Kubernetes manifest.

## Scope

The documentation will contain two diagrams:

1. **Deployment control flow**: backend repository and `atlas-infra` flow through Argo CD and Kustomize into the dev and production namespaces.
2. **Runtime flow**: Cloudflare hostname and Tunnel route through `cloudflared`, Traefik, Ingress, the `momo-api` Service/Deployment, PostgreSQL, and the backup destination.

The diagrams will describe the shared logical topology. Environment-specific namespaces and hostnames will be labeled explicitly rather than duplicating the entire graph for dev and production.

## Placement

Insert both diagrams after the environment table and before the existing text deployment flow. Keep the existing prose and tables because they contain operational details that are not suitable for a graph.

## Mermaid Constraints

- Use GitHub Markdown fenced blocks with `mermaid`.
- Use standard `flowchart` syntax only.
- Avoid secrets, credentials, internal token values, and implementation details that are not needed to understand deployment.
- Keep node labels short enough to remain readable on GitHub mobile and desktop.
- Use repository paths and Kubernetes resource names already documented in the repository.

## Verification

- Confirm all referenced repository paths and resource names against the current deployment files.
- Confirm the Mermaid fences are balanced and use GitHub-supported syntax.
- Review the resulting Markdown diff without changing unrelated worktree files.
