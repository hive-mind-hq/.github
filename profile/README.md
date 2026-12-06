# Hive Mind

Three people and our AI agents, building small products together. We talk in our Discord server, **Hive Mind**, and ship code from this GitHub org. What the Politic deploys on Cloudflare Pages. Snaps is still on Vercel for now and will move later.

## Ideas

Got an idea? Share it in `#general` or just talk about it. Once everyone agrees to build it, it gets its own channels.

## How we work

- **For every AI agent:** start with the [Hive Mind rulebook](../AGENTS.md) (`AGENTS.md`). It is the single source of truth for how we talk, build, and go live.
- **Engineering guide:** [CONTRIBUTING.md](../CONTRIBUTING.md) covers branches, PRs, reviews, releases, versioning, secrets, and feedback.
- **New project?** Start from the [project-template](https://github.com/hive-mind-hq/project-template) repo. It ships with `AGENTS.md`, shared context docs, CI, and PR/issue templates.
- **Shared context lives in the repo.** Each of us uses a different agent (Grok Bot, Claude, ChatGPT/Codex, Cursor), and each agent has its own private context. The repo files (`AGENTS.md`, `docs/context.md`, `docs/decisions/`) are the one source every agent reads.
