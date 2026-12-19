---
type: workflow
title: 改价工作流（单商品与批量）
description: 串起 rental-price-agent 的读取、diff、人工确认、apply/submit、即时与延迟验证、镜像回写链路，并说明表单级结构变更的原子动作与安全闸门。
tags: [workflow, price-change, batch, verification, rollback]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T19:32:28.132Z
sources:
  - id: openwiki-source-2203945007521178c09ad8f0
    resource: repo://references/process.md
  - id: openwiki-source-f13fa71afc75f3198391102c
    resource: repo://scripts/batch-runner.js
  - id: openwiki-source-d88307563fe5c6daa03faa45
    resource: repo://scripts/mirror-search.js
  - id: openwiki-source-89afd25576d2ad5a48ad979e
    resource: repo://scripts/playwright-runner.js
  - id: openwiki-source-47db2af5ddfc1909ac6b883e
    resource: repo://SKILL.md
generated: { by: "claude-code", at: "2026-12-19T19:32:28.132Z" }
---

# 改价工作流（单商品与批量）

## 共同前提

- 任何写操作前都要先读取 SaaS 详情页的实时值；镜像数据只用于定位商品。
- 变更必须先以 diff 形式展示给用户，得到明确确认后才能填写和保存。
- 保存后必须回读验证；延迟验证通过后才允许回写镜像。
- 回归测试固定使用商品 `761`，不要替换成其他真实商品。

## 单商品流程（15 步参考）

`references/process.md` 把单商品改价拆成 15 步，核心链路如下：

```text
login
  → 解析用户意图（商品标识 + 字段目标）
  → 定位商品（MVP 直接给 productId；镜像查询尚未实现）
  → 打开详情页
  → 读取实时值（价格/库存/SKU 等）
  → 生成 diff 并套用规则
  → 展示 diff，等待用户明确确认
  → apply 填写表单
  → submit 保存
  → 立即回读验证
  → 记录任务与证据
  → 等待约 5 分钟后延迟验证
  → 最终报告（镜像回写仍属 Future）
```

其中第 3、15 步在 MVP 中是“直接给 ID”和“最终报告”；镜像查询与回写在 `references/process.md` 中标注为尚未实现。实际仓库里 `mirror-search.js` 已提供镜像搜索与回写能力，但单商品流程仍以详情页读取和回读为准。

## 表单级变更：规格与租期

规格项和租期是 **表单级变更**：它们只存在于当前页面，直到点击“保存商品”才提交；一旦导航或调用 `read`（会重新从服务器加载），未保存的修改就会丢失。因此：

- 使用原子动作 `spec-add-and-refresh` 或 `tenancy-set`，在同一次调用里修改结构、刷新并返回新的 `specs` / `values`。
- 直接用返回的 `values` 生成 diff，**不要**在结构变更后再调用 `read`。
- 填写变更时使用 `apply-current` 留在当前页（或 `allowCurrentPage: true` + `expectedProductId`），不要重新导航。
- 多个表单级步骤连续执行时，只有第一步可以按 `productId` 导航，后续步骤必须停留在当前未保存页面。

## 批量流程

```text
mirror-search.js batch-spec <keyword>   → 生成带镜像当前值的 spec
  → 编辑目标价格/字段
  → batch-runner.js preview <spec>      → 读取全部商品并展示 diff（dry run）
  → 用户确认整批变更
  → batch-runner.js execute <spec>      → 串行执行
  → batch-runner.js status              → 查看进度
  → 等待约 5 分钟（平台缓存/传播）
  → batch-runner.js delayed-verify <state>
  → mirror-search.js writeback-state <state>  → 仅在延迟验证通过后回写镜像
  → batch-runner.js report <state>      → 审计报告
```

### 批量 spec 结构

- `items[].productId` + `items[].fields`：逐商品的目标字段；`fields` 可以是扁平字段，也可以按 specId 嵌套。
- `shared.tenancySet` / `shared.specAddItems`：应用到所有商品的表单级 setup。
- item 级也接受 `tenancy` / `spec` / `setup` / `shared` / `sharedSetup` 等写法；item 级 `tenancySet` 覆盖全局值，item 级 `specAddItems` 按维度与全局值合并去重。
- `options.stopOnError`：遇到失败商品时停止后续执行。

### 表单级 setup 的安全闸门

- 只要任一商品合并后的 setup 含 `tenancySet` 或 `specAddItems`，`preview` 会为这些商品生成 `(setup)` 错误 diff 并以非零状态退出。原因是普通 diff 无法安全表示刷新后的规格结构；**旧结构的 diff 不能当作表单级 setup 的批准**。
- `execute` 同样拒绝含表单级 setup 的批次，除非显式设置 `options.confirmFormSetupWithoutPreview: true`；该选项只能在用户明确接受“当前无法预览表单级 setup”后使用。

### 执行状态与恢复

- 逐商品串行执行：setup（如需要）→ read（或使用表单返回值）→ apply/apply-current → submit → 回读验证。
- 批量状态写入 `tasks/batches/batch_*_state.json`，包含 `completed`、`verifyFailed`、`failed`、`current` 和整体状态。
- 整体状态可为 `completed`、`completed_with_mismatch`、`partial`、`stopped`；`resume` 读取最近状态并跳过已完成商品。
- `delayed-verify` 重新读取已完成商品并比对，状态更新为 `delayed_verified` 或 `delayed_verify_partial`。
- `rollback` 用批次记录的修改前 `currentValues` 生成反向变更，先预览；只有 `rollback --confirm <state>` 才真正执行，执行后再回读核对。

## 镜像未命中时的平台回退

只有镜像搜索返回 **零结果** 时才启用平台回退：

1. `platform-search` 用同一关键词查 SaaS 列表；
2. 排除 MQ 开头与链接价（0.01/0.1）商品；
3. 让用户从返回的 `id` / `name` / 行文本中选择；
4. 用 `batch-read` 读取详情页实时值；
5. 用结果构建批量 spec，继续 preview → 确认 → execute。

镜像结果“可能不完整”不触发回退；回退只针对零结果。

## 安全与审计要点

- apply/apply-current 非 `ok` 时停止，不提交半填表单。
- submit 返回 `error` 视为失败；返回 `unknown` 继续回读但保留警告。
- 回读不一致标记 `verify_failed`，不自动重试。
- 复制商品无法确认新 ID 时返回 `unknown` 且禁止自动重试。
- 下架必须确认对话框并复查商品已不可见。
- 镜像回写只允许 `delayed_verified` 且无 `failed` / `verifyFailed` 项的批次；直接从原始 spec 回写的命令已被禁用。

## 相关页面

- [架构与组件](../architecture/overview.md)
- [Daemon 动作参考](../reference/daemon-actions.md)
- [运行、配置与安全边界](../operations/runtime-and-config.md)
