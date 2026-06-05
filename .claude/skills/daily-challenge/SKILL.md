---
name: daily-challenge
description: Work on Project 3 — a Windows desktop widget showing a daily (easy) and weekly (moderate) challenge/concept/engineering-blog digest across frontend, backend, AI, Java/Spring, TS, Go, Rust, DevOps; each saved as dated markdown and/or Notion. Use when building or running the challenge widget.
---

# Project 3 — Daily Challenge & Concept Widget

**Goal:** a Windows widget that surfaces a **daily easy** and **weekly moderate** item — a puzzle,
challenge, concept, or curated engineering-blog post — rotating across focus areas: frontend,
backend, AI/agentic AI, Java/Spring/Dagger, TypeScript, React, Go, Rust, DevOps/CDK, AI hosting.
Each item can be saved as a dated `.md` file and/or to Notion.

**Folder:** `03-daily-challenge-widget/`  ·  **Stack:** **Electron + React + TypeScript** (widget UI)
with a small **Python** content service (curation + Claude calls + feed parsing).

## MVP (build this first)

1. **Content service (Python):** `generate_today.py` → produces `{daily, weekly}` items as JSON.
   - Daily: Claude generates a small, focused challenge/concept in a rotating area.
   - Weekly: a moderate challenge + 1 curated engineering-blog link (RSS from top eng blogs).
2. **Storage:** write each item to `03-daily-challenge-widget/challenges/YYYY-MM-DD-<area>.md`;
   optional Notion "Challenges" DB sync.
3. **Widget (Electron):** a small always-available window showing today's daily + this week's weekly,
   with "Save to md" / "Save to Notion" / "Mark done" buttons.

## Delivery channels (two places, two jobs) — "both" path chosen

- **Notion = catalog/dashboard (pull):** the "Challenges" DB is where items live, get tracked, and
  are marked done. Source of truth alongside the dated md files.
- **Slack push (one-way):** the content service POSTs "today's challenge + link" to a **Slack incoming
  webhook** — read `SLACK_WEBHOOK_URL` from the project `.env` (gitignored). No bot/scopes needed; this
  drives the daily habit and is the most robust path for notifications.
- **Slack two-way (MCP):** the `slack` MCP server (configured in the hub `.mcp.json`, auth via
  `SLACK_BOT_TOKEN` + `SLACK_TEAM_ID` env vars) lets Claude **read replies and react** — you say "too
  easy" / "done" in the channel and the next challenge adapts. Use the MCP for reading/steering; keep
  the webhook for the fire-and-forget push (don't post via the MCP when the webhook will do).
- The Electron widget is the third surface (always-available, interactive).

## Stretch

- Curated source list of FAANG + top eng blogs (Netflix, Meta, Uber, Stripe, AWS, etc.) via RSS.
- Spaced-repetition: resurface concepts you marked "review".
- Streak tracking; auto-launch on login (Task Scheduler / Startup).
- Reply-driven difficulty/topic steering via the Slack MCP.

## Conventions

- Rotate areas so breadth is forced; don't repeat the same area two days running.
- Curated blog links must be real/verified (use WebSearch/WebFetch), never fabricated.
- **Definition of done (MVP):** running `generate_today.py` yields a dated md file, and the Electron
  widget displays today's daily + weekly with working save buttons.

## Additions worth building (beyond MVP)

- **Self-grading:** you attempt the challenge, Claude critiques with specifics (what's right, what's
  missing, the idiomatic version). The eval loop is what makes daily practice actually stick.
- **Breadth heatmap:** track attempts / scores per area (frontend, backend, AI, Go, Rust, …) and render
  where you're thin — makes "generalist breadth" visible and steers the rotation.
- (Plus the hub-wide cross-cutting practices: eval loop, cost telemetry, tracing, ship-it.)
