---
name: research-argument
description: "【科研】【学术研究·阶段2 选题论证包】把模糊方向收敛为研究问题RQ、找创新点、查创新是否撞车、搭论文大纲、诊断论证链逻辑、检查实验是否支撑结论、补文献支撑、定研究方法。用户说定选题、找创新点、列提纲、逻辑不通、论证有问题、这段缺文献时用。"

allowed-tools: Read Bash
agent_created: true
---

# 选题论证包（选题 → RQ → 大纲 → 论证链 → 方法匹配）

## 何时用

用户要"定研究方向、提研究问题、找创新点、搭大纲、检查逻辑、补文献支撑、选研究方法"时。学术流程阶段 2。总入口 `../academic-research/SKILL.md`。

## 子任务 → 底层技能

先 Read 对应技能 `SKILL.md`。根目录 `~/.workbuddy/skills/`。

| 用户想做 | 调用技能 | 路径（相对 skills 根） |
| --- | --- | --- |
| 模糊方向收敛为 RQ、找创新点 | `paper-topic` | `06-选题到投稿-paper-tutor/paper-topic/SKILL.md` |
| 审查选题创新性、撞车风险、审稿人攻击点 | `idea-novelty-auditor` | `03-写论文改论文-polish/idea-novelty-auditor/SKILL.md` |
| 搭大纲、检查章节逻辑结构 | `paper-outline` | `06-.../paper-outline/SKILL.md` |
| 诊断论证链、贡献陈述、结论是否撑得住 | `paper-argument-reconstructor` | `03-.../paper-argument-reconstructor/SKILL.md` |
| 检查实验/消融是否对应主张 | `experiment-section-auditor` | `03-.../experiment-section-auditor/SKILL.md` |
| 给定 RQ 选研究方法、检查方法能否回答 RQ | `paper-method` | `06-.../paper-method/SKILL.md` |
| 给论断补文献支撑、文献综述不足 | `paper-anchor` | `06-.../paper-anchor/SKILL.md` |
| 查 RQ 与方法/结果/结论是否对应 | `paper-logic` | `06-.../paper-logic/SKILL.md` |
| 证据_bound 的科学提问与假设生成 | `hypothesis-generation` | `01-.../hypothesis-generation/SKILL.md` |
| 结构化 what-if 情景分析 | `what-if-oracle` | `01-.../what-if-oracle/SKILL.md` |
| 抢发检测、新发泛读 | `paper-daily` | `06-.../paper-daily/SKILL.md` |
| 写开题报告、基金申请书 | `research-grants` / `paper-proposal` | `01-.../research-grants/SKILL.md` / `06-.../paper-proposal/SKILL.md` |
| 社会科学选题论证（相邻学科时） | `nature-social-science` | `02-.../nature-social-science/SKILL.md` |

## 推荐工作流

1. **收敛方向**：`paper-topic` 把"风电+无人机+机械臂+接闪器"这类宽泛方向收敛成可研究的 RQ。
2. **查重与创新性**：`idea-novelty-auditor` + `paper-daily` 确认没被抢发、能说出差异点。
3. **定方法**：`paper-method` 让方法和 RQ 对得上。
4. **搭骨架**：`paper-outline` 出章节结构。
5. **验闭环**：`paper-logic` / `paper-argument-reconstructor` 查论证链，`experiment-section-auditor` 查实验支撑。
6. **回补文献**：`paper-anchor` 给论断找支撑——此时转 `research-literature` 包检索。

## 项目背景

机械工程，无人机机械臂在风机叶片上做接闪器安装/维护。选题论证务必落到可测的工程指标（定位精度、接触可靠性、载荷、效率），避免只谈概念。`paper-topic` 和 `paper-method` 都要 Read SKILL.md 后再走，别凭直觉给 RQ。

## 上下文纪律

挑 1 个最贴切的底层技能先做，做完再决定下一个；不要一次性调用全部。
