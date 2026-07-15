---
title: "一次环境评测如何运行：从快照到失败归因"
date: 2026-07-15T10:20:00+08:00
draft: false
tags: ["LLM Evaluation", "Reliability", "Agents"]
categories: ["AI"]
author: "finger1517"
description: "环境故障、agent 失败、重试与结果聚合为何必须分开记录。"
---

环境型评测的可信度，取决于一次 rollout 的状态管理与失败归因，而不只取决于最后的 pass/fail。

{{< diagram src="diagrams/03-eval-run.html" title="评测运行生命周期" caption="每次 attempt 从相同快照开始；环境失败不能被误计为 agent 失败。" >}}

## 必须区分的三种失败

- **Task failure**：环境正常，agent 的最终状态未通过 verifier。
- **Infrastructure failure**：镜像、pod、网络、依赖或 sandbox 出错；它不是 agent 能力证据。
- **Invalid / flaky run**：重试策略耗尽或任务本身不可稳定复现，需要从有效样本中单独处理。

## 结果报告至少应包括

- agent 与 harness 版本；
- 任务、镜像与 verifier 版本；
- seed、attempt 数、token、墙钟时间、CPU/RAM 与网络规则；
- 聚合规则与 infrastructure-failure policy。

没有这张实验合同，一个百分比分数不足以形成可靠比较。
