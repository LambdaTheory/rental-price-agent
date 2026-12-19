# AGENTS.md

rental-price-agent 的仓库级协作约定。本文件只在本仓库内生效，补充全局规则。

## 项目状态

- 本仓库已停更（最后提交 2026-06-25）。除明确的治理/文档任务外，不改业务代码。
- 回归测试只能使用商品 `761`；不要替换成其他真实商品，也不要未授权对真实商品执行写操作。

## 记忆归属

- 本仓库为个人仓（`Newoahil/rental-price-agent`）。按 Mylords ADR-0021，项目记忆随仓库走，随 PR 提交。
- 决策写入 `docs/adr/NNNN-short-title.md`（MADR 4），并更新 `docs/adr/README.md` 的索引。
- 架构或运行方式变化后刷新 `openwiki/`；停更期间不强制。

## 文档入口

- `README.md` — 能力、快速开始、架构树
- `SKILL.md` — Agent 工作流与安全规则
- `references/process.md` — 15 步改价流程
- `docs/adr/README.md` — ADR 索引、治理审计与验证方式
- `openwiki/quickstart.md` — Wiki 导航

## 变更与验证

- 文档/索引改动：检查相对链接、`git diff` 范围，确保未触碰 `scripts/`、`config.example.json`、`package.json`。
- 脚本改动（需明确授权）：先 `node --check`，再在回归商品 `761` 上验证；没有 CI，验证结果写进 PR。
- 不提交 `config.json`、`.env`、`tasks/`、`.browser-data/`。

<!-- OPENWIKI:START -->

## OpenWiki

This repository has a generated `openwiki/` evidence index. It is optional just-in-time context, not required startup reading.

- Do not enumerate, preload, or search wikis at task start. Use retrieval when the user asks for it, when unfamiliar architecture or dependency behavior materially affects the task, or when source inspection leaves an important uncertainty. Stop once the question is grounded.
- When those conditions apply and OpenWiki retrieval tools are available, use `openwiki_search` for just-in-time context and `openwiki_read` for the relevant complete sections. If search returns `workspace_required`, ask which listed workspace to use and retry with its ID.
- Use `openwiki_list_workspaces` or `openwiki_list_wikis` when workspace membership itself needs to be discovered.
- If the retrieval tools are unavailable, read `openwiki/quickstart.md` and follow its links to the relevant pages.
- Treat source code and tests as authoritative. A brief's unknowns and review items are verification gaps, not automatic requirements.
- Prefer the narrowest quiet validation that proves the changed behavior. Preserve complete failure output.

Use the repository's documented maintenance process to refresh generated pages after source changes. Check its configuration and completed runs before relying on automatic updates. Do not hand-edit generated OpenWiki pages unless explicitly asked; prefer updating source code/docs and letting OpenWiki regenerate.

<!-- OPENWIKI:END -->
