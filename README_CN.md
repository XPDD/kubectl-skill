# kubectl-skill

> 专为 [Claude Code](https://github.com/anthropics/claude-code) 等 AI 助手设计的 **kubectl** CLI 命令参考技能包。涵盖 **Kubernetes** (`k8s`) 日常运维、调试、部署、日志及 100+ 子命令。

## 这是什么？

本仓库是一个 **AI Skill 包**，供 Claude Code、Cursor 及其他 AI 编程助手加载使用。它包含了 kubectl 全部命令、参数和常见用法的结构化文档 —— 让你的 AI 成为 **Kubernetes 命令行专家**。

加载本 skill 后，AI 可以：

- 根据你的意图生成准确的 `kubectl` 命令
- 在执行前解释命令的作用
- 推荐适合你任务的子命令和参数
- 从 `generated/` 目录中查询详细参数说明
- 协助 Pod 调试、日志流查看、端口转发、滚动更新等操作

## 适合谁用？

- **DevOps 工程师** — 希望借助 AI 提升 Kubernetes CLI 工作效率
- **开发者** — 正在学习 `kubectl`，偏好对话式帮助而非查手册
- **SRE / 运维** — 故障排查时需要快速生成命令
- **AI 工具开发者** — 需要高质量参考数据用于 LLM 提示词或 RAG

## 前置要求

使用本 skill 之前，你必须先**安装并配置好 kubectl**：

1. 安装 kubectl：https://kubernetes.io/zh-cn/docs/tasks/tools/
2. 配置集群访问凭证（通常位于 `~/.kube/config`）
3. 验证安装：`kubectl version --client`

> 本 skill 只教 AI 如何「使用」kubectl 命令，不会帮你安装或配置 kubectl。

## 安装方式

### Claude Code

1. 克隆本仓库：

   ```bash
   git clone https://github.com/XPDD/kubectl-skill.git
   ```

2. 加载 skill：

   ```bash
   claude skill add /path/to/kubectl-skill
   ```

   或者直接将本目录复制到你项目的 `.claude/skills/` 文件夹下。

3. 开始使用。示例提问：
   - "列出 kube-system 命名空间下的所有 Pod"
   - "怎么把 deployment 端口转发到本地 8080？"
   - "把 nginx deployment 扩容到 3 个副本"
   - "导出这个 pod 的 YAML 配置"
   - "调试这个 Pod 为什么 CrashLoopBackOff"
   - "回滚上一次 deployment"

### 其他 AI 助手

如果你的工具支持自定义 skill 或系统提示词，可将 `skill.md` 作为上下文引入。`generated/` 目录也可以被索引用于 RAG（检索增强生成）。

## 文件结构

| 文件 / 目录 | 说明 |
|------------|------|
| `skill.md` | 核心技能文件，包含常用命令、资源缩写、输出格式、命名空间操作等 |
| `generated/` | 每个 kubectl 子命令的完整参考文档（自动生成，100+ 文件） |
| `quick-reference.md` | 日常操作速查表 |
| `docker-cli-to-kubectl.md` | Docker CLI 迁移到 kubectl 的对照指南 |
| `jsonpath.md` | JSONPath 语法参考，用于自定义输出 |
| `conventions.md` | kubectl 命名与使用约定 |
| `kubectl.md` / `kuberc.md` | kubectl 与 kuberc 详细概述 |

## 支持的 kubectl 工作流

- **资源查询**：`get`、`describe`、`logs`、`top`、`events`
- **生命周期管理**：`apply`、`create`、`delete`、`scale`、`rollout`
- **调试与可观测性**：`exec`、`port-forward`、`debug`、`attach`、`cp`
- **集群运维**：`config`、`cluster-info`、`drain`、`cordon`、`taint`
- **高级功能**：`kustomize`、`auth`、`certificate`、`wait`

## 适用范围

本 skill 仅涵盖 **kubectl CLI 的使用**，不包含集群搭建、RBAC 策略设计或 Kubernetes 架构设计。使用前请确保你已有可用的集群且 kubectl 已正确配置。

## 相关链接

- [kubectl 官方文档](https://kubernetes.io/zh-cn/docs/reference/kubectl/)
- [Claude Code Skills 文档](https://docs.anthropic.com/en/docs/claude-code/skills)
- [English README](README.md)

## 许可证

MIT
