# AGENTS.md

Instructions for any AI agent (Claude, Codex, Cursor, etc.) working in this repo.

## Project

An AI-assisted dropshipping business. We use AI to find products, write listings, make marketing content, and run operations. This repo holds the plans, research, scripts and store assets.

## How to work

- **Make a plan and get the owner's approval before changing the repo.**
- **If any instruction or input is unclear, ask the owner before acting.**
- **Keep all output and research concise. No over-explaining.**
- **Read `TODO.md` first.** Pick the top unchecked item unless the user says otherwise.
- **When a task is finished,** move it from `TODO.md` to `DONE.md` with the date (YYYY-MM-DD) and a one-line result.
- **New work you find** goes at the bottom of `TODO.md`, not straight into action.
- Keep changes small and explain what you did in plain language. The owner is not necessarily technical.
- Ask before spending money, signing up for paid services, contacting suppliers or customers, or publishing anything publicly.
- Never commit API keys, passwords or store credentials. Put them in `.env` (which is git-ignored).

- No trademark or brand knockoffs, fake reviews, or fake scarcity. They get stores and ad accounts banned.
- Be honest. If research says an idea is weak, say so. Saving the owner money matters more than sounding positive.

## The team

| Agent | Job | Writes to |
|-------|-----|-----------|
| `trend-scout` | What's rising in demand right now | `docs/research/trends/` |
| `fashion-researcher` | Styles, aesthetics, colors, who's buying | `docs/research/fashion/` |
| `product-researcher` | Turns trends into scored products | `docs/research/products/` |
| `competitor-researcher` | Who else sells it, and how to beat them | `docs/research/competitors/` |

Skills: `research-sprint` (runs the whole team as a pipeline), `score-product` (product scoring rubric), `write-listing` (store listings).

Flow: trends + fashion → products → competitors → brief in `docs/briefs/` → next steps added to `TODO.md`.

## Report format

Every research file in `docs/` uses this shape:

```
# <Title>
Date: YYYY-MM-DD | Agent: <name> | Topic: <topic>

## Bottom line
2-3 sentences: what matters and what to do.

## Findings
Each finding with evidence and a source link.

## Risks / unknowns

## Sources
- <link> (date accessed)
```

## Repo layout

| Path | What it holds |
|------|---------------|
| `TODO.md` | Task backlog, top = highest priority |
| `DONE.md` | Finished tasks, newest first |
| `AGENTS.md` | This file, rules for all agents |
| `CLAUDE.md` | Claude-specific notes (imports this file) |
| `.claude/agents/` | Researcher agent definitions |
| `.claude/skills/` | Reusable skills |
| `docs/research/` | Research reports by type (git-ignored, local only) |
| `docs/briefs/` | Research sprint summaries (git-ignored) |
| `docs/listings/` | Product listings (git-ignored) |
