<div align="center">

# ✦ Special Work

### One AI agent. Four professional document formats.

**Design beautifully. Build intelligently. Verify before delivery.**

![OpenCode](https://img.shields.io/badge/OpenCode-Ready-7155D9?style=for-the-badge)
![Agent](https://img.shields.io/badge/AI-Agent-304CCB?style=for-the-badge)
![Markdown](https://img.shields.io/badge/Config-Markdown-24292F?style=for-the-badge&logo=markdown)

![PowerPoint](https://img.shields.io/badge/PowerPoint-PPTX-D24726?style=flat-square)
![Word](https://img.shields.io/badge/Word-DOCX-185ABD?style=flat-square)
![Excel](https://img.shields.io/badge/Excel-XLSX-107C41?style=flat-square)
![PDF](https://img.shields.io/badge/PDF-Documents-B42338?style=flat-square)

[Get the agent](./special-work.md) · [Quick start](#quick-start) · [Features](#features) · [Example prompts](#example-prompts)

</div>

---

## Overview

**Special Work** is a portable AI agent configuration for creating, editing, analysing and verifying visually polished documents. It combines document design, data analysis, visual storytelling and quality assurance in one structured Markdown prompt.

Rather than stopping at an outline or endlessly polishing a draft, Special Work instructs the host AI to produce usable files, inspect the actual output, correct measurable defects and deliver the best verified version within a bounded repair budget.

Built for OpenCode first, with adaptation instructions for Claude Code, Codex, Cursor and custom AI assistants. No runtime dependency on Agency Agents or ECC is required.

## Features

| Capability | What Special Work is designed to do |
| :--- | :--- |
| 🎨 Visual intelligence | Select coherent palettes, typography, grids and accessible contrast |
| 📊 Data integrity | Reconcile calculations, sources, units and rounding across files |
| 🧩 Native editability | Preserve editable charts, tables, formulas and document structures where supported |
| 🔍 Quality assurance | Reopen saved files, render previews and test relevant functionality |
| 🔁 Loop prevention | Stop repeated failures, reject regressions and limit repair rounds |
| 🌐 Portability | Reuse the same production instructions across supported AI hosts |
| 🛡️ Safe handling | Protect originals, respect permissions and report unverified checks |

## Supported formats

| Format | Production capabilities | Verification targets |
| --- | --- | --- |
| **PowerPoint** `.pptx` | Storyboards, pitch decks, editable charts, speaker notes, 16:9 layouts | Clipping, readability, slide count and evidence |
| **Word** `.docx` | Reports, study guides, styled headings, tables and contents | Pagination, table flow, styles and section breaks |
| **Excel** `.xlsx` | Dashboards, live formulas, trackers, validation and charts | Recalculation, independent arithmetic, changed inputs and edge cases |
| **PDF** `.pdf` | Searchable reports, print layouts, linked contents and navigation | Page rendering, text extraction, links and fields |

These are prompt-directed capabilities, not bundled document-generation engines. Actual output depends on the selected model and its available tools.

## Architecture

```mermaid
flowchart TD
    A[User brief and source files] --> B[Requirements and acceptance tests]
    B --> C[Evidence and shared calculations]
    C --> D[Visual design system]
    D --> E[Build requested formats]
    E --> F[Reopen and verify actual files]
    F --> G{All applicable checks pass?}
    G -->|Yes| H[Deliver verified outputs]
    G -->|No| I{Distinct fix and repair budget remain?}
    I -->|Yes| J[Repair a copy and reject regressions]
    J --> F
    I -->|No| K[Keep best usable version and report limitations]
    classDef primary fill:#304CCB,color:#fff,stroke:#304CCB
    classDef success fill:#006D63,color:#fff,stroke:#006D63
    classDef warning fill:#A83157,color:#fff,stroke:#A83157
    class A,B,C,D,E,F,J primary
    class H success
    class K warning
```

### Bounded verification loop

The agent uses **one initial build and at most two repair rounds across the entire request**. It stops early when applicable tests pass. Changing tools, filenames or subagents does not reset the budget.

| Failure | Recovery strategy |
| --- | --- |
| Repeated tool error | Diagnose the cause and change the approach |
| Endless planning | Freeze the brief and begin production |
| Layout oscillation | Preserve the better version and make a targeted fix |
| Inconsistent metrics | Reconcile the shared calculation |
| False success | Reopen and inspect the actual artifact |
| Endless embellishment | Stop when required checks pass |

## Design system

Five built-in palettes provide a starting point. A user-supplied brand takes precedence.

| Theme | Background | Ink | Primary | Secondary | Ideal for |
| --- | --- | --- | --- | --- | --- |
| Midnight Gold | `#10131B` | `#FFF9ED` | `#F6C866` | `#7ADAD4` | Premium pitches |
| Cobalt Rose | `#F7F9FF` | `#12213B` | `#304CCB` | `#A83157` | Business analytics |
| Forest Clay | `#FCFAF5` | `#10392F` | `#006D63` | `#A34015` | Reports |
| Electric Orchid | `#221343` | `#FFF8F2` | `#4EE5E0` | `#FF9EC9` | Technology launches |
| Violet Lagoon | `#FCF8FF` | `#241943` | `#6639AE` | `#006E77` | Education |

Design targets include 4.5:1 contrast for ordinary text and 3:1 for large text, meaningful colour usage, readable typography and consistent visual hierarchy. These targets are not a guarantee of accessibility compliance.

## Quick start

### OpenCode — macOS / Linux

Download [`special-work.md`](./special-work.md), or run the following from a local copy of this repository:

```bash
mkdir -p ~/.config/opencode/agents
cp -n special-work.md ~/.config/opencode/agents/special-work.md
```

For a project-only installation, use `.opencode/agents/` instead. The `-n` flag avoids overwriting an existing global configuration; compare versions before updating.

### OpenCode — Windows PowerShell

Run from the directory containing the downloaded agent:

```powershell
$dir = Join-Path $HOME '.config/opencode/agents'
New-Item -ItemType Directory -Force -Path $dir | Out-Null
$target = Join-Path $dir 'special-work.md'
if (-not (Test-Path $target)) { Copy-Item special-work.md $target }
```

If your OpenCode installation uses a custom configuration directory, adjust the destination accordingly.

### Verify and run

Open a fresh session and select `special-work`, or use the CLI:

```bash
opencode run --agent special-work "List your supported formats. Do not create files."
```

Then try a real task:

```bash
opencode run --agent special-work "Create an editable 10-slide AI presentation using Electric Orchid. Include speaker notes and verify the saved deck."
```

See the [OpenCode agent documentation](https://opencode.ai/docs/agents/) for configuration details.

## Cross-platform compatibility

The [agent owner's guide](./special-work.md#owners-guide) includes an optional Python exporter that creates platform-specific configurations locally.

| Platform | Configuration | Destination |
| --- | --- | --- |
| OpenCode | Original `special-work.md` | `.opencode/agents/` or global agent directory |
| Claude Code | Exported `special-work.md` | `.claude/agents/` |
| Codex | Exported `special-work.toml` | `.codex/agents/` |
| Cursor | Exported `special-work.mdc` | `.cursor/rules/` |
| Custom AI assistant | `instructions.txt` or `compact.txt` | System instructions field |

Cursor uses a rule rather than a standalone subagent. Platform-specific exports adapt the configuration syntax; live compatibility depends on the installed host version.

## Example prompts

<details open>
<summary><b>📊 PowerPoint — Startup pitch</b></summary>

> Create an editable 12-slide startup pitch deck using Midnight Gold. Include a problem statement, solution, customer journey, business model and roadmap. Add speaker notes. Clearly label illustrative figures and verify every slide for clipping.

</details>

<details>
<summary><b>📝 Word — Study guide</b></summary>

> Convert my supplied notes into a professional A4 revision guide using Violet Lagoon. Explain concepts in simple Hinglish and write exam answers in English. Include examples, comparison tables and practice questions.

</details>

<details>
<summary><b>📈 Excel — Interactive dashboard</b></summary>

> Build a 30-day learning tracker with status dropdowns, planned and actual study minutes, weekly progress charts and live formulas. Exclude future days from the completion rate and test blank inputs.

</details>

<details>
<summary><b>📕 PDF — Digital handbook</b></summary>

> Create a phone-friendly PDF from my handbook. Include searchable text, linked contents, return links and a consistent visual theme. Verify navigation and readability.

</details>

<details>
<summary><b>🚀 All four formats — Consistency test</b></summary>

> Team A completed 18 of 20 assignments. Team B completed 12 of 30. Create a three-slide deck, a one-page Word brief, an Excel calculator and a matching PDF. Test a copy with Team B completing 17 assignments, then deliver the original data.

Expected original result: **60% completion, 20 remaining**. Expected test-copy result: **70% completion, 15 remaining**. All delivered formats should agree with the original calculation.

</details>

## Toolchain and requirements

You need an AI host with a configured model and permission to create local files. The agent can choose from available native tools or compatible libraries.

| Task | Example tools |
| --- | --- |
| Presentation authoring | PptxGenJS, python-pptx |
| Document authoring | python-docx, Pandoc |
| Spreadsheet authoring | openpyxl, XlsxWriter |
| PDF authoring | ReportLab, native export |
| Rendering and recalculation | LibreOffice, compatible Office applications |
| PDF inspection | PyMuPDF, Poppler |

These are optional authoring routes, not mandatory dependencies. The agent does not install tools automatically. If a required capability is missing, it should report the limitation instead of inventing a file or claiming a check passed.

## Repository structure

```text
special-work/
├── README.md          # Project overview and quick start
└── special-work.md    # Agent configuration and production playbook
```

## Contributing

Contributions are welcome: improved prompts, reproducible test cases, platform compatibility fixes, visual design refinements and documented output examples. When proposing changes, include the problem, expected behaviour, actual result and verification steps. Preserve the bounded repair policy and avoid unsupported claims.

## Credits and references

Special Work draws inspiration from these projects and their approaches to specialised agents, storytelling and verification:

- [Agency Agents](https://github.com/msitarzewski/agency-agents) — specialised agent roles, Visual Storyteller and Reality Checker.
- [ECC / Everything Claude Code](https://github.com/affaan-m/ECC) — verification loops, autonomous workflows and consistent investor materials.
- [OpenCode](https://opencode.ai/) — agent configuration and execution.
- [W3C contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) — visual accessibility targets.

Special Work is an independent configuration, not an official integration or endorsement by these projects.

## Project status and license

This repository contains a prompt-based agent configuration, not a standalone application. End-to-end performance varies by model, tools and input quality. Live integration testing across every host is not established. No license has been specified yet; consult the repository owner before redistribution or reuse beyond applicable rights.

---

<div align="center">

**Special Work** — From a simple brief to a polished, usable deliverable.

If this project helps your workflow, consider giving it a ⭐ on GitHub.

</div>
