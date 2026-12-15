---
name: research-literature
description: "【科研】【学术研究·阶段1 文献包】查论文、检索文献、DOI/PMID 查题录、追引用、滚雪球补文献、知网检索、精读翻译论文、整理笔记、写综述、核验参考文献真伪、管理引用格式。用户说找文献、读这篇、翻译文献、写综述、参考文献对不对时用。"

allowed-tools: Read Bash WebFetch WebSearch
agent_created: true
---

# 文献包（检索 → 精读 → 综述 → 引用核验）

## 何时用

用户要"找文献、下载全文、精读/翻译一篇、做笔记、写文献综述、核实引用、整理参考文献"时。这是学术流程阶段 1。总入口在 `../academic-research/SKILL.md`。

## 子任务 → 底层技能

先 Read 对应技能的 `SKILL.md` 再执行。底层技能根目录 `~/.workbuddy/skills/`，下列为相对路径。

| 用户想做 | 调用技能 | 路径 |
| --- | --- | --- |
| 查某方向论文、DOI/PMID 查题录、追引用、找开放全文、滚雪球 | `paper-lookup` | `01-文献检索与科研工具-scientific-agent-skills/paper-lookup/SKILL.md` |
| 中英文检索、构建检索式、严格他引、引文核对 | `nature-academic-search` | `02-读文献与统计-nature-skills/nature-academic-search/SKILL.md` |
| 知网/万方等需登录站点检索（中文文献） | `web-access` | `web-access/SKILL.md` |
| 系统综述、范围综述、PRISMA 筛选台账 | `literature-review` | `01-.../literature-review/SKILL.md` |
| 精读一篇：中英对照、图表方程定位 | `nature-reader` | `02-.../nature-reader/SKILL.md` |
| 深度精读卡片 | `nature-paper-card` | `02-.../nature-paper-card/SKILL.md` |
| 读后整理成可复用笔记 | `read-paper-to-notes` | `03-写论文改论文-polish/read-paper-to-notes/SKILL.md` |
| 论文 PDF 逐页翻译成中文 PDF | `nature-paper-trans` | `02-.../nature-paper-trans/SKILL.md` |
| 核实参考文献真伪、查 DOI 冲突、与 Zotero 同步 | `nature-ref-verifier` | `02-.../nature-ref-verifier/SKILL.md` |
| 引用存在性核验、查撤稿 | `paper-verify` | `06-选题到投稿-paper-tutor/paper-verify/SKILL.md` |
| 按期刊要求整理引用格式、DOI 转 BibTeX | `citation-management` | `01-.../citation-management/SKILL.md` |
| Zotero 库管理、题录导入整理 | `pyzotero` / `paper-import` | `01-.../pyzotero/SKILL.md` / `06-.../paper-import/SKILL.md` |
| 合法获取全文、知网机构访问 | `nature-downloader` | `02-.../nature-downloader/SKILL.md` |
| PDF/Office/网页转 Markdown | `markitdown-skill` | `markitdown-skill/SKILL.md` |

## 推荐工作流

1. **先查已有库**：工作区 `文献库/` 的中英文清单和 `*.bib`，能覆盖就不重复检索。
2. **检索**：英文用 `paper-lookup`（OpenAlex/Crossref/arXiv），中文用 `web-access` 走知网；有明确 RQ 再上 `paper-search` / `nature-academic-search` 构建检索式。滚雪球时沿已找到论文的引用与被引扩展。
3. **筛选入库**：按主题去重，记录检索式和日期到检索记录。
4. **精读**：`nature-reader` 或 `nature-paper-card`，要点沉淀到 `文献库/notes/`。
5. **综述**：`literature-review`（可复现、带 PRISMA）或 `problem-driven-literature-review`（问题驱动写法）。
6. **引用核验**：成稿前 `nature-ref-verifier` + `citation-management` 过一遍。

## 项目背景

机械工程，风电 + 无人机 + 机械臂 + 接闪器；中文文献优先知网（本机浏览器需已登录机构 IP），英文优先 OpenAlex。`paper-lookup` 的 `paginate.py` 输出用 `-o 文件`，勿直接管道给 Python 解析。

## 上下文纪律

本包只做调度：按用户意图挑 1 个（必要时 2 个）底层技能，Read 其 SKILL.md 后按原流程执行，不要同时铺开全部工具。
