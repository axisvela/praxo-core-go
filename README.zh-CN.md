# PRAXO-CORE Go 框架实现（中文）

[English README](README.md)

PRAXO-CORE（praxo-core、praxocore）是一个可嵌入、MIT 许可的 Agent 执行框架，提供工具调用、Policy、人工审批、checkpoint、事件与流式等能力。本仓库是 `Go` 框架实现的镜像/分发仓库，规范源码位于 [axisvela/praxo-core](https://github.com/axisvela/praxo-core)。

## 概览

| 项目 | 值 |
| --- | --- |
| 包名 | `github.com/axisvela/praxo-core-go/v2` |
| 注册表 | [Go module proxy / pkg.go.dev](https://pkg.go.dev/github.com/axisvela/praxo-core-go/v2) |
| 安装 | `go get github.com/axisvela/praxo-core-go/v2` |
| 当前源码版本 | `v2.27.0` |
| 注册表发布 | 已发布 |
| 发布状态 | published v2.27.0; source tag go/v2.27.0 and module tag v2.27.0 with GitHub Releases; isolated published-package allow/deny consumer passed 2027-01-01; portable configuration |
| 规范源码标签 | [`go/v2.27.0`](https://github.com/axisvela/praxo-core/tree/go/v2.27.0) |
| 层级 | Core (reference) |
| 契约 | `SPEC_VERSION` `0.5.0` |
| 文档 | [中文文档](https://axisvela.github.io/praxo-core/zh-CN/languages/go/) / [English](https://axisvela.github.io/praxo-core/) |
| 许可证 | MIT |

## 快速开始

安装命令：

```bash
go get github.com/axisvela/praxo-core-go/v2
```

更多安装、构建和验证命令见[中文语言文档](https://axisvela.github.io/praxo-core/zh-CN/languages/go/)与英文 [`language/go/README.md`](https://github.com/axisvela/praxo-core/blob/main/language/go/README.md)。

## 能力范围

| 能力 | 状态 | 说明 |
| --- | --- | --- |
| Agent loop | native | Policy hooks, final-argument authorization, HITL, and typed events |
| Tools | native | Registry, gateway, JSON Schema, retries, and bounded parallel calls |
| Context | native | Memory, context budgets, middleware, checkpoints, and streaming |
| Providers | native | OpenAI-compatible, Anthropic, and Gemini adapters with SSE |
| Integrations | seams | MCP, OpenTelemetry, workspace/VFS, and process/WASM plugin hosts |
| Retrieval and delegation | native | Retriever seam and local subagent delegation |
| Conformance | native | Shared spec vectors and checked-in API snapshots |

## 示例与教程

- [示例目录](examples)
- [场景教程](Tutorial)
- [参考应用](application)
- [教程计划（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/tutorial-plan/)
- [100 个候选 Agent 场景（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/agent-scenarios/)
- [教程目录（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/tutorial-catalog/)

## 边界与限制

参考应用源码不等于端到端应用组合验收；请按各 README 声明的范围和证据理解。PRAXO-CORE 不是托管模型、工作流引擎、身份提供商或安全控制器，不能据此推断 exactly-once 执行、完整沙箱隔离、生产安全认证、真实 Provider 行为或物理安全。

## 社区与链接

- X: <https://x.com/axisvela>
- 微博: <https://weibo.com/u/1936025761>
- LinkedIn: <https://www.linkedin.com/company/axisvela/>
- Facebook: <https://www.facebook.com/profile.php?id=61596905732406>
- YouTube: <https://www.youtube.com/@axisvela>
- Discord: <https://discord.com/channels/1575163993767809064/1575164343148875977>
- GitHub Discussions: <https://github.com/axisvela/praxo-core/discussions>
- GitHub Issues: <https://github.com/axisvela/praxo-core/issues>
- 文档: <https://axisvela.github.io/praxo-core/>
- 中文文档: <https://axisvela.github.io/praxo-core/zh-CN/>
- Architect: <https://axisvela.architect.pub>

## 仓库布局

- `pkg/`、`adapters/`、`cmd/`、`internal/`：Go 模块源码
- `examples/`：可运行示例
- `Tutorial/`：场景教程
- `application/`：参考应用
- `spec/`：共享契约、向量和 parity 清单
- `LICENSE`：MIT 许可证

## 规范源码与镜像说明

- 规范源码：https://github.com/axisvela/praxo-core
- 镜像仓库：https://github.com/axisvela/praxo-core-go
- 发布索引：https://axisvela.github.io/praxo-core/languages/registry-status/

本仓库是规范 Go 源码的 Go 模块发布镜像。monorepo 仍是规范真源；Go 模块标签和 Release 从本仓库发布，代码由规范 monorepo 的 `language/go` 同步。

MIT 许可证。
