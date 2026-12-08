# Growth Journal

Personal career growth journal for tracking daily work, getting Claude's review, and building a self-assessment aligned to Deloitte's SWE Expectations Framework.

## Features

- **Work Log** — Calendar view, click any date to journal. Saves raw notes + Claude's professional bullet points side by side.
- **Reflection** — Daily and summary views: what went well, what could be better, action items.
- **Self-Assessment Builder** — Cumulative RT-ready bullets mapped to the 4 Deloitte framework sections (Delivery & Processes, Business Context & Communication, Role Expertise, Leadership & Org Contribution), each tagged SDE2 or SDE3.

## Two Modes

| Mode | When | Storage | Review |
|------|------|---------|--------|
| **Claude Artifact** | Opened via `claude.ai/artifact/...` | Claude db (synced, Claude-readable) | Claude auto-fills via ArtifactData |
| **Web App** | Opened via GitHub Pages or Vercel | Browser localStorage | Export → paste in chat → import JSON |

## Deployment

The app is a single `index.html` — no build step, no dependencies beyond Google Fonts CDN.

**GitHub Pages:** Push to `main`, enable Pages in repo settings → `Settings > Pages > Source: main / root`.

**Vercel:** Connect this repo in Vercel dashboard, framework = Other, root = `/`.

## Claude Artifact

For the full integrated experience (Claude reads and writes directly):
[Open in Claude](https://claude.ai/artifact/3Lena5Eid8PAMP6E1rKJei)
