---
title: "任务集与环境工厂：从真实工作到可验证 Benchmark"
date: 2026-07-15T10:10:00+08:00
draft: false
tags: ["LLM Evaluation", "Tasksets", "Agents"]
categories: ["AI"]
author: "finger1517"
description: "如何从真实工作流构建可复位、可验证、可冻结的环境型评测任务。"
---

一个好的 benchmark task 不是一段 prompt，而是一个可复位世界和隐藏的成功条件。构造流程应从真实任务开始，再将其编译为可执行实验。

{{< diagram src="diagrams/02-task-factory.html" title="任务集与环境工厂" caption="真实工作来源经过规格化、环境化与验证，成为可版本化的任务集。" >}}

## 从现实到评测资产

1. 从 GitHub issue、职业工作流、SOP 或历史工单采样。
2. 写清 scope、初始状态与完成条件，排除必须依赖隐含背景的任务。
3. 构建可 reset 的 repo、Docker、VM、数据库或账号状态。
4. 由人类完成一次 oracle solution，证明任务确实可解。
5. 将成功条件编码为 hidden tests、state assertions 或 rubric。
6. 独立复现、筛除 flaky / leakage / ambiguity，再冻结公开与私有 split。

> Oracle 证明“有人能完成”；verifier 证明“agent 的结果真的完成了”。两者必须分离。

SWE-bench 从 issue/PR/测试构建环境；Terminal-Bench 将每题封装为镜像与 verifier；WebArena 则将成功定义为后端状态而不是页面文案。这三种路径共享同一个原则：成功必须能被环境最终状态验证。
