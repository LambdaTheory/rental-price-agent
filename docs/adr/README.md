# 架构决策记录（ADR）

> 采用 [MADR 4](https://adr.github.io/madr/)；文件名 `NNNN-short-title.md`；`0000` 留给「采用 MADR」。
> 状态：`proposed` 起稿，所有者确认后改 `accepted`；接受后不改正文，用新 ADR supersede。
> 本仓库为个人仓（`Newoahil/rental-price-agent`）。按 Mylords ADR-0021，项目记忆随仓库走：本目录、根 `AGENTS.md`、`openwiki/` 都是仓库内正本，随 PR 提交。

## 现状审计（2026-12-20）

基线：`main` 分支 `30c3217 Initial commit`。本仓已停更（最后提交 2026-06-25），本轮只做最小治理补齐。

### 盘点结果（改动前）

| 项目 | 现状 | 影响 |
|---|---|---|
| `docs/adr/` | 不存在 | 没有决策索引；新决策无处安放 |
| `openwiki/` | 不存在 | 没有架构/流程/运维入口 |
| 根 `AGENTS.md` | 不存在 | agent 协作与记忆归属无仓库内约定 |
| CI | 无 `.github/workflows/`；`package.json` 无 `test` 脚本 | 合并前没有自动门禁，只能人工验证 |
| 既有文档 | `README.md`（使用说明）、`SKILL.md`（Agent 工作流）、`references/process.md`（15 步流程） | 内容存在，但三者之间没有索引互通 |
| 回归测试 | `scripts/run-tests.sh` | 硬编码旧绝对路径与旧 Node 路径，依赖已启动 daemon 和真实商品 761/763；当前不能直接运行 |
| 配置 | `config.example.json`；`config.json`、`.env`、`tasks/` 已被忽略 | 凭据与运行产物不入库，基线正确 |
| 历史决策 | 仅一个 initial commit，没有可迁移的 ADR | 本轮不追溯、不重构历史决策 |

### 最小补齐（本 PR）

| 项 | 文件 | 说明 |
|---|---|---|
| ADR 入口与索引 | `docs/adr/README.md`（本文件） | 审计、补齐清单、索引、约定与验证方式 |
| ADR 模板 | `docs/adr/template.md` | MADR 4 最小模板 |
| 格式采用记录 | `docs/adr/0000-adopt-madr.md` | `0000` 固定记录「采用 MADR」 |
| OpenWiki | `openwiki/` | 中文首版：quickstart、架构、流程、运维、Daemon 动作参考；由 OpenWiki 初始化生成 |
| 仓库协作约定 | `AGENTS.md` | 停更状态、记忆归属、文档入口、变更与验证规则；保留 OpenWiki 受管区块 |
| 顶层入口 | `README.md` | 增加停更状态与「文档与治理」入口，架构树补充 `docs/adr/` 与 `openwiki/` |
| 可选自动化隔离 | `.gitignore` | 忽略 OpenWiki 生成的定时更新 workflow 与本地 `.run.json`，避免停更仓每天自动跑 |

### 未做与建议

- **不改业务代码**：`scripts/`、`config.example.json`、`package.json` 均未改动。
- **不启用定时更新**：OpenWiki 初始化会在 `.github/workflows/openwiki-update.yml` 生成每日更新 workflow；本仓已停更，默认忽略、不提交。若将来恢复维护并希望自动更新：移除 `.gitignore` 中对应忽略行，提交该 workflow，并配置仓库 secret `ANTHROPIC_API_KEY`；否则保持忽略。
- **不追溯历史 ADR**：本仓没有可考证的历史决策记录，本轮不补写、不猜测。
- **测试脚本待修**：`scripts/run-tests.sh` 的硬编码路径需在恢复开发时修复；运行前必须获得所有者授权，且只能使用回归商品 `761`。
- **无 CI 的验证方式**：见文末「验证」；本轮不新增业务 CI。

## 索引

<!-- adr-index:start -->
| ADR | 标题 | 状态 | 日期 |
|---|---|---|---|
| [0000](0000-adopt-madr.md) | 采用 MADR 4 记录架构决策 | proposed | 2026-12-20 |
<!-- adr-index:end -->

## 约定

- 什么算决策：影响架构、对外契约、数据/权限边界、长期约定或不可逆取舍；执行细节不写。
- agent 只起草 `proposed`；所有者确认后才改 `accepted`。
- 接受后原文不动；改变决定时新增 ADR，旧 ADR 标 `superseded` 并回链。
- 文件名使用 `NNNN-short-title.md`，编号连续；`0000` 固定为格式采用记录。
- 新建 ADR：复制 `template.md`，填写 frontmatter 与正文，然后更新本文件的索引表。
- 架构/依赖/运行方式变化后，按 `AGENTS.md` 的约定与 `openwiki/quickstart.md` 的导航刷新 Wiki；本仓停更期间不强制。

## 验证

本仓没有 CI，文档/索引类改动采用以下人工检查：

```bash
# 1. 改动范围：应只有文档、索引、AGENTS.md、README.md 与 .gitignore
git diff --stat origin/main...HEAD
git diff --name-only origin/main...HEAD -- scripts config.example.json package.json

# 2. Markdown 相对链接存在性（在仓库根运行）
#    对 docs/ 与 openwiki/ 中的相对链接逐个检查目标文件是否存在。

# 3. 未改脚本仍可解析（可选，证明业务脚本未被破坏）
node --check scripts/playwright-runner.js
node --check scripts/batch-runner.js
node --check scripts/diff-generator.js
node --check scripts/mirror-search.js
node --check scripts/task-store.js
node --check scripts/init.js

# 4. OpenWiki 生成结果
#    本次由 OpenWiki 生命周期完成，openwiki_finish 返回 complete；
#    详见 openwiki/index.md 与 openwiki/.last-update.json。
```

真实平台验证（登录、读商品、写商品）不在本轮范围；如未来需要，必须由所有者授权并使用回归商品 `761`。
