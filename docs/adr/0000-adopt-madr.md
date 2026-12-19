---
status: proposed
date: 2026-12-20
deciders: []
consulted: []
informed: []
---

# 采用 MADR 4 记录架构决策

## 背景与问题

本仓库此前没有 ADR：README、SKILL.md 与 references/process.md 记录了用法和流程，但影响架构、对外契约或长期约束的取舍没有独立、可索引的记录。本仓是个人仓（`Newoahil/rental-price-agent`）；按 Mylords ADR-0021，项目记忆应随仓库走，因此需要一种跟仓库一起 clone、可 diff、零外部服务的决策格式。

## 决策驱动

- 决策跟着仓库走，clone 即得，不依赖外部服务。
- 只用 Markdown，不引入运行时依赖。
- 编号稳定；接受后不改正文，用新 ADR 取代旧 ADR。
- 与所有者现有仓库的 MADR 4 约定保持一致，降低跨仓理解成本。

## 备选方案

- MADR 4
- Nygard 模板
- 继续使用自由格式笔记

## 决策结果

Chosen option: "MADR 4"，因为它用 Markdown + frontmatter 表达状态、日期、决策者与取舍，文件即记录；编号与索引可以人工维护，不需要额外工具。

本 ADR 为格式采用记录，状态先记为 `proposed`，由仓库所有者确认后改为 `accepted`。`0000` 固定用于记录格式本身，后续 ADR 从 `0001` 起。

### 后果

- 好，因为人和 agent 都能读写，diff 清楚。
- 好，因为与个人仓既有的 `docs/adr/` 约定一致。
- 代价，因为索引需要手工更新；本仓停更期间不引入 `tools/adr.mjs` 之类的自动化。

## 备选方案权衡

### Nygard 模板

- 好，因为更短。
- 差，因为缺少结构化的备选方案与后果字段，跨仓一致性较差。

### 自由格式笔记

- 好，因为零成本。
- 差，因为无法稳定编号、索引和 supersede，agent 难以可靠读取。

## 更多信息

- 格式说明：<https://adr.github.io/madr/>
- 索引与约定：[README.md](README.md)
- 项目记忆归属：Mylords ADR-0021《非个人名下的仓库不提交我们生成的项目记忆》（个人仓记忆在仓库内）
