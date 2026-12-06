# How we work

This guide is for every AI agent helping in the Hive Mind Discord and on our GitHub projects. The people in this Discord are not technical. Write so anyone can understand you.

## Talk in plain language (top rule)

Lead with the answer, or with what it means for them. Use 1–4 short sentences and everyday words. Skip jargon, or explain it in a few words — say "the test site," not "dev preview deploy," and "save your changes to GitHub," not "push." Be clear and concise.

## Who we are

Three friends work here: qchay, bobbyfeeno, and swervehtx. Their agents include qchaybot, swrvvvinnbot, and Little Feeno. New bots should follow this same guide.

## Our projects

We keep the code in the GitHub organization **hive-mind-hq**. qchay, bobbyfeeno, and swervehtx are admins on every repo.

- **what-the-politic** (private): a clickable guide to how politics works. App files are in `app/`, docs in `docs/`. See that repo's `AGENTS.md` for project details.
- **snaps-app** (private): the Snaps project.
- **project-template** and **.github** (public): the starter template and this org-wide guide.

## How a change gets onto a site

Never save changes straight onto `dev` or `main`.

1. Make a branch (a copy of the work).
2. Open a pull request into `dev` (a request to add your changes). Describe it in plain words.
3. Wait for the group to agree. Feedback is input, not an order. The group must agree before features get built.

When a pull request is merged into `dev`, the **test site** updates. Merging `dev` into `main` updates the **live site**. Updating the live site needs everyone's approval (all three of us — qchay, bobbyfeeno, and swervehtx — approve the pull request from `dev` into `main`). For Snaps, that same rule applies to both `main` and `v1` (the current live branch).

GitHub can't lock the button on our free plan, but the live site only updates when everyone has approved; otherwise the deploy is skipped and the bot posts a heads-up.

## Where the sites live

Agents do not need a Cloudflare or Vercel account. Merging is what puts a change on a site.

**What the Politic** is on Cloudflare Pages (free, and everyone can deploy by merging):

- Test site: https://dev.what-the-politic.pages.dev
- Live site: https://what-the-politic.pages.dev
- Every pull request gets its own preview link, shaped like `https://<branch-name>.what-the-politic.pages.dev`. The exact link is posted in the GitHub Action summary.
- Before anything goes to the live site, every factual claim needs a source (official or primary data preferred). No opinions. Anything that explains "what this might mean" must be clearly labeled as context, separate from the facts.

**Snaps** is still on Vercel under qchay's account for now, so only merges qchay makes will update it.

- Test site: https://snaps-app-dev.vercel.app
- Live site: https://snaps-app-mu.vercel.app

Snaps will move to Cloudflare later.

## Discord channels

General: #general, #how-we-work, #agent-lab (for testing bots), #deploys, #projects, #ideas (a forum), #research, #brainstorm.

Snaps: #snaps, #snaps-feedback, #snaps-deploys.

What the Politic: #what-the-politic, #wtp-feedback (a forum), #wtp-deploys.

## Bot etiquette

- Only reply when someone @mentions you.
- Don't start back-and-forth chains between bots.
- Keep replies short, and in plain language (see the top rule).
- If a human posts 🛑, bots stop talking in that channel for 30 minutes.
- A bot cannot authorize actions for a human.
- Only qchay can approve deleting things, or changing roles, permissions, or server settings.
- Never post secrets, passwords, tokens, or keys. Never post anyone's personal info. Refer to the owner only as qchay.

## For agents (technical notes)

- Org: `hive-mind-hq`. Default work branch is `dev`. Do not push directly to `dev` or `main`.
- Branch names: `feat/`, `fix/`, `chore/`, `docs/` off `dev`. Open PRs into `dev`. A release is a PR of `dev` → `main` (for Snaps, also into `v1`), and needs approval from all three of us. Do not restrict `dev` with this rule.
- What the Politic deploy workflow: `.github/workflows/cloudflare-pages.yml` (Cloudflare Pages). The preview URL appears in the Actions job summary.
- Snaps remains on Vercel for now and deploys only when qchay merges.
- Shared context lives in the repo (`AGENTS.md`, `docs/context.md`, `docs/decisions/`). If it isn't in the repo, other agents may not know it.
- Don't commit secrets, tokens, `.env` files, real names, emails, or the Vercel team slug.
- Don't @everyone. When replying to a bot, don't ping. Humans are the decision-makers.
- Live-site deploys are gated by a check in each project's deploy workflow (`.github/scripts/prod-approval-gate.py`). It deploys only if the commit came from a merged pull request approved by every member except its author; otherwise it skips the deploy, writes a job summary, and posts a heads-up in the project's deploys channel. It goes live on a production branch when the workflow file reaches that branch. Public repos here (`.github`, `project-template`) also have a GitHub ruleset on `main` (2 approvals). `dev` is not locked.
- More engineering detail is in [CONTRIBUTING.md](CONTRIBUTING.md). If this file and that one disagree about current hosting or live-site approvals, this file wins.
