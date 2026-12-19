---
type: architecture
title: 架构与组件
description: 说明 rental-price-agent 的 daemon 浏览器引擎、批量编排、diff 与规则校验、镜像客户端和任务存储的职责边界与数据流。
tags: [architecture, daemon, playwright, batch, configuration]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T19:32:28.132Z
sources:
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-f13fa71afc75f3198391102c
    resource: repo://scripts/batch-runner.js
  - id: openwiki-source-cdb4f253f66421959d704440
    resource: repo://scripts/diff-generator.js
  - id: openwiki-source-02ce602de855961433c11f69
    resource: repo://scripts/lib/config-loader.js
  - id: openwiki-source-750931af34782721d11c8232
    resource: repo://scripts/lib/rule-checker.js
  - id: openwiki-source-d88307563fe5c6daa03faa45
    resource: repo://scripts/mirror-search.js
  - id: openwiki-source-89afd25576d2ad5a48ad979e
    resource: repo://scripts/playwright-runner.js
generated: { by: "claude-code", at: "2026-12-19T19:32:28.132Z" }
---

# 架构与组件

## 定位与核心原则

rental-price-agent 是一个 Agent Skill：面对没有 API 的 SaaS 租赁后台，用 Playwright 浏览器自动化完成商品价格、库存和规格的读写。核心原则是 **镜像数据只用于定位，当前值与最终验证必须来自 SaaS 详情页**（`SKILL.md` 的 Core Principle；`references/process.md` 的数据源规则）。

本仓库已停更（最后提交 2026-06-25），本页描述的是仓库内现有实现，不代表仍在维护或已对生产平台验证。

## 组件与职责

| 组件 | 职责 | 关键边界 |
|---|---|---|
| `scripts/playwright-runner.js` | 浏览器引擎；daemon 与 legacy 两种调用方式；登录、读取、写入、规格、租期、下架、复制、平台搜索、批量读取 | 唯一持有 Playwright 浏览器上下文；daemon 串行处理命令 |
| `scripts/batch-runner.js` | 多商品编排；`preview` / `execute` / `resume` / `status` / `delayed-verify` / `report` / `rollback` | 不直接操作浏览器，只向 daemon 发命令；状态落盘到 `tasks/batches/` |
| `scripts/diff-generator.js` | 把当前值与用户意图做 diff，调用规则校验，生成变更预览与 `changes_*.json` | 只读文件和规则，不写 SaaS |
| `scripts/lib/rule-checker.js` | 价格上下限、库存非负、单次变动百分比阈值 | 被 diff 与批量预览共用 |
| `scripts/mirror-search.js` | 镜像 API 搜索、批量详情、生成批量 spec、延迟验证后的回写 | 镜像只用于定位；回写要求 `delayed_verified` 状态 |
| `scripts/lib/config-loader.js` | 读取 `config.json`，解析 `${ENV_VAR}`，可选加载 `.env` | 凭据不进入仓库 |
| `scripts/task-store.js` | JSON 文件式操作日志：任务、状态、证据 | 审计记录，不是 SaaS 当前值真源 |
| `scripts/init.js` | 检查 Node、Playwright、配置与 SaaS/镜像连通性 | 只做环境自检 |

## 运行时数据流

```text
用户 / Agent
   │  JSON 命令
   ▼
playwright-runner daemon  ──HTTP 127.0.0.1 + token──▶  Playwright 浏览器
   ▲                                                   │
   │  read / apply / submit / verify                   ▼
batch-runner ──▶ tasks/batches/*_state.json        SaaS 后台页面
   │
   ├── diff-generator ──▶ tasks/changes_*.json
   ├── mirror-search  ──▶ 镜像 API（定位 / 回写）
   └── task-store     ──▶ tasks/_index.json + tasks/task_*.json
```

daemon 通过持久化浏览器上下文 `.browser-data/` 复用登录会话；首次非 `ping` 命令触发浏览器惰性初始化。除 `ping` 外的命令进入同一个 Promise 队列串行执行，避免多个页面操作互相踩踏。legacy 模式则每次启动浏览器、执行一个动作后关闭，适合简单的一次性操作。

## 状态与并发

- daemon 在 `127.0.0.1` 监听，端口写入 `.daemon.port`，PID 写入 `.daemon.pid`，访问令牌写入 `.daemon.token`；每个请求必须携带 `X-Rental-Agent-Token`。
- 批量执行按商品串行处理，状态文件记录 `completed`、`verifyFailed`、`failed`、`current` 和总状态；失败商品可由 `resume` 跳过已完成项继续。
- 规格项与租期属于 **表单级变更**：在点击“保存商品”前只存在于当前页面。因此 `tenancy-set`、`spec-add-and-refresh` 等原子动作会在同一次调用里修改结构、刷新并回读新值；后续 `apply-current` 必须留在同一页面。
- 返回状态使用 `ok` / `partial` / `error` / `unknown` / `verify_failed` 等语义；`unknown` 表示副作用可能已发生但无法确认，调用方不得自动重试（典型如复制商品）。

## 数据源与记录边界

- 镜像数据库用于搜索、ID 定位和候选展示，不能作为当前价格/库存或最终验证依据。
- SaaS 详情页负责读取实时值、修改前基线和修改后回读。
- `tasks/` 下的任务、变更文件和批量状态是操作审计与恢复材料，不是平台真值；该目录被 `.gitignore` 忽略。
- `config.json` 与 `.env` 同样不入库，由 `config.example.json` 复制并按需填写。

## 相关页面

- [快速开始与导航](../quickstart.md)
- [改价工作流（单商品与批量）](../workflows/price-change.md)
- [Daemon 动作参考](../reference/daemon-actions.md)
- [运行、配置与安全边界](../operations/runtime-and-config.md)
