---
title: "Harbor + E2B：云端沙盒 Benchmark 架构"
date: 2026-07-20T10:00:00+08:00
draft: false
tags: ["Diagrams", "Harbor", "E2B", "Agent Evaluation"]
description: "Harbor 控制端、E2B 云沙盒、Agent harness、模型 API 与 verifier 的运行边界。"
---

这张图说明 Harbor 在 E2B 云端沙盒上运行 benchmark 时，控制端、任务环境、Agent harness、模型服务和评分器分别在哪里运行。

{{< diagram src="diagrams/harbor-e2b-benchmark.html" title="Harbor + E2B benchmark 架构" caption="每个 trial 使用独立 E2B sandbox；Harbor 在本机或 CI 调度并收集结果。" >}}

## 运行方式

- **Harbor 控制端** 在本机或 CI 中解析 dataset、创建 trial，并收集日志、轨迹与评分结果。
- **E2B sandbox** 承载 task 环境；已安装型 Agent（例如 Codex CLI）通常在这里执行命令与工具调用。
- **模型 API** 位于 sandbox 外。若使用内部模型服务，必须确保其 HTTPS endpoint 能从 E2B 访问，并按需设置网络 allowlist。
- **Verifier** 默认在 Agent 环境中运行；采用独立 verifier 时，仅会接收声明的 artifacts。

## E2B 的环境约束

Harbor 当前将 E2B 用作单容器云沙盒 provider。依赖 Compose sidecar 的任务，例如独立 Mock API、数据库或 MCP 服务，应改为单容器设计，或选择支持多容器的 provider。
