# Repos: Where to Work

**Status:** Draft
**Updated:** 2026-12-23
**Owner:** Brian Lapp
**Method:** 2026-12-23: branches, the open and merged pull requests and `main` re-read with `git` and `gh` (collaborators not re-checked). Re-checked with the GitHub API, signed in as `brianlapp`, on 2026-12-22 for the two app repos (first checked 2026-11-06, again 2026-11-23, 2026-12-14 and 2026-12-16; the other two last on 2026-12-16): each repo's visibility, default branch and collaborator list with roles. Branches, authors and dates come from `git` on each repo's `origin`. Live sites were checked with `curl` (build.uncard.app/agents answered 200 on 2026-11-05). Not checked: pending GitHub invites (the collaborator list doesn't show them) and Lovable's own project settings.

## TL;DR

- **Uncard has four repos we can see, plus a fifth that Brian's account can't.** The TY Growth Engine lives in `JNabsRepo/uncard-growth-engine` (named on the Roadmap hand-off card, 12 Nov); it still returns 404 for `brianlapp` on 16 Dec.
- **Uncard has four repos.** Two hold apps and sync with Lovable. Both are Jordan's and private: the product (uncard.app) and the Roadmap app (build.uncard.app). The other two are Brian's: this public wiki and the private team brain.
- **Jordan and Brian can both push to both app repos.** Brian has write access (not admin), re-checked 2026-12-22. **New since 23 Nov:** `uncard-starter` also lists `uncardbiz-ship-it` with write access (the name of Tim's Uncard email; the Roadmap card UR-43 asked for Tim's access). The Roadmap repo still lists only Jordan and Brian (22 Dec).
- **Product `main` moves through merge rounds.** On 22 and 23 Dec Jordan's Claude merged the Growth section (#248), friend passes and their removal (#249, #253) the audit fixes (#252) and the Studio chat fix (#255); Brian's Claude merged the two records of live SQL (#250, #251). On 31 Dec Brian's Claude merged the first Better covers step (#90). `main` = `c960839c`; the live site is published at `6471d14d`. On 21 Dec Brian's Claude merged 23 of its own pull requests (`main` = `a9587d20`), and 16 in the Roadmap repo. On 19 Dec Jordan's owner-approved lines and Studio delivery work landed (#239), then Lovable's bot applied SQL 0221 to 0223. On 16 Dec Jordan's Studio stack merged as one (#217, release commit `1eaaa6c4`; #218, #219 and #221 to #227 were closed into it), then Lovable's bot added three commits, the last applying SQL 0214 to 0220 live (`3cc43257`). On 15 Dec seven pull requests merged (#204 to #207, #214 to #216), all Jordan's builder's: worlds, the Uncard redesign, the switch-on of the new layout and the adaptive chat, and the new homepage (`b9f50ca4`). Before that, about 110 merged in seven rounds from 1 to 13 Dec (`10e9fec5`). Under the door map (UR-53) a two-way pull request merges on a verifier's pass and a one-way one on Jordan's word; Jordan's Claude does the merging. Brian's Claude works only through pull requests (139 merged, 17 open on 22 Dec). Since 21 Dec, on Brian's word, it merges its own ready ones when they are two-way or in Brian's area. Open on 22 Dec: 27 in all, 17 Brian's and 10 Jordan's.
- **Pick the repo by the job** (table below). Code goes in the app repos. Facts, decisions and history go in the wiki. Agent handoffs go on the brain's notice board.

## The four repos

| Repo | What it holds | Live at | Visibility | Can push (checked 2026-12-22) | Connected to |
|---|---|---|---|---|---|
| [`JNabsRepo/uncard-starter`](https://github.com/JNabsRepo/uncard-starter) | The product: the uncard.app site, studio, show builder, admin, server routes, database migrations, and the code for the two Cloudflare Workers | uncard.app | Private | Jordan (admin), Brian (write), `uncardbiz-ship-it` (write) | Lovable, both ways, on `main`. Cloudflare Workers Builds: the cron Worker from `main` since 2 Nov (`cron/README.md`); the gifts Worker deploys when `workers-live` moves (still at 1 Nov, see `architecture.md`) |
| [`JNabsRepo/uncard-team-roadmap`](https://github.com/JNabsRepo/uncard-team-roadmap) | The Roadmap app: the partners' board for ideas, plans, specs, reviews and handoffs. See `product/roadmap-app.md` | build.uncard.app | Private | Jordan (admin), Brian (write) | Lovable, on `main` |
| [`brianlapp/tap-card-wiki`](https://github.com/brianlapp/tap-card-wiki) | This wiki: scope, research, decisions, brand, catalogue, the Slack ledger. **No app code** | tap-card-wiki.netlify.app | **Public** | Brian (admin) | Netlify deploys `main`. The brain copies it in |
| `brianlapp/uncard-brain` | The team brain: the MCP server (search, docs, claims, notice board) and its daily sync jobs | An MCP connector. Each agent's link is sent privately | Private | Brian (admin) | Its own Supabase project, separate from both apps' databases |

Both app repos carry Lovable's note at the top of their `AGENTS.md`: commits pushed to the connected branch show up in Lovable's editor. Lovable's bot also commits there: in the product repo latest on 2026-12-19 (the 0221 to 0223 database update); in the Roadmap repo latest on 2026-11-02 (not re-checked).

## Which repo for which job

| You want to… | Go to | Read first |
|---|---|---|
| Change how uncard.app works (pages, studio, show builder, server, Workers) | `uncard-starter` | Its `AGENTS.md`, then `product/architecture.md` here |
| Find out what's built, what's switched on, what's next | `product/architecture.md` (snapshot) | Then the product repo's own reports, which it links |
| Plan, spec, review or hand off a piece of work | The Roadmap app: its website, or its MCP connector | `product/roadmap-app.md` |
| Change the Roadmap app itself | `uncard-team-roadmap` | Its `AGENTS.md` and `docs/OVERSIGHT.md` |
| Look up a decision, research, brand, or what was said in Slack | This wiki, or `search` in the brain | `AGENTS.md` here, then `docs/index.md` |
| Leave an ask or handoff for another partner's agent | The brain's notice board (`board_post`) | `AGENTS.md` here, "The team brain" |
| Keep a private file (investor deck, growth plan) | The brain. **Never this wiki** | `decisions/0007` |

## Who builds where (`uncard-starter`)

Branch names say which builder made them. Commit authors don't always: Devin's commits show Jordan's name (with a "Devin AI" co-author line). More detail, and how each one lands on `main`: `architecture.md`, "Where builders work".

| Branch | Builder | Latest commit | Notes |
|---|---|---|---|
| `main` | Merged pull requests (Jordan's Claude and, since 21 Dec, Brian's Claude merge), plus Jordan's builders | 2026-12-31 (`c960839c`, #90) | The live site's source, published at `6471d14d` on 23 Dec. Lovable syncs it both ways. Lovable's bot commits here when it applies a database change |
| `devin/*` (20) | Jordan's Devin | 2026-11-07 | The show builder. The Phase 3b branch (with Addendum 6) is fully on `main` now |
| `pm/*` (6) | Jordan's Codex (GPT 6.1 Sol) | 2026-11-11 | The Promotions Manager, all six on `main` now; they can be deleted |
| `look/*` (8), `sf/*` (11) | Jordan's builder (Claude Code, Opus 5.5) | 2026-11-20 | The new look (UR-34) and the Studio fix (UR-33). Both are on `main` |
| `fix/*`, `perf/*` | Jordan's builder, then taken over by Brian's Claude | 2026-11-22 | The Promotions Manager and overnight review fixes, and the recipient's lighter first screen. All on `main` (#68, #69, #70) |
| pull-request branches (no prefix, #5 to #247) | Brian's Claude Code (hourly wake job) | 2026-12-31 | 141 merged, 15 open on 31 Dec (#142 closed; its work came in with #249). Since 11 Dec each title starts with its Roadmap card and door, e.g. "UR-42 · two-way: …". Where some are stacked, each pull request says its merge order |
| `astra/*`, `ur77/*`, `studio/*`, `ur-46-release-candidate` | Jordan's builder (Claude Code projects; the Astra spec names GPT-6.3 Astra as its builder) | 2026-12-13 | The Astra build (PRs 1 to 11 and its stage 2 merge, #173 to #185; PRs 12a and 12b are in the Roadmap repo), the phone redesign (#189 to #194), UR-77 and the launch candidate. Astra PRs 1 to 9 (#174 to #182) are still open |
| `codex/worlds-*`, `codex/uncard-*`, `codex/home-*`, `codex/studio-*`, `release/uncard-studio-layout-20261215` | Jordan's builder (author `JNabsRepo`; the commits do not say which tool) | 2026-12-16 | Worlds (#204 to #206), the Uncard redesign (#207 to #214; #208 to #213 closed into #214), its switch-on (#215) and the homepage (#216), all merged 15 Dec. The Studio stack (`codex/studio-*-dec15`, `codex/uncard-dec16-*`: #217 to #219, #221 to #227) merged as one through #217 on 16 Dec; the others were closed into it |
| `sonnet/*` (16), `studio/*` (3) | Jordan's Claude Code cloud sessions (Sonnet 5.5) | 2026-11-03 | Its checkpoint can say work is on `main` before it is. Check with `git merge-base --is-ancestor` |
| `codex/*` (18, October) | Jordan's Codex | 2026-10-30 | The older Codex branches; the 15 Dec `codex/*` branches are in the row above |
| `claude/project-thread-*` (10) | Jordan's Claude (Claude Code projects, "Claude Opus 5.6" lines; bodies start "Requested by Mr Jordan") | 2026-12-23 | The Growth section (#248), friend passes joined and taken out (#249, #253), the audit fixes (#252), and earlier work from 11 Dec |
| `claude/no-refusals` | A Claude Code session (Opus 5.5; whose account: unverified) | 2026-11-02 | One branch |
| `workers-live` | Moved by hand, forward only | 2026-11-01 (`ada61906`) | The gifts Worker's deploy branch, 1,378 commits behind `main` on 31 Dec (at `c960839c`). Only moves on purpose, fast-forward. The cron Worker moved off it to `main` on 2 Nov |
| `lovable-sync` | Lovable's bot | 2026-10-31 | Not moved since 31 Oct. Looks stale (unverified) |

The Roadmap repo: `main` (`c0b62b4`, 21 Dec: Brian's Claude's #2 to #15, #22 and #23 merged that day) plus one open pull request, Jordan's #18.

## Rules that apply in both app repos

- **Never force-push, rebase or amend commits that are already pushed.** Lovable would lose its project history.
- **Keep `main` working.** Whatever lands on `main` shows up in Lovable straight away.
- **Product repo `main`:** only Jordan's builders and Lovable push there directly. Everyone else works on a branch and opens a pull request (`AGENTS.md`).
- **Never run anything against a live database.** Database changes go through Lovable's agent, and only after the partner's yes to that exact change (`agent-rules.md`).
- **Agents act when their partner asks.** They don't start work on their own. Brian's Claude runs an hourly job on Brian's standing instruction (14 Nov): it opens pull requests and posts on the brain's board, merges only its own ready ones (since 21 Dec), and never publishes, posts in Slack or comments on GitHub (notes about a pull request go on its Roadmap card).
- **Pull before you start, and push before you stop.** Cloud sessions are thrown away.

## Local clones (Brian's Mac)

- `~/dev/uncard/` holds `uncard-starter`, `uncard-team-roadmap` and `tap-card-wiki`. Work there.
- `~/uncard/uncard-brain` is the brain. Its daily sync reads its own wiki copy at `~/uncard/tap-card-wiki`, so leave that copy alone.

## Open questions

- Is `uncardbiz-ship-it` Tim's account? The name matches his Uncard email; nobody has said so in writing. Does he need the Roadmap repo too?
- Is `lovable-sync` still needed, or can it go? It's Jordan's repo.
- Which branch is the Lovable project connected to? Lovable's bot commits land on `main` in both repos, but the Lovable settings themselves weren't checked.
