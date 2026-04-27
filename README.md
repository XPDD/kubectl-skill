# kubectl-skill — Kubernetes CLI & Kubectl Command Reference

> The ultimate **kubectl cheat sheet** and **Kubernetes CLI** skill for [Claude Code](https://github.com/anthropics/claude-code). A comprehensive **k8s command-line** reference covering daily operations, debugging, deployments, logs, and 100+ kubectl subcommands.

[![kubectl](https://img.shields.io/badge/kubectl-kubernetes-blue)](https://kubernetes.io/docs/reference/kubectl/)
[![k8s](https://img.shields.io/badge/k8s-cli-reference-green)](https://kubernetes.io/)
[![skill](https://img.shields.io/badge/claude--code-skill-orange)](https://docs.anthropic.com/en/docs/claude-code/skills)

## What is this?

**kubectl-skill** is an AI-powered **Kubernetes CLI** reference pack designed for Claude Code, Cursor, and other LLM-based coding assistants. It turns your AI into a **kubectl command-line expert** by providing structured documentation for every `kubectl` command, flag, and common usage pattern.

Whether you call it the **k8s CLI**, **kubernetes command-line tool**, or just **kubectl**, this skill helps you and your AI generate precise commands without memorizing hundreds of flags.

### What the AI can do with this skill

- Generate exact `kubectl` commands from plain English descriptions
- Explain any **kubernetes cli** command before it runs
- Recommend the right subcommand and flags for your k8s workflow
- Look up detailed parameter docs from 100+ generated reference files
- Help with Pod debugging, log streaming, port-forwarding, rollouts, and more

## Who is this for?

- **DevOps & SRE engineers** — speed up daily **kubectl** workflows with AI assistance
- **Developers** — learn **k8s cli** commands through conversation instead of man pages
- **Platform engineers** — reduce time spent looking up obscure **kubernetes command-line** flags
- **AI tool builders** — high-quality reference data for LLM prompts and RAG pipelines

## Prerequisites

This skill assumes you already have a working **Kubernetes** cluster and the **kubectl CLI** installed.

- Install **kubectl** (the official **k8s command-line tool**): https://kubernetes.io/docs/tasks/tools/
- Configure cluster credentials (usually at `~/.kube/config`)
- Verify your **kubernetes cli** setup: `kubectl version --client`

> This skill teaches the AI how to **use** the **kubectl command line** — it does not install or configure kubectl for you.

## Installation

### Claude Code

1. Clone this **kubectl reference** repository:

   ```bash
   git clone https://github.com/XPDD/kubectl-skill.git
   ```

2. Load the skill:

   ```bash
   claude skill add /path/to/kubectl-skill
   ```

   Or copy it into your project's `.claude/skills/` folder.

3. Start using the **kubernetes cli** through natural language. Example prompts:
   - "List all pods in the kube-system namespace"
   - "How do I port-forward my deployment to localhost:8080?"
   - "Scale the nginx deployment to 3 replicas"
   - "Show me the YAML for this pod"
   - "Debug why this pod is in CrashLoopBackOff"
   - "Roll back the last deployment"

### Other AI Assistants (Cursor, Copilot, etc.)

Point your tool to `skill.md` as system context. The `generated/` directory is ideal for indexing into Retrieval-Augmented Generation (RAG) pipelines for **k8s cli** queries.

## kubectl Commands Cheat Sheet

### Resource Querying

```bash
# List all pods
kubectl get pods

# List pods across all namespaces
kubectl get pods --all-namespaces

# Get detailed pod info
kubectl describe pod <name>

# Watch resources in real time
kubectl get pods --watch

# Get nodes with extra info
kubectl get nodes -o wide
```

### Debugging & Logs

```bash
# Stream logs from a pod
kubectl logs -f <pod-name>

# Execute a command inside a container
kubectl exec -it <pod-name> -- /bin/sh

# Port-forward a pod to localhost
kubectl port-forward <pod-name> 8080:80

# Copy files to/from a container
kubectl cp <pod-name>:/remote/path ./local-path
```

### Lifecycle Management

```bash
# Apply a manifest
kubectl apply -f manifest.yaml

# Scale a deployment
kubectl scale deployment/<name> --replicas=5

# Rolling restart
kubectl rollout restart deployment/<name>

# Check rollout status
kubectl rollout status deployment/<name>
```

## Contents — Complete Kubectl Reference

| File / Directory | Description |
|------------------|-------------|
| `skill.md` | Core **kubectl cheat sheet** — common commands, resource abbreviations, output formats, namespaces |
| `generated/` | Complete **kubernetes cli** reference for every kubectl subcommand (100+ docs) |
| `quick-reference.md` | **Kubectl quick reference** for daily operations |
| `docker-cli-to-kubectl.md` | Migrate from Docker CLI to the **k8s command line** |
| `jsonpath.md` | JSONPath syntax for custom **kubectl** output |
| `conventions.md` | **Kubectl** naming and usage conventions |
| `kubectl.md` / `kuberc.md` | Detailed **kubernetes cli** overviews |

## Supported Kubernetes CLI Workflows

- **Resource querying**: `get`, `describe`, `logs`, `top`, `events`
- **Lifecycle management**: `apply`, `create`, `delete`, `scale`, `rollout`
- **Debugging & observability**: `exec`, `port-forward`, `debug`, `attach`, `cp`
- **Cluster operations**: `config`, `cluster-info`, `drain`, `cordon`, `taint`
- **Advanced features**: `kustomize`, `auth`, `certificate`, `wait`

## kubectl vs k8s CLI vs Kubernetes Command Line

These terms all refer to the same thing — the official command-line interface for managing Kubernetes clusters. This skill covers **kubectl** (the binary name), the **k8s CLI** (the common shorthand), and the full **Kubernetes command-line tool** equally.

## Scope

This skill covers **kubectl CLI usage only** — it does not manage cluster setup, RBAC policies, or Kubernetes architecture design. It assumes you already have a working cluster and the **kubernetes cli** configured.

## Related Resources

- [kubectl Official Documentation](https://kubernetes.io/docs/reference/kubectl/)
- [Kubernetes Cheat Sheet (Official)](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Claude Code Skills](https://docs.anthropic.com/en/docs/claude-code/skills)
- [中文说明 / Chinese README](README_CN.md)

## License

MIT
