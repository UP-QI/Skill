---
name: cli-hub-meta-skill
description: >-
  Discover agent-native CLIs for professional software. Access the live catalog
  to find tools for creative workflows, productivity, AI, and more.
  用户说"让 AI 操作 Blender/OBS/Obsidian/剪映等软件"、"找某个软件有没有 CLI"、
  "cli-hub 里有什么工具"、"给 Claude Code/Cursor 配软件控制能力"时触发。
  CLI-Hub 元技能：先搜注册表，再只装任务需要的那一两个 CLI，不批量安装。
---

# CLI-Hub Meta-Skill

CLI-Hub is a marketplace of agent-native command-line interfaces that make professional software accessible to AI agents.

来源：HKUDS/CLI-Anything 官方仓库 `skills/cli-hub-meta-skill/SKILL.md`（Apache-2.0），2026-12-06 核对。

## Quick Start

```bash
# Install the CLI Hub package manager
pip install cli-anything-hub

# Browse all available CLIs
cli-hub list

# Search by category or keyword
cli-hub search image
cli-hub search "3d modeling"

# Install a CLI
cli-hub install gimp

# Show details for a CLI
cli-hub info gimp
```

## Workflow Matrices

A single CLI is one tool. A **matrix** is a whole workflow packaged as
capabilities × providers — e.g. `video-creation` maps intents like
`text.transcribe` or `visual.generate` to harness CLIs, public CLIs, Python
libraries, native binaries, and cloud APIs. Reach for a matrix when a task spans
several tools (produce a video, design an image, build a game).

Standard agent sequence — **preflight before you install**:

```bash
cli-hub matrix list                                   # browse all matrices
cli-hub can "transcribe audio"                        # find the capability across matrices
cli-hub matrix search "video subtitle"                # search; shows the matched capability
cli-hub matrix preflight video-creation --json        # what's usable here? (exit 3 = gaps)
cli-hub matrix preflight video-creation -c text.transcribe --fix-hints   # one capability + install hints
cli-hub matrix install video-creation --capability text.transcribe       # install ONLY what the task needs
# After install, the matrix SKILL.md renders locally with provider-selection rules — read it.
```

Scope every install — do not bulk-install a 14-CLI matrix for a one-capability
task. Use `--capability <id>`, `--recipe <id>`, or `--only a,b`, and
`--dry-run` to preview the plan with zero side effects. `--json` is available on
every matrix subcommand; exit codes are `0` ok · `3` partial/gaps · `1` failure ·
`2` usage error. Retry failures with `cli-hub matrix install <name> --resume`,
and audit an install with `cli-hub matrix doctor <name>`.

## Live Catalog

**URL**: [`https://reeceyang.sgp1.cdn.digitaloceanspaces.com/SKILL.md`](https://reeceyang.sgp1.cdn.digitaloceanspaces.com/SKILL.md)

The catalog is auto-updated and provides:
- Full list of available CLIs organized by category
- One-line `cli-hub install` commands for each tool
- Complete descriptions and usage patterns

## What Can You Do?

CLI-Hub covers a broad range of software and codebases, empowering agents to conduct complex workflows via CLI:

- **Creative workflows**: Image editing, 3D modeling, video production, audio processing, music notation
- **Productivity tools**: Office suites, knowledge management, live streaming
- **AI platforms**: Local LLMs, image generation, AI APIs, research assistants
- **Communication**: Video conferencing and collaboration
- **Development**: Diagramming, browser automation, network management
- **Content generation**: AI-powered document and media creation

Each CLI provides stateful operations, JSON output for agents, REPL mode, and integrates with real software backends.

## How It Works

`cli-hub` is a lightweight wrapper around `pip`. When you run `cli-hub install gimp`, it installs a separate Python package (`cli-anything-gimp`) with its own CLI entry point (`cli-anything-gimp`). Each CLI is an independent pip package — `cli-hub` simply resolves names from the registry and tracks installs.

## Preview Consumption

Some installed harnesses also support preview workflows. The command split is:

- `cli-anything-<software> preview ...` creates or updates real preview artifacts
- `cli-hub previews ...` inspects, renders, watches, or opens those existing artifacts

Use:

```bash
# From the harness side: publish preview state
cli-anything-blender --json --project scene.blend-cli.json preview capture --recipe quick

# From cli-hub: inspect or open the resulting bundle or live session
cli-hub previews inspect /path/to/bundle-or-session
cli-hub previews html /path/to/bundle-or-session -o page.html
cli-hub previews watch /path/to/session --open
cli-hub previews open /path/to/bundle-or-session
```

For live sessions, `cli-hub previews` reads:

- `session.json` for the current head
- `trajectory.json` for append-only history
- the current bundle manifest and artifacts

## How to Use

1. **Install cli-hub**: `pip install cli-anything-hub`
2. **Find your tool**: `cli-hub search <keyword>` or `cli-hub list -c <category>`
3. **Install**: `cli-hub install <name>` (installs the `cli-anything-<name>` pip package)
4. **Run**: `cli-anything-<name>` for REPL, or `cli-anything-<name> <command>` for one-shot
5. **JSON output**: All CLIs support `--json` flag for machine-readable output
6. **Preview-capable CLIs**: use `cli-anything-<name> preview ... --json` to publish,
   then `cli-hub previews ...` to inspect or open the result

## Example Workflow

```bash
# Install the hub
pip install cli-anything-hub

# Find what you need
cli-hub search video

# Install it
cli-hub install kdenlive

# Use it with JSON output
cli-anything-kdenlive --json project create --name my-project
```

## More Info

- Live Catalog: https://reeceyang.sgp1.cdn.digitaloceanspaces.com/SKILL.md
- Web Hub: https://clianything.cc
- Repository: https://github.com/HKUDS/CLI-Anything

---

## 本机适配（2026-12-06 实测，非官方原文）

- 本机 pip 默认源是清华镜像 `https://pypi.tuna.tsinghua.edu.cn/simple`，**搜不到 `cli-anything-hub`**（报 `from versions: none`）。安装必须指定官方源：
  `python -m pip install -i https://pypi.org/simple --trusted-host pypi.org --trusted-host files.pythonhosted.org cli-anything-hub`
- `cli-hub.exe` 装在 `C:\Users\34522\.workbuddy\binaries\python\versions\3.13.12\Scripts\`，该目录不在 PATH；直接用 `python -m pip` 或写全路径调用。
- 实测版本：`cli-anything-hub 0.4.1`，Python 3.10+ 要求，`cli-hub list` 能正常拉在线注册表；`cli-hub info blender` 显示 Requires: blender >= 4.2、Status: not installed。`can "transcribe audio"` 当前返回 `No capability matches`，说明能力匹配取决于在线矩阵，不是所有官方示例都能命中。
- **数据安全**：让 AI 操作软件前先备份重要文件。CLI 直接驱动真实软件后端（不是模拟），写操作可能覆盖原文件。安装某个 harness 不等于装了软件本体：Blender、LibreOffice、OBS 等仍需本机已安装对应官方程序。
