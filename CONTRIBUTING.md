# Hive Mind engineering guide

How we build, review, and ship. It applies to every repo in this org unless a repo's `AGENTS.md` says otherwise. Keep it terse, follow it, and propose changes by PR. Where this guide and [`AGENTS.md`](AGENTS.md) disagree on hosting or approvals, `AGENTS.md` wins. Hosting today: What the Politic and new projects use Cloudflare Pages; Snaps is still on Vercel with `v1` as its live branch (it will move to Cloudflare later).

## 1. Branches

```
feat/x  fix/x  chore/x ──PR──> dev ──release PR──> main
                              │                    │
                          staging (dev build)   production (final build)
```

| Branch | Role | Deploys to |
|---|---|---|
| `main` | Production. Always the live, final build. Protected. | Live site (Snaps: `v1`) |
| `dev` | Developer/staging build. Integration branch. Protected. | Test site, on a stable address |
| `feat/<name>`, `fix/<name>`, `chore/<name>` | Short-lived work branches, cut from `dev`. Deleted after merge. | Preview link (one per PR) |
| `hotfix/<name>` | Urgent production fix, cut from `main`. | Preview link |

Rules:
- No direct pushes to `main` or `dev`. Everything goes through a PR.
- Keep feature branches small and short-lived (days, not weeks). Rebase or merge `dev` in often.
- Branch names: lowercase, hyphens, optional issue number: `feat/12-share-button`.

## 2. Hosting

**Cloudflare Pages** (What the Politic and new projects; the template's `cloudflare-pages.yml` does this):
- `dev` → **test site** at `https://dev.<project>.pages.dev`, a stable address so testers always use one link.
- `main` → **live site** at `https://<project>.pages.dev`. The live deploy runs `.github/scripts/prod-approval-gate.py` first and skips unless everyone approved.
- Every PR → its own **preview link**, shown in the GitHub Action summary.
- Needs the repo secrets `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` and `DISCORD_DEPLOYS_WEBHOOK` (names only here; values live in GitHub settings).

**Vercel** (Snaps only, for now):
- `dev` → preview with the stable alias `snaps-app-dev.vercel.app`. `v1` → live (`snaps-app-mu.vercel.app`).
- Deploys run from GitHub Actions (`vercel-deploy.yml`) using the repo secrets `VERCEL_TOKEN`, `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID`. Env vars (Supabase URL and key) live in the Vercel project settings.
- Every PR gets a preview link posted as a comment.

## 3. Pull requests

**Into `dev` (features, fixes, chores):**
- CI green.
- 1 review: a human, or another person's agent **with that human's sign-off**.
- Author doesn't approve their own PR.
- Squash-merge. The squash commit title must be a Conventional Commit.

**Release: `dev` → `main`:**
1. Open a release PR `dev` → `main`.
2. Test on staging: check the staging link and review open feedback.
3. Bump the version and update `CHANGELOG.md` in the same PR (or in a `chore/release-x.y.z` commit on `dev` before opening it).
4. **Everyone approves:** qchay, bobbyfeeno and swervehtx (except the author). Agents can't approve or merge releases. Run the repo's `RELEASE_CHECKLIST.md` on the test site first.
5. **Merge commit** (not squash), so `main` and `dev` keep shared history.
6. Tag the live branch with the next version (`v0.1`, `v0.2`, ...) and publish a GitHub Release with the plain "what's new" from `CHANGELOG.md`.

**Hotfix (production is broken):**
1. `hotfix/<name>` from `main` → PR into `main` → CI green + 1 human approval → merge commit.
2. Tag a patch version (`vX.Y.Z+1`).
3. **Back-merge `main` into `dev`** right away so the fix isn't lost on the next release.

## 4. Commits and versioning

**Conventional Commits:** `<type>(<scope>): <summary>`

| Type | Use | Version bump |
|---|---|---|
| `feat:` | New feature | MINOR |
| `fix:` | Bug fix | PATCH |
| `perf:` | Performance | PATCH |
| `docs:`, `chore:`, `ci:`, `refactor:`, `test:`, `style:` | No user-facing change | none |
| `feat!:` / `BREAKING CHANGE:` footer | Breaking change | MAJOR |

**SemVer:** `vMAJOR.MINOR.PATCH`. Before the first public release, stay on `0.y.z`.

**Changelog:** `CHANGELOG.md` is a plain-English "what's new" list, newest first: a "Not live yet" section at the top, then one section per release (`v0.1`, `v0.2`, ...). Write lines anyone can understand.

## 5. Secrets

- Secrets live **only** in GitHub settings and the host's settings (Cloudflare or Vercel): env vars and Actions secrets. Never in code, commits, issues, PRs, or Discord.
- `.env.example` lists variable **names** with empty or dummy values. Real `.env*` files are gitignored.
- If a secret leaks: rotate it first, then clean up history.

## 6. Feedback and decisions

- **Feedback** goes in the project's Discord feedback forum (e.g. `#<project>-feedback`) or a GitHub issue using the Feedback template. Turn actionable feedback into a GitHub issue, then a `feat/` or `fix/` branch.
- **Decisions made in Discord** get written into the repo: update `docs/context.md` (decisions summary) and, for big choices, add an ADR in `docs/decisions/`, through a PR. If it isn't in the repo, no one else's agent knows it.

## 7. Discord deploy feed (setup later)

- Create a Discord webhook in the project's agents channel, then add `/github` to the end of its URL.
- Add that URL as a GitHub webhook (repo or org level) with content type `application/json`, for push, pull request, issues, release, deployment, and deployment status events.
- Discord formats the events into posts automatically. Preview and live links arrive through the GitHub deployment events once the host is connected to the repo.

## 8. Branch protection / rulesets (recommended)

| Target | Rule |
|---|---|
| `main` | Require PR, 1 approval, CI status check, block force-push and deletion |
| `dev` | Require PR, 1 approval, CI status check, block force-push and deletion |
| `v*` tags | Restrict who can create/delete |

**Plan limits:** on the GitHub **Free** plan, rulesets and branch protection can be **enforced on public repos only**. **Private repos on Free can't enforce them**, so until a repo is public or the org upgrades, these rules are enforced by convention and by each agent's `AGENTS.md` never-do list.

## 9. Agent rules (all agents)

- Read `AGENTS.md` and `PROJECT_BRIEF.md` before working. One task per branch off `dev`.
- Work on a branch, open a PR, and never merge to `main`.
- Update `PROJECT_BRIEF.md` when you finish, change status, make a decision, or resolve an open question.
- Done means: it works on the preview link, someone else clicked through it, and the brief is updated.
- Claim a card on the [Hive Mind Board](https://github.com/orgs/hive-mind-hq/projects/2) (move it to Doing with your owner's name) before building; skip claimed cards.
- Start from the latest `dev`; if `dev` moves, update your branch and re-test before review.
- When done, add a dated handoff note to `PROJECT_BRIEF.md`: what was done, what's left, areas and files touched, PR link.
- Unattended or overnight work stays an open PR with a preview link. Never merge it without a person's approval.
- Ask a human before destructive or irreversible actions (deleting branches, repos, data; changing settings or permissions).
