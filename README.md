# Daily Challenge Widget

A Windows desktop widget that surfaces a daily (easy) and weekly (moderate) challenge, concept, or
curated engineering-blog post across frontend, backend, AI, Java/Spring, TS, Go, Rust, and DevOps —
each saveable to markdown/Notion and pushed to Slack. Built to force breadth and a daily habit.
A self-directed learning project, built as a clean, standalone portfolio repo.

**Status:** Planned. Scope & MVP live in the `/daily-challenge` skill.

## Stack

Electron + React + TypeScript (widget) · Python content service · Notion + Slack (via MCP) + Slack webhook.

## Setup

- **Auth:** Claude Max subscription via the Claude Agent SDK — no API key needed (see hub README).
- **Env:** copy `.env.example` → `.env`. MCP config in `.mcp.json` (`notion` + `slack`).
- Slack push uses an incoming webhook (`SLACK_WEBHOOK_URL`); the Slack MCP enables reply-driven steering.
