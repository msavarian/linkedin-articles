# CLAUDE.md: instructions for AI agents in this repo

## Table of Contents

- [What this repo is](#what-this-repo-is)
- [Who writes what](#who-writes-what)
- [Scope: personal use, not the organization](#scope-personal-use-not-the-organization)
- [Folder naming](#folder-naming)
- [Folder contents](#folder-contents)
- [English and Persian files](#english-and-persian-files)
- [Article file layout](#article-file-layout)
- [README index](#readme-index)
- [Adding a new article](#adding-a-new-article)
- [Current series](#current-series)

## What this repo is

Personal articles for LinkedIn and similar platforms. Each article lives in its own numbered
folder with its text files and images. This repo has nothing to do with any employer's codebase.

## Who writes what

- **The author writes the article text.** Do not write or draft the article body unless the
  author asks for it explicitly.
- When the author describes a new idea, create its folder and files and write only a short
  **Brief**: the idea and the points it should cover, taken from what the author said. Mark it
  with the line `✍️ This is only the brief. I write the article text myself.`
- Do not invent points, claims, or examples the author did not give.

## Scope: personal use, not the organization

Apart from article 001, the series are about a **developer's personal use of AI**. Organization-level
AI adoption is a separate subject and is out of scope. At most, an article may end with a short
note that the approach differs inside an organization.

The audience is **every developer, anywhere**, not the author's colleagues. Use only public tools,
products and services any developer can access (e.g. Claude Code, Cursor, Copilot, Context7,
public skills and plugins). Never mention or suggest the author's employer's internal services,
hosts, repos or in-house tools, not even as examples.

## Folder naming

```text
<number>-<series>-<topic>
```

| Part | Rule | Example |
| --- | --- | --- |
| `number` | Three digits, zero-padded, one running sequence across **all** series, starting at `001`. Never reused, never renumbered after publishing. | `001`, `002`, `003` |
| `series` | Short kebab-case series tag. | `ai-adoption`, `dotnet` |
| `topic` | Short kebab-case English slug of the subject. | `developer-accountability` |

The number is global, not per series: if articles 001 and 002 are `ai-adoption` and the next one
is about .NET, it is `003-dotnet-<topic>`. Folder names are always English, even for Persian content.

## Folder contents

```text
NNN-<series>-<topic>/
├── article.md      # English
├── article-fa.md   # Persian, a mirror of article.md
└── images/         # images used by both files (keep .gitkeep while empty)
```

Images are shared: both language files reference the same `images/<name>` paths.
Use English kebab-case file names for images.

## English and Persian files

- `article-fa.md` is a **mirror** of `article.md`: same sections, same order, same points, same
  images, same status line. Only the language differs.
- Whenever one file changes, update the other in the same change. Never leave them out of sync.
- If the author writes in one language only, translate it into the other and say so in the reply.
- Persian style: natural, fluent Persian; use the zero-width non-joiner (نیم‌فاصله) correctly;
  keep technical terms in English where Persian readers in tech use them that way (e.g. edge case,
  context, AI Adoption as the series name).

## Article file layout

Both files follow the [`_template/`](_template/) files:

1. `# Title`
2. A status line: series, part, status, publish link (`—` until published).
3. `## Table of Contents`
4. `## Brief`: the idea and points to cover (written from the author's description).
5. `## Article`: the article text, written by the author (empty at first).

Persian headings: `فهرست مطالب`, `خلاصه`, `متن مقاله`.

Status values: `idea` → `draft` → `review` → `published`. Keep the status the same in both files
and in the README table.

## README index

[README.md](README.md) holds the article table. Every article folder has one row with:
number, series, one-line topic, a link to the folder, links to both files (`EN` · `FA`), and status.
Add or update the row in the same change as the folder.

## Adding a new article

1. Take the next free number after the highest existing folder.
2. Copy `_template/` to `NNN-<series>-<topic>/`.
3. Fill in the title, status line and Brief in **both** `article.md` and `article-fa.md`.
4. Add the row to the README table.
5. Do not commit or push unless the author asks.

## Current series

| Series tag | Parts | Focus |
| --- | --- | --- |
| `ai-adoption` | 001 | AI adoption in an organization: why staff resist (fear of losing jobs, doubt that AI works well). |
| `ai-adoption` | 002–004 | AI adoption for developers, step by step: AI breaking old code (context, tests) → test scenarios belong to the developer, AI implements → the developer's role after AI is accountability for what ships. |
| `code-visualization` | 005–006 | Tools that draw a codebase so people can understand it: GitDiagram (website), Archify (agent skill + CLI). One article per tool. |
| `ai-code-context` | 007–009 | Tools that give an AI agent context about a codebase, from simple to rich: Gitingest (repo → text digest), Graphify (knowledge graph), codebase-memory-mcp (persistent graph over MCP). One article per tool. |
| `ai-code-review` | 010–012 | AI code review in a developer's own GitHub work: the tools (Gemini, Copilot, Claude) → review focused on security → review as a guard on database migrations. |
| `ai-coding-agents` | 013–019 | Working with AI coding agents day to day: model vs harness → one AGENTS.md with redirects → public MCP servers (Context7, …) → skills and plugins (e.g. UI) → subagents → workflows and routines → guardrails. |

A tool article may grow into several parts. Additional parts get the next free global number,
keep the same series tag, and use a topic slug that names the tool and the part
(for example `0NN-ai-code-context-graphify-part-2`).
