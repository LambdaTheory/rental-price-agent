---
type: operations
title: 运行、配置与安全边界
description: 说明 rental-price-agent 的环境初始化、config.json 与 .env 凭据、daemon 生命周期与令牌、规则阈值、受保护商品过滤、失败处理与回滚。
tags: [operations, configuration, security, daemon, verification]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T19:32:28.132Z
sources:
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-66da4785da1203bc6d3fe393
    resource: repo://config.example.json
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-f13fa71afc75f3198391102c
    resource: repo://scripts/batch-runner.js
  - id: openwiki-source-4899c94a477617f5ca562a0f
    resource: repo://scripts/init.js
  - id: openwiki-source-02ce602de855961433c11f69
    resource: repo://scripts/lib/config-loader.js
  - id: openwiki-source-750931af34782721d11c8232
    resource: repo://scripts/lib/rule-checker.js
  - id: openwiki-source-d88307563fe5c6daa03faa45
    resource: repo://scripts/mirror-search.js
  - id: openwiki-source-89afd25576d2ad5a48ad979e
    resource: repo://scripts/playwright-runner.js
  - id: openwiki-source-139b698785417c0b4c884c72
    resource: repo://scripts/run-tests.sh
generated: { by: "claude-code", at: "2026-12-19T19:32:28.132Z" }
---

# 运行、配置与安全边界

## 环境初始化

运行前提是 Node.js 18+、Playwright 与 Chromium；`node scripts/init.js` 会依次检查 Node 版本、Playwright 是否可加载（缺失时尝试安装）、`config.json` 是否存在（缺失时从 `config.example.json` 复制），然后对 SaaS 与镜像 API 做连通性探测。配置中的占位符（如 `<YOUR_SAAS_URL>`）或空值会被列为不完整项。

初始化只做自检，不会登录或修改任何商品。

## 配置与凭据

`config.json` 由 `config.example.json` 复制而来，主要分区：

| 分区 | 内容 |
|---|---|
| `saas` | 平台地址、登录地址、商品详情/列表 URL 模板、账号密码占位符 |
| `selectors` | 登录、商品字段、规格表的 DOM 选择器；商品字段选择器支持 `{specId}` 占位 |
| `rules` | 价格上下限、库存下限、最大变动百分比等业务阈值 |
| `browser` | Chrome channel、headless、视口、slowMo |
| `mirror` | 镜像 API 地址与密钥 |
| `taskStorage` | 任务记录目录，默认 `./tasks` |

`config-loader` 读取 `config.json` 时会把 `${ENV_VAR}` 替换为环境变量，并在 `.env` 存在时逐行加载其中的键值（已存在的环境变量优先）。因此 `config.json` 可以只写 `${SAAS_USERNAME}`、`${SAAS_PASSWORD}`、`${MIRROR_API_KEY}`，真实凭据放在不入库的 `.env` 或系统环境变量里。

`config.json`、`.env*`、`.browser-data/`、`.daemon.*` 和 `tasks/` 都在 `.gitignore` 中，不应提交。仓库只保留 `config.example.json`。

## 规则字段的真实执行范围

当前代码实际执行的 `rules` 字段只有四个：`maxPrice`、`minPrice`（作用于租金及市场价/押金/采购价/成本价/尾款等价格类字段）、`minStock`（库存不能为负）和 `maxChangePercent`（超过阈值产生 `warn`，不阻断）。这些校验由 `lib/rule-checker.js` 提供，被单商品 diff 和批量预览共用。

`config.example.json` 中还有 `confirmOnMultipleMatch`、`immediateVerify`、`delayedVerifyMinutes`、`maxBatchSize` 等字段，但当前脚本没有读取它们；它们是模板/文档约定，不应被当作运行时保障。延迟验证的 5 分钟等待由操作者按 `references/process.md` 执行，代码不会自动计时。

## Daemon 生命周期与访问控制

```bash
node scripts/playwright-runner.js daemon start [--port=9223]
node scripts/playwright-runner.js daemon send --file cmd.json
node scripts/playwright-runner.js daemon stop
```

- daemon 只绑定 `127.0.0.1`，启动时生成或复用 `.daemon.token`，把 PID 和端口写入 `.daemon.pid` / `.daemon.port`。
- 每个 HTTP 请求都必须带 `X-Rental-Agent-Token`，否则返回 403。
- 浏览器首次收到非 `ping` 命令时惰性启动，使用 `.browser-data/` 持久化上下文复用登录会话；命令串行执行。
- `daemon stop` 先发送 `ping`，再对记录的 PID 发送 `SIGTERM`，必要时在 Windows 上回退到 `taskkill /F`，最后删除 PID/端口/令牌文件。

legacy 单次调用模式（如 `read 761`）会为每个动作单独启动并关闭浏览器，适合一次性的简单操作，不共享 daemon 的会话与队列。

## 受保护商品过滤

搜索类动作会排除两类商品，并在 `excluded` 中给出原因：

- 商品名称以 `MQ` 开头（大小写不敏感）：由专人维护，不得进入自动生成的批量 spec。
- 链接价商品：镜像 SKU 或平台列表行中出现 `0.01` 或 `0.1` 价格，视为链接/占位商品。

镜像的 `batch-spec` 与 SaaS 的 `platform-search` 各自实现同一组规则；被排除的商品不应被静默重新加入，除非用户明确要求覆盖。

## 失败处理与回滚

- `apply` / `apply-current` 返回非 `ok` 时停止，绝不提交半填表单。
- `submit` 返回 `error` 标记商品失败；返回 `unknown` 时仍做回读验证，但保留警告。
- 即时回读不一致标记 `verify_failed`；失败项不自动重试，需人工处理或回滚。
- 复制商品若无法确认新商品 ID，返回 `unknown` 且 `sideEffectPossible: true`、`retrySafe: false`，不得自动重试。
- 下架必须实际确认对话框并通过“商品不再可见”的复查，否则视为失败。
- 批量执行支持 `stopOnError`；失败与验证失败分别记录，`resume` 跳过已完成商品。
- `rollback` 先用历史 `currentValues` 生成反向变更预览，只有 `rollback --confirm <state>` 才执行，执行后再回读核对。
- 镜像回写只允许 `delayed_verified` 且无 `failed` / `verifyFailed` 项的批次。

## 测试与验证现状

仓库没有业务 CI，`package.json` 只声明 `playwright` 依赖，没有 `test` 脚本。`scripts/run-tests.sh` 是历史回归脚本，但硬编码了旧的绝对路径（旧 skill 目录与旧的 Node 可执行文件路径），并依赖已启动的 daemon 和真实商品 `761` / `763`；在当前仓库直接运行前必须先改路径，且只能在明确授权下对测试商品执行。本仓库已停更，治理类改动采用人工检查（Markdown 链接、`git diff` 范围、脚本语法检查）验证，不声称跑过真实平台操作。

## 相关页面

- [架构与组件](../architecture/overview.md)
- [快速开始与导航](../quickstart.md)
- [改价工作流（单商品与批量）](../workflows/price-change.md)
