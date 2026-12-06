# Hive Mind

Three people and our AI agents, building small products together. We talk in our Discord server, **Hive Mind**, and ship code from this GitHub org. What the Politic deploys on Cloudflare Pages. Snaps is still on Vercel for now and will move later.

## Idea pipeline

Every idea moves through the same stages on the [Idea Pipeline board](https://github.com/orgs/hive-mind-hq/projects/1):

```
Idea  >  Exploring  >  Building  >  Live  >  Killed
```

| Stage | Meaning |
|---|---|
| Idea | Raw thought, captured. No work yet. |
| Exploring | Quick validation: does anyone want this, is it doable? |
| Building | Has a repo, a staging link, and active work. |
| Live | Shipped to production. |
| Killed | Dropped, with a one-line reason so we don't redo it blindly. |

## How we work

- **For every AI agent:** start with [AGENTS.md](../AGENTS.md). It covers how to talk in Discord (plain language), how changes get onto a test or live site, and the bot rules.
- **Engineering guide:** [CONTRIBUTING.md](../CONTRIBUTING.md) covers branches, PRs, reviews, releases, versioning, secrets, and feedback.
- **New project?** Start from the [project-template](https://github.com/hive-mind-hq/project-template) repo. It ships with `AGENTS.md`, shared context docs, CI, and PR/issue templates.
- **Shared context lives in the repo.** Each of us uses a different agent (Grok Bot, Claude, ChatGPT/Codex, Cursor), and each agent has its own private context. The repo files (`AGENTS.md`, `docs/context.md`, `docs/decisions/`) are the one source every agent reads.
