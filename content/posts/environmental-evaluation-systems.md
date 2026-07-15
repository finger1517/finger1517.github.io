---
title: "环境型评测：真正被测的系统"
date: 2026-07-15T10:00:00+08:00
draft: false
tags: ["LLM Evaluation", "Agents", "Benchmarks"]
categories: ["AI"]
author: "finger1517"
description: "模型、agent scaffold、环境与 verifier 如何共同决定一个 agent benchmark 的分数。"
---

前沿模型的 agent 分数通常不是“裸模型能力”。真正的实验单位是：

> 模型 + agent scaffold + 工具接口 + 初始世界 + verifier + 资源预算

{{< diagram src="diagrams/01-eval-world.html" title="环境型评测系统图" caption="环境型评测的四个不可分割层：任务、世界、判分与实验协议。" >}}

## 五个不可拆开的部分

1. **任务合同**：目标、初始状态、可用动作、token/时间/权限预算。
2. **Agent scaffold**：prompt、工具调用、上下文压缩、重试与子 agent。
3. **环境**：repo + shell、VM、Web 应用、数据库或模拟 API。
4. **Verifier**：检查 patch、数据库状态、文件产物或专家 rubric。
5. **实验协议**：attempt 数、资源、镜像版本和聚合规则。

同一个模型换一套 scaffold 或资源预算，就不再是在做同一场测试。环境型 benchmark 的可比性首先是系统工程问题。

代码类任务常见 SWE-bench / Terminal-Bench；电脑使用常见 OSWorld；受控 Web 环境常见 WebArena；工具与业务流程常采用 τ-bench 一类数据库/API 状态机。
