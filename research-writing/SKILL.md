---
name: research-writing
description: "【科研】【学术研究·阶段4 写作润色包】写论文正文、逐段写初稿、改正文、润色中英互译、写摘要、全文风格校准、Markdown转LaTeX/Word/PDF、按GB/T7714排版。用户说帮我写论文、改这一段、润色、翻译、写摘要、转成Word时用。"

allowed-tools: Read Bash
agent_created: true
---

# 写作润色包（初稿 → 扩写 → 润色 → 摘要 → 排版）

## 何时用

用户要"写论文正文、扩写某段、润色翻译、写摘要、统一文风、转成 Word/LaTeX/PDF"时。学术流程阶段 4。总入口 `../academic-research/SKILL.md`。注意：搭大纲属于 `research-argument` 包，本包从有骨架后开始。

## 子任务 → 底层技能

先 Read 对应技能 `SKILL.md`。根目录 `~/.workbuddy/skills/`。

| 用户想做 | 调用技能 | 路径（相对 skills 根） |
| --- | --- | --- |
| 逐段写初稿、扩写、按大纲填内容 | `paper-draft` | `06-选题到投稿-paper-tutor/paper-draft/SKILL.md` |
| 写正文、重构论证、章节起草 | `nature-writing` | `02-读文献与统计-nature-skills/nature-writing/SKILL.md` |
| 通用科学写作起草/修订/审计 | `scientific-writing` | `01-文献检索与科研工具-scientific-agent-skills/scientific-writing/SKILL.md` |
| 润色/翻译/收紧学术英语，保留事实 | `nature-polishing` | `02-.../nature-polishing/SKILL.md` |
| TeX 论文润色、中英互译，公式引用数值不变 | `paper-polisher` | `03-写论文改论文-polish/paper-polisher/SKILL.md` |
| 按意见改正文、调整结构表达 | `paper-revise` | `06-.../paper-revise/SKILL.md` |
| 正文提炼摘要、关键词 | `paper-abstract` | `06-.../paper-abstract/SKILL.md` |
| 全文风格一致性校准 | `paper-style` | `06-.../paper-style/SKILL.md` |
| Markdown → LaTeX / DOCX / PDF，GB/T 7714 著录 | `paper-typeset` | `06-.../paper-typeset/SKILL.md` |
| 按期刊/学校模板出 Word | `nature-paper2word` | `02-.../nature-paper2word/SKILL.md` |
| 会议/期刊稿件模板准备 | `venue-templates` | `01-.../venue-templates/SKILL.md` |
| 开题报告、基金申请书撰写 | `research-grants` / `researchwrite` | `01-.../research-grants/SKILL.md` / `02-.../researchwrite/SKILL.md` |

## 推荐工作流

1. **有骨架再写**：确认大纲已定（否则回 `research-argument` 包）。
2. **起草**：`paper-draft` 逐段填内容，或 `nature-writing` 整章起草；每写一段即刻补引用（回 `research-literature` 包用 `paper-anchor`）。
3. **改**：`paper-revise` 按目标改结构表达；逻辑问题用 `paper-argument-reconstructor`（属阶段 2）。
4. **润色**：中文用 `nature-polishing`，TeX 用 `paper-polisher`（公式/引用/数值必须保持不变）。
5. **摘要与排版**：`paper-abstract` 出摘要，`paper-typeset` 转目标格式并统一著录。

## 项目背景

机械工程，风电+无人机+机械臂+接闪器。写作务必先写清系统/实验装置与方法参数（带单位和不确定度），再写结果；图先由 `research-figure` 包出好再插入。英文润色保持术语一致（如 lightning receptor、UAV、manipulator）。

## 上下文纪律

只调用当前子任务对应的 1 个底层技能；润色/翻译类严格保留公式、引用、数值原样，不得改写数据。
