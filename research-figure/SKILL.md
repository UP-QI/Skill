---
name: research-figure
description: "【科研】【学术研究·阶段5 图表可视化包】画论文配图、多面板图、投稿级导出、Matplotlib/Seaborn数据图、示意图/架构图/流程图/机制图、技术路线图、信息图、图形摘要、学术海报。用户说画图、出图、示意图、流程图、海报、配色、色盲友好时用。"

allowed-tools: Read Bash
agent_created: true
---

# 图表可视化包（数据图 → 示意图 → 信息图 → 海报）

## 何时用

用户要"画科研数据图、画示意图/技术路线图/流程图、做信息图或图形摘要、做学术海报"时。学术流程阶段 5。总入口 `../academic-research/SKILL.md`。

## 子任务 → 底层技能

先 Read 对应技能 `SKILL.md`。根目录 `~/.workbuddy/skills/`。

| 用户想做 | 调用技能 | 路径（相对 skills 根） |
| --- | --- | --- |
| 论文配图、多面板图、投稿级导出（Python/R） | `nature-figure` | `02-读文献与统计-nature-skills/nature-figure/SKILL.md` |
| 科研图表规范、不确定度与缺失数据展示 | `scientific-visualization` | `01-文献检索与科研工具-scientific-agent-skills/scientific-visualization/SKILL.md` |
| 精确可控出版级图 | `matplotlib` | `01-.../matplotlib/SKILL.md` |
| 统计类图（分布/回归/分面） | `seaborn` | `01-.../seaborn/SKILL.md` |
| 示意图、架构图、流程图、机制图（SVG） | `baoyu-diagram` | `05-做图做封面-baoyu/baoyu-diagram/SKILL.md` |
| 信息图、图形摘要 | `baoyu-infographic` / `infographics` | `05-.../baoyu-infographic/SKILL.md` / `01-.../infographics/SKILL.md` |
| 学术海报（LaTeX） | `latex-posters` | `01-.../latex-posters/SKILL.md` |
| 学术海报（PPT） | `pptx-posters` | `01-.../pptx-posters/SKILL.md` |
| 图表诊断、该用什么图、配色、色盲友好 | `paper-figure` | `06-选题到投稿-paper-tutor/paper-figure/SKILL.md` |
| 生成绘图代码 matplotlib | `paper-plot` | `06-.../paper-plot/SKILL.md` |
| AI 生成科研示意图草稿 | `scientific-schematics` | `01-.../scientific-schematics/SKILL.md` |

## 选图决策

- **数据图**（曲线/柱状/散点/误差棒/多面板）→ `nature-figure` 或 `matplotlib`/`seaborn`。
- **机理/流程/技术路线**（无人机作业流程、接闪器安装原理）→ `baoyu-diagram`（SVG，精确可控）。
- **投稿级多面板合图** → `nature-figure`。
- **会议海报** → `latex-posters`（LaTeX）或 `pptx-posters`（PPT）。
- 不确定该用哪种图 → 先 `paper-figure` 诊断。

## 推荐工作流

1. 明确图要支撑的论断（来自 `research-argument` 包），先定图类型。
2. 数据图：读 `nature-figure`/`matplotlib` SKILL.md 生成脚本，导出矢量 PDF/SVG。
3. 示意图：读 `baoyu-diagram` SKILL.md 出 SVG。
4. 检查配色（色盲友好）、字号、单位、误差棒，符合目标期刊要求。
5. 图注统计写法交 `nature-statistics` 复核。

## 项目背景

机械工程：风机叶片接闪器、无人机机械臂。常见图——作业流程图、机械臂构型示意图、接触力/定位精度曲线、CFD 流场云图、安装效率对比柱状图。中文标注注意字体嵌入，导出用矢量格式。

## 上下文纪律

一次只出一类图；先 Read SKILL.md 再写绘图脚本，避免重复造轮子。
