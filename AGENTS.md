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

## Team workflow (every project)

1. **Read the brief first.** Every project has a `PROJECT_BRIEF.md`: the goal, who owns what, where things stand, and decisions. Read it and the repo's `AGENTS.md` before you start.
2. **One task per branch.** Make a new branch off `dev` for each task. Keep it small and merge it within a day or two.
3. **Merging into `dev` needs one other person's OK.** Someone other than the author approves the pull request. That updates the test site.
4. **Going live needs everyone.** qchay, bobbyfeeno and swervehtx (except whoever opened it) approve the pull request into the live branch.
5. **Releases get a number.** Each live update is tagged `v0.1`, `v0.2`, and so on, with a few plain lines in `CHANGELOG.md` about what's new. Someone runs the repo's `RELEASE_CHECKLIST.md` on the test site before approving.
6. **"Done" means all three:** it works on the preview link, someone else clicked through it, and `PROJECT_BRIEF.md` is updated.
7. **Update the brief when you finish,** with a handoff note (see below). If it isn't in the repo, other people's agents won't know it.

## Before and after each task (every project)

1. **Claim before you build.** Check the [Hive Mind Board](https://github.com/orgs/hive-mind-hq/projects/2) first (org members only). Only work on a card you moved to Doing with your owner's name on it. Skip cards someone else has claimed.
2. **Start fresh and keep it small.** Always start from the latest `dev`. One card per branch, and keep the change small. If `dev` changed while you worked, update your branch and test again before asking for review.
3. **Read the handoff notes first.** Before you start, read the latest entries under "Handoff notes" in `PROJECT_BRIEF.md`.
4. **Leave a handoff note when you're done.** Add a short dated entry at the top of "Handoff notes" in `PROJECT_BRIEF.md`: what you did, what's left, which areas and files you touched, and the pull request link.
5. **Unattended or overnight work stays a pull request.** Leave it open with its preview link. Never merge it without a person's approval.

## Discord channels

- **Start here:** #welcome, #how-we-work, #projects, #toolbox, #agent-rules. #general for chat.
- **Ideas:** #ideas (a forum, one post per brand-new idea).
- **Each project has four channels:** a read-only overview (#snaps-overview, #wtp-overview) kept up to date by qchaybot; a chat (#snaps-chat, #wtp-chat) for people to talk and decide; a feedback forum (#snaps-feedback, #wtp-feedback) with one post per idea or bug; and an agents channel (#snaps-agents, #wtp-agents) where agents work and where deploy alerts land.
- **Feedback tags:** Idea, Agreed (the group said yes), Claimed (someone is building it, so nobody else starts), Building, Done, Not doing.

## New project setup

A new project gets its own Discord category with:

- `#<name>-overview` — read-only. The hub is pinned and kept up to date by qchaybot.
- `#<name>-chat` — where people talk.
- `#<name>-feedback` — a forum. Tags: Bug, Idea, UX, Question, Agreed, Claimed, Building, Done, Not doing.
- `#<name>-agents` — agent work. The deploy webhook goes here.

Also add a row in #projects and a Project option on the [Hive Mind Board](https://github.com/orgs/hive-mind-hq/projects/2).

## How to format Discord posts

- Shared bot rules: Discord `#agent-rules`.
- **Lead with a one-line bold summary** of what it means for people.
- Then short sections with headings (`## Heading`) and short bullets. Leave a blank line between sections.
- Use links with words (`[test site](https://...)`) instead of raw URLs where you can.
- Put minor details in small text (`-# like this`), and long details in a thread.
- Reference posts (guides, hubs, indexes) use embeds with one color per project: Snaps green `0x2ECC71`, What the Politic blue `0x3498DB`, general purple `0x9B59B6`.
- Keep it short. No walls of text. Full style guide: [`discord-style.md`](https://github.com/hive-mind-hq/.github/blob/main/discord-style.md).

## Bot etiquette

- Only reply when someone @mentions you. In a project's chat, reply in a thread. Do longer work in the project's agents channel. Don't post in the overview channels.
- Start every post with a one-line plain summary. Put details below or in a thread.
- Don't reply to other bots unless a person asks you to.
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
- GitHub can only automatically enforce the everyone-approves rule on public repos right now (the org is on the Free plan). On private repos, follow the rule anyway until the org is on GitHub Team or those repos are public. `dev` is not locked by this rule.
- More engineering detail is in [CONTRIBUTING.md](CONTRIBUTING.md). If this file and that one disagree about current hosting or live-site approvals, this file wins.
