# kubectl-skill

A [Claude Code](https://github.com/anthropics/claude-code) skill that provides comprehensive `kubectl` CLI command references for AI assistants.

## Prerequisites

Before using this skill, you must have **kubectl** installed and configured:

- Install kubectl: https://kubernetes.io/docs/tasks/tools/
- Ensure your cluster credentials are configured (usually at `~/.kube/config`)
- Verify with: `kubectl version --client`

## What is this?

This repository is a **skill pack** designed for Claude Code and other AI coding assistants. It contains structured documentation covering every `kubectl` command, flag, and common usage pattern.

When loaded as a skill, the AI can:

- Generate precise `kubectl` commands based on your intent
- Explain what a command does before executing it
- Recommend the right subcommand and flags for your task
- Look up detailed parameter documentation from the `generated/` reference files

## Installation (Claude Code)

1. Clone or download this repository:

   ```bash
   git clone https://github.com/XPDD/kubectl-skill.git
   ```

2. In Claude Code, load the skill directory:

   ```bash
   claude skill add /path/to/kubectl-skill
   ```

   Or copy the directory into your project's `.claude/skills/` folder.

3. Start interacting. Example prompts:
   - "List all pods in the kube-system namespace"
   - "How do I port-forward my deployment to localhost:8080?"
   - "Scale the nginx deployment to 3 replicas"
   - "Show me the YAML for this pod"

## Contents

| File / Directory | Description |
|------------------|-------------|
| `skill.md` | Core skill manifest with common commands, resource abbreviations, output formats, and namespaces |
| `generated/` | Complete reference for every kubectl subcommand (auto-generated docs) |
| `quick-reference.md` | Cheat sheet for daily operations |
| `docker-cli-to-kubectl.md` | Migration guide from Docker CLI to kubectl |
| `jsonpath.md` | JSONPath syntax reference for custom output |
| `conventions.md` | kubectl naming and usage conventions |

## Scope

This skill covers **CLI usage only** — it does not manage cluster setup, RBAC policies, or Kubernetes architecture design. It assumes you already have a working cluster and kubectl configured.

## License

MIT
