---
title: "verifiers v1：为 Agent Rollout 重建运行时"
date: 2026-07-15T10:30:00+08:00
draft: false
tags: ["Agentic RL", "Verifiers", "LLM Evaluation"]
categories: ["AI"]
author: "finger1517"
description: "Taskset × Harness × Runtime 与可训练 Message DAG 的意义。"
---

[verifiers v1](https://www.primeintellect.ai/blog/verifiers-v1) 不是新的 RL 算法；它在重构 agentic RL 与 eval 的运行时边界。其中心抽象是 `Taskset × Harness × Runtime`，并将所有 rollout 收敛为一个可训练 Trace。

{{< diagram src="diagrams/verifiers-v1.html" title="verifiers v1 架构图" caption="Agent 的模型 I/O 被 interception server 统一代理，并沉淀为可训练的 Trace DAG。" >}}

## 三个技术要点

1. **解耦**：任务不绑定 Codex、Terminus 或自研 agent；runtime 可在 Docker、本地和 sandbox 间切换。
2. **Interception server**：代理模型 API，适配 Chat/Responses/Messages dialect，记录 trace，并在训练时取得精确 token IDs 与 logprobs。
3. **Message DAG**：每条消息只存一次；相对每轮重复保存完整 prompt 的方式，线性 rollout 从近似 $O(T^2)$ 存储降为 $O(T)$。compaction 与 subagent 分支也成为可训练样本。

它的核心价值在于：让复杂 agent 的真实交互轨迹既可评测，也可直接成为 RL 训练数据。
