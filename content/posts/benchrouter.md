---
title: "BenchRouter：Benchmark 的 Docker 路由层"
date: 2026-07-15T10:40:00+08:00
draft: false
tags: ["LLM Evaluation", "Docker", "BenchRouter"]
categories: ["AI"]
author: "finger1517"
description: "用 manifest、bridge 与容器编排统一运行异构 benchmark。"
---

[BenchRouter](https://github.com/evolvent-ai/BenchRouter) 的定位是 benchmark execution router：它不试图改写原有 benchmark，而用 `YAML manifest + Docker + bridge script` 统一其注册、运行、日志与分数聚合。

{{< diagram src="diagrams/benchrouter.html" title="BenchRouter 架构图" caption="控制平面负责 Run/Job 编排，执行面通过容器与 bridge 运行原 benchmark。" >}}

## 执行模型

一次 benchmark 运行创建一个 Run，再拆为多个 task Job。Scheduler 负责按需构建镜像、受限并行执行容器、读取标准化 `result.json`，最后对 task 的 `overall` 取均值。复杂 benchmark 可以声明 `docker: true`，使用 DinD 在评测容器内启动数据库或 Web 应用。

## 优势与取舍

- 接入成本低：一个 benchmark 只需要 `benchmark.yaml`、`task.yaml` 和 bridge。
- 能容纳 WebArena、MCPMark、Toolathlon 等异构容器工作负载。
- 它不统一 agent trace、token/logprob 或 harness 语义；也不是分布式队列调度系统。
- DinD 在无 sysbox 时会使用 privileged container，适合受控基础设施，而非不可信多租户提交。
