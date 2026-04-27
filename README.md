# kubectl-skill

> A [Claude Code](https://github.com/anthropics/claude-code) skill that provides comprehensive **kubectl** CLI command references for AI assistants. Covers **Kubernetes** (`k8s`) daily operations, debugging, deployments, logs, and 100+ subcommands.

## What is this?

This repository is an **AI skill pack** for [Claude Code](https://github.com/anthropics/claude-code), Cursor, and other AI coding assistants. It contains structured documentation covering every `kubectl` command, flag, and common usage pattern — turning your AI into a **Kubernetes command-line expert**.

When loaded as a skill, the AI can:

- Generate precise `kubectl` commands based on your intent
- Explain what a command does before executing it
- Recommend the right subcommand and flags for your task
- Look up detailed parameter documentation from the `generated/` reference files
- Help with Pod debugging, log streaming, port-forwarding, rollouts, and more

## Who is this for?

- **DevOps engineers** who want AI-powered assistance with Kubernetes CLI workflows
- **Developers** learning `kubectl` and prefer conversational help over manual pages
- **SREs** who need quick command generation during incidents
- **AI tool builders** looking for high-quality reference data for LLM prompts

## Prerequisites

Before using this skill, you must have **kubectl** installed and configured:

- Install kubectl: https://kubernetes.io/docs/tasks/tools/
- Ensure your cluster credentials are configured (usually at `~/.kube/config`)
- Verify with: `kubectl version --client`

## Installation

### Claude Code

1. Clone this repository:

   ```bash
   git clone https://github.com/XPDD/kubectl-skill.git
   ```

2. Load the skill directory:

   ```bash
   claude skill add /path/to/kubectl-skill
   ```

   Or copy the directory into your project's `.claude/skills/` folder.

3. Start interacting. Example prompts:
   - "List all pods in the kube-system namespace"
   - "How do I port-forward my deployment to localhost:8080?"
   - "Scale the nginx deployment to 3 replicas"
   - "Show me the YAML for this pod"
   - "Debug why this pod is in CrashLoopBackOff"
   - "Roll back the last deployment"

### Other AI Assistants

If your tool supports custom skills or system prompts, point it to the `skill.md` file as context. The `generated/` directory can also be indexed for Retrieval-Augmented Generation (RAG).

## Contents

| File / Directory | Description |
|------------------|-------------|
| `skill.md` | Core skill manifest — common commands, resource abbreviations, output formats, namespaces |
| `generated/` | Complete reference for **every kubectl subcommand** (auto-generated docs) |
| `quick-reference.md` | Cheat sheet for daily operations |
| `docker-cli-to-kubectl.md` | Migration guide from Docker CLI to kubectl |
| `jsonpath.md` | JSONPath syntax reference for custom output |
| `conventions.md` | kubectl naming and usage conventions |
| `kubectl.md` / `kuberc.md` | Detailed kubectl and kuberc overviews |

## Supported kubectl Workflows

- **Resource querying**: `get`, `describe`, `logs`, `top`, `events`
- **Lifecycle management**: `apply`, `create`, `delete`, `scale`, `rollout`
- **Debugging & observability**: `exec`, `port-forward`, `debug`, `attach`, `cp`
- **Cluster operations**: `config`, `cluster-info`, `drain`, `cordon`, `taint`
- **Advanced features**: `kustomize`, `auth`, `certificate`, `wait`

## Scope

This skill covers **CLI usage only** — it does not manage cluster setup, RBAC policies, or Kubernetes architecture design. It assumes you already have a working cluster and kubectl configured.

## Related

- [kubectl official documentation](https://kubernetes.io/docs/reference/kubectl/)
- [Claude Code skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills)
- [README in Chinese / 中文说明](README_CN.md)

## License

MIT
