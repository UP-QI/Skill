---
name: research-submit
description: "【科研】【学术研究·阶段7 审稿投稿包】投稿前模拟审稿、多视角预审、逐条回复审稿意见、写response/rebuttal、返修说明、选目标期刊、写cover letter、准备投稿材料清单、引用存在性核验、AI使用说明。用户说模拟审稿、回复审稿人、返修、投哪个期刊、cover letter、投稿时用。"

allowed-tools: Read Bash
agent_created: true
---

# 审稿投稿包（预审 → 返修 → 选刊 → 投稿）

## 何时用

用户要"投稿前自审、模拟审稿、回复审稿意见、写返修说明、选期刊、写 cover letter、备投稿材料"时。学术流程阶段 7。总入口 `../academic-research/SKILL.md`。

## 子任务 → 底层技能

先 Read 对应技能 `SKILL.md`。根目录 `~/.workbuddy/skills/`。

| 用户想做 | 调用技能 | 路径（相对 skills 根） |
| --- | --- | --- |
| 投稿前模拟审稿、评创新性有效性、提主要次要意见 | `nature-reviewer` | `02-读文献与统计-nature-skills/nature-reviewer/SKILL.md` |
| Paper 多视角模拟评审、预审、盲审模拟 | `paper-review` | `06-选题到投稿-paper-tutor/paper-review/SKILL.md` |
| 证据 bounded 的同行评议草稿 | `peer-review` | `01-文献检索与科研工具-scientific-agent-skills/peer-review/SKILL.md` |
| 写 response、返修信、marked-manuscript、LaTeX 修订包 | `nature-response` | `02-.../nature-response/SKILL.md` |
| 逐点回复审稿意见、写 rebuttal、定返修计划 | `paper-response-to-reviewers` | `03-写论文改论文-polish/paper-response-to-reviewers/SKILL.md` |
| 按意见改正文返修 | `paper-revise` | `06-.../paper-revise/SKILL.md` |
| 选目标期刊（挑战/目标/保底） | `journal-recommender` | `07-选期刊-journal-recommender/journal-recommender/SKILL.md` |
| 写投稿信 cover letter | `paper-cover-letter` | `03-.../paper-cover-letter/SKILL.md` |
| 投稿材料清单、期刊投稿要求 | `paper-submit` | `06-.../paper-submit/SKILL.md` |
| 引用存在性核验、查撤稿 | `paper-verify` | `06-.../paper-verify/SKILL.md` |
| 参考文献格式核对 | `citation-management` | `01-.../citation-management/SKILL.md` |
| AI 使用说明/披露声明 | `paper-disclose` | `06-.../paper-disclose/SKILL.md` |
| 按期刊模板排版 | `venue-templates` | `01-.../venue-templates/SKILL.md` |

## 推荐工作流

1. **投稿前预审**：`nature-reviewer` 或 `paper-review` 模拟一轮，先自己把漏洞补掉。
2. **选刊**：`journal-recommender` 按主题、创新性、被引匹配置 3 档期刊。
3. **备材料**：`paper-submit` 出清单，`paper-cover-letter` 写投稿信，`paper-verify` + `citation-management` 核验引用。
4. **收到审稿意见**：`paper-response-to-reviewers` 或 `nature-response` 逐条回复，正文改动用 `paper-revise`。
5. **再投**：回到第 1 步复核。

## 项目背景

机械工程，风机叶片防雷接闪器方向。选刊优先考虑风电/可再生能源、机械设计、无人机应用、可靠性工程类期刊。`nature-response` 的返修包保留原文标记，回复务必逐条对应审稿意见编号，不遗漏次要意见。

## 上下文纪律

一次调用 1 个底层技能；回复审稿人时先通读全部意见再动笔，态度克制、逐条对位、改动有据。
