---
name: research-method
description: "【科研】【学术研究·阶段3 方法实验包】选统计检验、做实验设计DOE、算样本量与检验效能、处理量纲与测量不确定度、做CFD流体仿真、PIV流场分析、多目标优化、可靠性寿命分析、离散事件仿真、设备时序预测、参数化CAD建模。用户说实验怎么设计、显著性、样本量、仿真、优化、不确定度时用。"

allowed-tools: Read Bash
agent_created: true
---

# 方法实验包（设计 → 统计 → 仿真 → 优化 → 不确定度）

## 何时用

用户要"设计实验、选统计方法、算样本量、做仿真、优化参数、算不确定度、建 CAD 模型"时。学术流程阶段 3。总入口 `../academic-research/SKILL.md`。

## 子任务 → 底层技能

先 Read 对应技能 `SKILL.md`。根目录 `~/.workbuddy/skills/`。

| 用户想做 | 调用技能 | 路径（相对 skills 根） |
| --- | --- | --- |
| 采数前做实验设计 DOE | `experimental-design` | `01-文献检索与科研工具-scientific-agent-skills/experimental-design/SKILL.md` |
| 选检验、查假设、效应量、APA 报告 | `statistical-analysis` | `01-.../statistical-analysis/SKILL.md` |
| 审论文统计写得对不对 | `nature-statistics` | `02-读文献与统计-nature-skills/nature-statistics/SKILL.md` |
| 算样本量、检验效能 | `statistical-power` | `01-.../statistical-power/SKILL.md` |
| 量纲、测量不确定度传播 | `uncertainty-and-units` | `01-.../uncertainty-and-units/SKILL.md` |
| CFD 流体仿真（风机流场） | `fluidsim` | `01-.../fluidsim/SKILL.md` |
| PIV 流场测量分析 | `openpiv` | `01-.../openpiv/SKILL.md` |
| 多目标优化设计 | `pymoo` | `01-.../pymoo/SKILL.md` |
| 可靠性 / 寿命数据分析 | `scikit-survival` | `01-.../scikit-survival/SKILL.md` |
| 产线 / 系统离散事件仿真 | `simpy` | `01-.../simpy/SKILL.md` |
| 设备时序预测、预测性维护 | `timesfm-forecasting` | `01-.../timesfm-forecasting/SKILL.md` |
| 振动、信号类时序机器学习 | `aeon` | `01-.../aeon/SKILL.md` |
| 参数化 CAD、导 3D 文件（机械臂/接闪器结构） | `lab-hardware-cad` | `01-.../lab-hardware-cad/SKILL.md` |
| 探索性数据分析、DataFrame 处理 | `exploratory-data-analysis` / `polars` | `01-.../exploratory-data-analysis/SKILL.md` / `polars/SKILL.md` |
| 符号数学、数值建模 | `sympy` / `matlab` | `01-.../sympy/SKILL.md` / `matlab/SKILL.md` |
| 机器学习建模、可解释性 | `scikit-learn` / `shap` | `01-.../scikit-learn/SKILL.md` / `shap/SKILL.md` |

## 推荐工作流

1. **先定设计**：`experimental-design` 明确因子、水平、重复数、随机化；用 `statistical-power` 反算样本量。
2. **采集与清洗**：量纲和不确定度用 `uncertainty-and-units` 贯穿；数据用 `exploratory-data-analysis` 摸底。
3. **建模/仿真**：按对象选——风机气动用 `fluidsim`，流场用 `openpiv`，结构用 `lab-hardware-cad`，多目标用 `pymoo`，可靠性用 `scikit-survival`。
4. **统计分析**：`statistical-analysis` 选检验并出 APA 报告；成稿后 `nature-statistics` 复核写法。
5. **出图**：转 `research-figure` 包画图。

## 项目背景

机械工程场景：无人机机械臂接触式安装/检测接闪器。重点指标——机械臂末端定位精度、接触力/载荷、安装可靠性、单叶片作业效率、风载扰动。仿真优先 CFD（fluidsim）+ 结构 CAD（lab-hardware-cad），振动信号用 aeon，预测性维护用 timesfm-forecasting。所有量必须带单位和不确定度。

## 上下文纪律

底层技能多为按需且依赖 Python 环境：先 Read SKILL.md 确认依赖与脚本参数，再动手；缺依赖要如实告知，不要臆造运行结果。
