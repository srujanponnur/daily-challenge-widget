# Daily Challenge Widget — project context

> Personal conventions (persona, Claude **auth strategy**, language/stack prefs) live in your global
> `~/.claude/CLAUDE.md` and load automatically — including: **Claude Agent SDK on the Max subscription**,
> **don't set `ANTHROPIC_API_KEY`**. This file is this repo's own context. Run the `/daily-challenge`
> skill to work on it.

**Goal:** a Windows widget showing a daily (easy) and weekly (moderate) challenge / concept / eng-blog
digest across the stack; each saved as dated markdown and/or Notion, pushed to Slack.
**Stack:** Electron + React + TypeScript (widget) + a small Python content service.
**MCP:** `notion` (catalog) + `slack` (two-way replies). One-way push uses a Slack **webhook**.
**Saves to:** `challenges/YYYY-MM-DD-<area>.md` + a Notion "Challenges" database.

## Delivery (two channels — see the skill for the full design)

Notion = durable catalog · Slack **webhook** = one-way daily push · Slack **MCP** = read replies & steer.

## Cross-cutting practices (build in after the MVP)

- **Eval / feedback loop**, **cost & usage telemetry**, **observability/tracing**, **ship-it milestone**.

## Env

`NOTION_TOKEN`, `SLACK_BOT_TOKEN`, `SLACK_TEAM_ID` (MCPs) · `SLACK_WEBHOOK_URL` (push) — see `.env.example`.
