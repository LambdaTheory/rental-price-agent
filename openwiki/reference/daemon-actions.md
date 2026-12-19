---
type: reference
title: Daemon 动作参考
description: 汇总 rental-price-agent daemon 的 JSON 动作、输入字段、返回状态与当前页操作约束，以及 legacy 单次调用可用动作。
tags: [reference, daemon, api, actions, playwright]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T19:32:28.132Z
sources:
  - id: openwiki-source-89afd25576d2ad5a48ad979e
    resource: repo://scripts/playwright-runner.js
generated: { by: "claude-code", at: "2026-12-19T19:32:28.132Z" }
---

# Daemon 动作参考

## 调用方式

daemon 启动后监听 `127.0.0.1:<port>`。每个请求都是 JSON，必须带 `X-Rental-Agent-Token`（值来自 `.daemon.token`）。

```bash
# 通过 CLI 发送（stdin 或 --file）
echo '{"action":"read","productId":"761"}' | node scripts/playwright-runner.js daemon send
node scripts/playwright-runner.js daemon send --file cmd.json

# 或直接 POST
curl -X POST http://127.0.0.1:9223 \
  -H "X-Rental-Agent-Token: $(cat .daemon.token)" \
  -H "Content-Type: application/json" \
  -d '{"action":"ping"}'
```

除 `ping` 外，动作会确保浏览器已初始化并尝试保持登录。返回体始终包含 `status`，常见值为 `ok` / `partial` / `error` / `unknown`。

## 动作与契约

| 动作 | 主要输入 | 返回要点 |
|---|---|---|
| `ping` | — | `{status:"ok", pong:true}`；不触发浏览器 |
| `login` | — | `alreadyLoggedIn` 或 `loggedIn`；失败返回 `error` |
| `navigate` | `productId` | 打开商品详情页 |
| `read` | `productId`, `fields?` | `specs`、`values`（按 specId 分组）、`warnings`、`missingFields`、读取计数 |
| `apply` | `productId`, `changesFile` | 导航后填表；`applied` / `failures` |
| `apply-current` | `changesFile`, `allowCurrentPage`, `expectedProductId` | 当前页填表；页面商品不匹配则 `error` |
| `submit` | — | `submitted`、`detail`；无法确认时 `unknown` |
| `spec-discover` | `productId?` | `dimensions`（维度与条目） |
| `spec-add-item` | `productId?`, `specDimId`, `itemTitle` | 在当前表单新增条目，不刷新 |
| `spec-add-and-refresh` | `productId` 或 `allowCurrentPage`+`expectedProductId`；`specDimId`, `itemTitle` | 原子执行预检→添加→刷新→后检，返回新 `specs` / `values` |
| `spec-remove-item` | `productId` 或当前页约束；`specDimId` | 删除该维度最后一个条目 |
| `spec-remove-dim` | `productId` 或当前页约束；`specDimId` | 删除维度 |
| `spec-refresh` | `productId` 或当前页约束 | 刷新规格项目表，返回行数 |
| `tenancy-set` | `productId` 或当前页约束；`days`（逗号分隔） | 设置租期、刷新并返回新 `specs` / `values` |
| `delist` | `productId` | 确认下架对话框并复查商品已不可见 |
| `copy` | `productId` | 成功返回 `newProductId`；无法确认时 `unknown` 且不可自动重试 |
| `platform-search` | `keyword` | 平台列表搜索结果、`excluded` 与过滤原因 |
| `batch-read` | `productIds[]`, `fields?` | 最多 3 个标签页分批读取，返回 `results` / `errors` / `warnings` |

## 当前页操作约束

`apply-current`、`tenancy-set`、`spec-add-and-refresh`、`spec-refresh`、`spec-remove-item`、`spec-remove-dim` 支持“不导航、直接在当前页操作”，但必须同时满足：

- `allowCurrentPage: true`，且提供 `expectedProductId`；
- 当前 URL 中的 `id` 参数与 `expectedProductId` 一致，否则返回 `error`。

若提供 `productId`，动作会先导航到该商品详情页；若未提供且未允许当前页，则直接报错。

这些约束的原因是规格项/租期属于表单级变更：在点击“保存商品”前只存在于当前页面，重新导航会丢失未保存内容。

## 返回状态语义

- `read`：显式请求 `fields` 时，选择器缺失或元素找不到会让结果变为 `partial` 或 `error`，并在 `missingFields` / `warnings` 中给出字段级原因；未显式请求字段时，缺失项按警告处理。
- `apply` / `apply-current`：没有任何字段成功写入时为 `error`；部分成功或存在失败项时为 `partial`。调用方在非 `ok` 时不得继续提交。
- `submit`：`ok` 表示检测到跳转或成功提示；`error` 表示保存按钮缺失等明确失败；`unknown` 表示无法确认，需要回读验证。
- `spec-add-and-refresh`：失败响应带 `step`（如 `spec-precheck`、`spec-add-item`、`spec-refresh`、`spec-postcheck`），便于定位是哪一步失败。
- `copy`：无法确认新商品 ID 时返回 `status:"unknown"`、`sideEffectPossible:true`、`retrySafe:false`；复制可能已成功，禁止自动重试。
- `delist`：只有确认对话框被实际点击且复查不到商品时才返回 `ok`。

## Legacy 单次调用

```bash
node scripts/playwright-runner.js <action> [args...]
```

支持的动作：`login`、`navigate <productId>`、`read <productId> [fields...]`、`apply <productId> <changes.json> [--submit]`、`submit`、`verify <productId> <changes.json>`、`screenshot [label]`、`delist <productId>`、`copy <productId>`、`platform-search <keyword>`、`batch-read <ids>`（逗号分隔）。

legacy 模式每次启动独立浏览器，执行一个动作后关闭；不共享 daemon 的持久会话与串行队列。

## 相关页面

- [架构与组件](../architecture/overview.md)
- [改价工作流（单商品与批量）](../workflows/price-change.md)
- [运行、配置与安全边界](../operations/runtime-and-config.md)
