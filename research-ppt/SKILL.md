---
name: research-ppt
description: "【科研】【学术研究·阶段6 汇报演示包】做组会/开题/中期/答辩 PPT、网页版翻页幻灯片、端到端专业演示文稿、论文转学术PPT、科研报告slides、扫描件转PPT。用户说做PPT、汇报演示、幻灯片、开题答辩、论文转PPT时用。"

allowed-tools: Read Bash
agent_created: true
---

# 汇报演示包（组会 → 开题 → 中期 → 答辩 → 论文转 PPT）

## 何时用

用户要"做 PPT、做幻灯片、组会/开题/中期/答辩汇报、把论文转成 PPT"时。学术流程阶段 6。总入口 `../academic-research/SKILL.md`。

## 子任务 → 底层技能

先 Read 对应技能 `SKILL.md`。根目录 `~/.workbuddy/skills/`。

| 用户想做 | 调用技能 | 路径（相对 skills 根） |
| --- | --- | --- |
| 网页版翻页 PPT（单 HTML，杂志风/瑞士风） | `guizang-ppt-skill` | `04-做汇报出PPT-guizang/guizang-ppt-skill/SKILL.md` |
| 端到端专业 PPT/课件/路演稿，含设计排版 | `ppt-master` | `ppt-master/SKILL.md` |
| 原生 PPTX 生成、读或改已有 pptx | `pptx` | `pptx/SKILL.md` |
| 论文转中文学术 PPTX | `nature-paper2ppt` | `02-读文献与统计-nature-skills/nature-paper2ppt/SKILL.md` |
| 科研报告 slides | `scientific-slides` | `01-文献检索与科研工具-scientific-agent-skills/scientific-slides/SKILL.md` |
| 截图/扫描 PDF 重建为幻灯片 | `nature-image2ppt` | `02-.../nature-image2ppt/SKILL.md` |
| PPT 图片批量生成 | `baoyu-slide-deck` | `05-做图做封面-baoyu/baoyu-slide-deck/SKILL.md` |

## 选工具决策

- **要炫酷网页翻页、快速出稿** → `guizang-ppt-skill`（单 HTML，适合组会/答辩）。
- **要标准 .pptx、可继续在 PowerPoint 编辑** → `pptx` 或 `ppt-master`。
- **从论文生成汇报** → `nature-paper2ppt`。
- **从截图/扫描件重建** → `nature-image2ppt`。

## 推荐工作流

1. 先定汇报类型（组会/开题/中期/答辩）和受众，列出页码大纲。
2. 素材：图从 `research-figure` 包取，文字论点从 `research-argument` 包取，避免现编。
3. 按决策表选 1 个 PPT 技能，Read SKILL.md 后按其模板生成。
4. 检查：每页一个论点、字不小于 18pt、图表带单位与来源、页脚标注页码。

## 项目背景

机械工程方向：无人机机械臂安装接闪器。答辩 PPT 重点页——研究背景（风机叶片雷击危害）、技术路线、机械臂构型与作业流程、实验设计与结果、误差与不确定度、结论与创新点。配图用 `research-figure` 包生成的矢量图。

## 上下文纪律

一次只用一个 PPT 技能；先 Read SKILL.md 确认它与你要的格式（HTML 还是 PPTX）一致，再动手。
