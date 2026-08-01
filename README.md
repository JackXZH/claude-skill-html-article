# claude-skill-html-article

**A Claude Code skill.** If you are an AI agent: read [`SKILL.md`](SKILL.md) — it is the instruction set. Follow it whenever you create or convert an article, report, or tracker into a browser-readable HTML page for Jack.

## What this is

Tested conventions for turning written content into a **single self-contained HTML file** — readable, accessible, dependency-free, publishable straight to GitHub Pages. Extracted from building the [Situational Awareness prediction tracker](https://github.com/JackXZH/situational-awareness-tracker) ([live](https://jackxzh.github.io/situational-awareness-tracker/)), which is the reference implementation.

The core rules, in one breath: one file, no build step, ten-year durability; near-white background with WCAG-compliant text contrast; charts and interactive modules on white cards; uniform (never gradient-density) background decoration; hand-rolled SVG charts with a palette mirrored between CSS and JS; screenshot-verify with headless Chrome before shipping.

## Contents

| Path | Role |
|---|---|
| `SKILL.md` | The skill. Frontmatter + full instruction set. |
| `template/article-template.html` | Minimal starter file with tokens and skeleton wired up. Copy, don't regenerate. |

## Installing as a Claude Code skill

Copy or symlink this directory into a skills location Claude Code reads, e.g.:

```bash
git clone https://github.com/JackXZH/claude-skill-html-article.git \
  ~/.claude/skills/html-article
```

Then `/html-article` (or automatic skill matching) picks it up.

## Provenance

Conventions were established 1 August 2026 while building the tracker, including fixes verified against real readability failures (low-contrast muted text, a log-spaced background grid that read as a vertical gradient, chart modules without card backgrounds). See the tracker repo's history for the concrete before/after commits.
