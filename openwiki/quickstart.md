---
type: quickstart
title: 快速开始与导航
description: rental-price-agent 的定位、最短可用路径与 OpenWiki 导航；本仓库已停更，内容只描述当前实现。
tags: [quickstart, navigation, playwright, rental, price-change]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T19:48:46.507Z
sources:
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-f13fa71afc75f3198391102c
    resource: repo://scripts/batch-runner.js
  - id: openwiki-source-d88307563fe5c6daa03faa45
    resource: repo://scripts/mirror-search.js
  - id: openwiki-source-47db2af5ddfc1909ac6b883e
    resource: repo://SKILL.md
generated: { by: "claude-code", at: "2026-12-19T19:48:46.507Z" }
---

# 快速开始与导航

## 这是什么

rental-price-agent 是一个基于 Playwright 的 Agent Skill，用来在没有 API 的 SaaS 租赁后台完成商品价格、库存和规格的批量修改。能力包括单商品改价、批量改价、规格管理、租期管理，以及操作记录、变更报告和回滚。

**状态：本仓库已停更（最后提交 2026-06-25）。** 本 Wiki 只描述仓库内现有实现，不代表仍在维护，也不代表已对生产平台做过验证。

## 运行前提

- Node.js 18+
- Chromium（`init.js` 会检查 Playwright，缺失时尝试安装）
- `config.json`（从 `config.example.json` 复制）与 `.env` 凭据

## 最短路径（只读）

```bash
# 1. 环境自检（Node / Playwright / 配置 / 连通性）
node scripts/init.js

# 2. 如 config.json 尚未生成，先复制模板并填写 .env
#    SAAS_USERNAME=...
#    SAAS_PASSWORD=...
#    MIRROR_API_KEY=...

# 3. 启动 daemon
node scripts/playwright-runner.js daemon start

# 4. 只读一个商品（回归测试固定用商品 761）
echo '{"action":"read","productId":"761"}' > cmd.json
node scripts/playwright-runner.js daemon send --file cmd.json

# 5. 停止 daemon
node scripts/playwright-runner.js daemon stop
```

`read` 是只读动作，适合先确认登录、选择器和页面结构。真实改价必须走“读取 → diff 预览 → 用户明确确认 → 填写 → 保存 → 回读验证”，不能跳过预览直接提交。

## 批量改价的最短路径

```bash
node scripts/mirror-search.js batch-spec ipod > batch.json
# 编辑 batch.json，填入目标价格
node scripts/batch-runner.js preview batch.json     # 展示全部 diff，不写平台
node scripts/batch-runner.js execute batch.json     # 用户确认后执行
node scripts/batch-runner.js status
# 等待约 5 分钟后再延迟验证
node scripts/batch-runner.js delayed-verify tasks/batches/<state>.json
node scripts/mirror-search.js writeback-state tasks/batches/<state>.json
```

批量 spec 里如果含 `tenancySet` 或 `specAddItems` 这类表单级 setup，`preview` 会被阻断；`execute` 也需要显式的 `confirmFormSetupWithoutPreview`。详见[改价工作流](workflows/price-change.md)。

## 页面导航

| 页面 | 回答什么问题 |
|---|---|
| [架构与组件](architecture/overview.md) | 各脚本的职责、daemon/legacy 两种模式、数据如何在组件间流动 |
| [改价工作流（单商品与批量）](workflows/price-change.md) | 15 步单商品流程、批量 preview/execute/verify/rollback、表单级变更的安全闸门 |
| [运行、配置与安全边界](operations/runtime-and-config.md) | 配置字段、凭据、daemon 生命周期、规则阈值、受保护商品、失败处理与测试现状 |
| [Daemon 动作参考](reference/daemon-actions.md) | 每个 JSON 动作的输入、返回状态和当前页约束 |

## 必须遵守的安全边界

- 回归测试只能使用商品 `761`；不要替换成其他真实商品。
- 写操作前必须预览并等待用户明确确认；`apply` / `apply-current` 非 `ok` 时不得提交。
- 保存后必须回读验证；延迟验证通过前不得回写镜像。
- 名称以 `MQ` 开头或含 `0.01` / `0.1` 链接价的商品会被过滤，不要静默重新加入。
- 复制商品无法确认新 ID 时返回 `unknown`，禁止自动重试。
- 凭据只放在不入库的 `.env` 或环境变量中，不提交 `config.json`、`.env`、`tasks/`。

## 仓库治理

本仓库是个人仓（`Newoahil/rental-price-agent`）。按 Mylords ADR-0021，项目记忆随仓库走；本轮治理只补文档与索引，不改业务代码：

- [`AGENTS.md`](../AGENTS.md)：协作约定、停更状态与变更验证规则
- [`docs/adr/README.md`](../docs/adr/README.md)：架构决策记录索引（MADR 4）与本次治理审计
- [`openwiki/index.md`](index.md)：本 Wiki 首页
