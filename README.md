# LinkedIn Articles

Drafts, images, and final text for articles published on LinkedIn (and similar platforms).
Every article is written in two languages: English (`article.md`) and Persian (`article-fa.md`).

## Table of Contents

- [Articles](#articles)
- [Folder naming](#folder-naming)
- [Inside an article folder](#inside-an-article-folder)
- [Adding a new article](#adding-a-new-article)

## Articles

| # | Series | Topic | Folder | Files | Status |
| --- | --- | --- | --- | --- | --- |
| 001 | AI Adoption (organization) | Why people resist AI: job fears and doubts about what AI can do | [001-ai-adoption-workforce-resistance](001-ai-adoption-workforce-resistance/) | [EN](001-ai-adoption-workforce-resistance/article.md) · [FA](001-ai-adoption-workforce-resistance/article-fa.md) | idea |
| 002 | AI Adoption (developers) | "AI breaks my old code": context and tests | [002-ai-adoption-ai-breaks-my-code](002-ai-adoption-ai-breaks-my-code/) | [EN](002-ai-adoption-ai-breaks-my-code/article.md) · [FA](002-ai-adoption-ai-breaks-my-code/article-fa.md) | idea |
| 003 | AI Adoption (developers) | "AI writes bad tests": the developer owns the scenarios, AI implements | [003-ai-adoption-test-scenarios-are-yours](003-ai-adoption-test-scenarios-are-yours/) | [EN](003-ai-adoption-test-scenarios-are-yours/article.md) · [FA](003-ai-adoption-test-scenarios-are-yours/article-fa.md) | idea |
| 004 | AI Adoption (developers) | The developer's role after AI: accountability for what ships | [004-ai-adoption-developer-accountability](004-ai-adoption-developer-accountability/) | [EN](004-ai-adoption-developer-accountability/article.md) · [FA](004-ai-adoption-developer-accountability/article-fa.md) | idea |
| 005 | Code Visualization | [GitDiagram](https://gitdiagram.com/): A website that turns a GitHub repository into an interactive system diagram, for people who need to understand a codebase quickly. | [005-code-visualization-gitdiagram](005-code-visualization-gitdiagram/) | [EN](005-code-visualization-gitdiagram/article.md) · [FA](005-code-visualization-gitdiagram/article-fa.md) | idea |
| 006 | Code Visualization | [Archify](https://github.com/tt-a1i/archify): An Agent Skill (plus a Node CLI) that lets an AI coding agent turn an idea, plan or codebase into a standalone interactive HTML diagram. | [006-code-visualization-archify](006-code-visualization-archify/) | [EN](006-code-visualization-archify/article.md) · [FA](006-code-visualization-archify/article-fa.md) | idea |
| 007 | AI Code Context | [Gitingest](https://gitingest.com/): Turns a Git repository into a single text digest (summary, directory tree, file contents) to paste into an LLM. | [007-ai-code-context-gitingest](007-ai-code-context-gitingest/) | [EN](007-ai-code-context-gitingest/article.md) · [FA](007-ai-code-context-gitingest/article-fa.md) | idea |
| 008 | AI Code Context | [Graphify](https://github.com/Graphify-Labs/graphify): A CLI and skill that turns a codebase, with its docs and schemas, into a queryable knowledge graph for AI agents and developers. | [008-ai-code-context-graphify](008-ai-code-context-graphify/) | [EN](008-ai-code-context-graphify/article.md) · [FA](008-ai-code-context-graphify/article-fa.md) | idea |
| 009 | AI Code Context | [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp): A local MCP server that keeps a persistent knowledge graph of a codebase (symbols, calls, imports) so AI coding agents can query it. | [009-ai-code-context-codebase-memory-mcp](009-ai-code-context-codebase-memory-mcp/) | [EN](009-ai-code-context-codebase-memory-mcp/article.md) · [FA](009-ai-code-context-codebase-memory-mcp/article-fa.md) | idea |
| 010 | AI Code Review | AI Code Review on GitHub: Gemini, Copilot, Claude | [010-ai-code-review-on-github](010-ai-code-review-on-github/) | [EN](010-ai-code-review-on-github/article.md) · [FA](010-ai-code-review-on-github/article-fa.md) | idea |
| 011 | AI Code Review | Focused AI Code Review: Security | [011-ai-code-review-security](011-ai-code-review-security/) | [EN](011-ai-code-review-security/article.md) · [FA](011-ai-code-review-security/article-fa.md) | idea |
| 012 | AI Code Review | Focused AI Code Review: Database Migration Guards | [012-ai-code-review-db-migration-guards](012-ai-code-review-db-migration-guards/) | [EN](012-ai-code-review-db-migration-guards/article.md) · [FA](012-ai-code-review-db-migration-guards/article-fa.md) | idea |

## Folder naming

Every article gets its own folder named:

```text
<number>-<series>-<topic>
```

- **number**: three digits, one running sequence for all articles, starting at `001` (`001`, `002`, `003`, …). Numbers are never reused.
- **series**: a short kebab-case series tag, for example `ai-adoption` or `dotnet`.
- **topic**: a short kebab-case slug for the subject of the article.

Examples:

| Folder | Meaning |
| --- | --- |
| `001-ai-adoption-<topic>` | 1st article, AI Adoption series |
| `002-ai-adoption-<topic>` | 2nd article, AI Adoption series |
| `003-dotnet-<topic>` | 3rd article, .NET series |

## Inside an article folder

```text
001-ai-adoption-<topic>/
├── article.md      # the article, English
├── article-fa.md   # the same article, Persian (mirror of article.md)
└── images/         # cover and inline images, shared by both languages
```

`article-fa.md` mirrors `article.md`: same sections in the same order, same content, same images.
A change to one file is made in the other too.

Status values used in the table: `idea` · `draft` · `review` · `published`.
When an article is published, put its link at the top of the file for that language.

## Adding a new article

1. Copy [`_template/`](_template/) and rename it with the next free number.
2. Write the article in `article.md` and `article-fa.md`; put images in `images/`.
3. Add a row to the [Articles](#articles) table with links to the folder and both files.
