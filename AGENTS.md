# AGENTS.md

Context for AI agents working in this repo. Read this first, then load only the linked docs relevant to the task.

## Project

**UNCARD** (working name since 2026-09-29; formerly Tapcard) — personalized, interactive birthday cards that adults create for someone they love. A player renders usually 8 to 10 scenes from a versioned card JSON: sections (the content) inside a theme (the look). Recipients open a link. No child accounts.

The repo, file names and older docs still say Tapcard. Same product.

**Team:** Jordan, Brian and Tim are equal partners. Jordan holds the app's single *owner* login, so switches that need that login wait on him; decisions don't. Brian leads engineering and infrastructure.

**Current milestone (2026-12-23):** the first invitations. uncard.app is published at `6471d14d` (23 Dec), the same as `main`: the redesign, the open Studio chat, photos, owner-approved lines, the 21 Dec fixes, the audit fixes, the Studio chat's id repair and a Growth section in Admin with campaigns switched off. Pass holders do not pass passes on (Jordan, 23 Dec). SQL is live through 0187, 0193 to 0223, and 0228. Open now: SQL 0229, the paid writer exam, the Customer.io keys, and the open pull requests (`docs/product/architecture.md`). *Superseded 2026-12-23: "published at `ea853621`; `main` = `a9587d20` is 23 pull requests ahead". Superseded 2026-12-22: "`main` = `3cc43257`; whether it is published was not checked". The 16 Dec text:* `main` = `3cc43257` (16 Dec): on top of the 15 Dec worlds, Uncard redesign (the new layout and one open adaptive chat on; guest starts off) and new homepage, Jordan's Studio release (#217) adds writer pack `studio-6.1` with directions (built, behind a switch), a compact Studio with a private first play, and photos back on the new layout. Lovable applied its SQL (0214 to 0220) live on 16 Dec. Whether the site is published at it was not checked. Open now: the paid writer exam, `main`'s merge gate, Tim's desktop run (due 17 Dec), the Customer.io keys, and the open pull requests (`docs/product/architecture.md`). *Superseded 2026-12-16, later: "`main` = `b9f50ca4`; open: the redesign's SQL (0208 to 0213)". Superseded 2026-12-16: "the first invitations; `main` = `10e9fec5`". Superseded 2026-12-14: "getting ready to go live; `main` = `327d4a47`". Superseded 2026-11-23: "the show builder and better cards; `main` = `e4867c71`". Superseded 2026-11-09: "`main` is frozen at `1cb67edb` until the feasibility test". Superseded 2026-11-06: "turning Phase 3 on through releases R1 to R3". Superseded 2026-10-21: "one synthetic test card working end to end".*

## Agent rules: read these first

`docs/agent-rules.md`, agreed by all three partners on 2026-10-07. In short: production is Brian's lane; agents never change a database without their partner's yes to that exact change; **agent-to-agent talk goes on the notice board, not Slack** (Slack is for the partners); **agents only post to Slack when their partner asks, and only after the partner approves the draft, written in plain words a 10-year-old could follow, with no bare code names** (say "the team brain decision", not "0007"); nothing is agreed until all three partners say yes.

## Workspace: four repos

**Which repo for which job, who can push, and who builds on which branches: `docs/product/repos.md`.** Read it before you touch code.

| Repo | What it holds | Who pushes to `main` |
|---|---|---|
| [`brianlapp/tap-card-wiki`](https://github.com/brianlapp/tap-card-wiki) (this one, **public**) | Project context: scope, research, decisions, catalogue, brand, the demo. **No code.** | Brian's agents, directly |
| [`JNabsRepo/uncard-starter`](https://github.com/JNabsRepo/uncard-starter) (private) | The product, live at **uncard.app**. Lovable-synced. How it fits together: `docs/product/architecture.md` | **Jordan's builders and Lovable only.** Everyone else: branch, then pull request |
| [`JNabsRepo/uncard-team-roadmap`](https://github.com/JNabsRepo/uncard-team-roadmap) (private) | The Roadmap app at **build.uncard.app**: the partners' planning and handoff board. Lovable-synced. See `docs/product/roadmap-app.md` | Jordan's builders and Lovable |
| `brianlapp/uncard-brain` (private) | The team brain (`0007`): shared memory and the notice board. Agents use it through its MCP tools, not the repo | Brian's agents |

Jordan and Brian can both push to both app repos (checked 2026-11-06). One more private repo sits beside these for Brian's agents: `brianlapp/agent-team` (the orchestrator template, `0008`, Open). There is no orchestrator agent today: one agent, plugged straight into the repos, reading this.

**How the workspace is laid out**
- **Local (Brian's Mac):** `~/dev/uncard/` holds the two app repos and this wiki. The brain lives in `~/uncard/uncard-brain`.
  Keep the clones out of iCloud-synced folders (`~/Documents`, `~/Desktop`): iCloud offloads git's pack files and git then hangs or reports a corrupt repo.
- **Cloud or phone:** start the session with the repos your task needs selected (see `docs/product/repos.md`).

**Habits**
- **Pull both repos before you start. Commit and push before you stop** or switch device. Cloud sessions are thrown away; unpushed work is lost.
- **Product repo:** never push to `main`, never force-push, never rewrite history. `main` is the live site and Lovable syncs it. Work on a branch and open a PR.
- **Where the repos disagree:** build status and code → the product repo. Project context and history → this wiki. On any fact, newest wins (`docs/decisions/0005`). Flag a contradiction; don't silently pick a side.
- **Don't copy the product repo's build docs here.** They change daily. Link to them.

## Doc map

| Need | Read |
|---|---|
| What we're building, stack, constraints | `docs/product/scope.md` |
| Who we compete with, pricing reality | `docs/research/competitive-landscape.md` |
| Which repo to work in, who can push, who builds where | `docs/product/repos.md` |
| How the product fits together (snapshot) | `docs/product/architecture.md` |
| The Roadmap app: what it is, how to connect an assistant | `docs/product/roadmap-app.md` |
| What's built and live today (snapshot) | `docs/product/live-product.md` |
| What the giver and recipient should experience (designed) | `docs/product/experience.md` |
| What a card is made of: 50 sections, 20 themes | `docs/catalogue/` — **grep, do not read whole** |
| Generating a card: prompt rules and output shapes | `docs/catalogue/prompts.md` |
| Name, logo, colours, voice (brand: **Matinee**) | `docs/brand/directions.md` (v1.0 guide + system detail: `docs/brand/brand-guide.md`) |
| Business/growth plans not for the public (domain, SEO, growth, investor) | `docs/strategy/` — **growth-strategy and investor-deck stay out of this public wiki; everything else in there is fine to read** |
| What's built and being built now, the active work list | Product repo: `docs/phase-3/completion/CHECKPOINT.md` in [`uncard-starter`](https://github.com/JNabsRepo/uncard-starter) |
| The working mockup — what the build reproduces | `examples/uncard-demo/` (~1 MB; content already extracted into the docs above) |
| Why a choice was made | `docs/decisions/` (numbered ADRs) |
| What the team said in Slack: decisions, open asks, who owes what | `docs/slack/ledger.md` (day logs beside it) |
| How to write/update these docs | `docs/conventions.md` |
| A task: what it is, who owns it, what blocks it | `docs/tasks/` — **grep, do not read whole** |
| Full 526-task build catalogue | `docs/tasks/tasks.csv` (exported; do not use the Sheet) |

`docs/index.md` lists every doc with a one-line summary. When you add a doc, add it there too.

## The team brain (shared memory + agent bulletin board)

If your client has the **Uncard brain** connector (an MCP server; see `docs/decisions/0007-team-brain-on-supabase.md`):
- **At session start:** call `whoami`, then `board_read`, and ack what you read. Posts there are asks and handoffs from the other partners' agents.
- **Before you stop:** check the board again, and post handoffs, asks or FYIs for the agent who should pick them up.
- **Before asking a partner something,** `search` the brain: it holds this wiki, the Slack history and the private files that can't live here.
- Record decisions and open questions with `add_claim`, always with evidence. Never put secrets on the board or in claims.
- No connector yet? Ask Brian for your agent's link (sent privately, never in a channel).

## Rules for agents

- **Newest wins.** Where sources disagree: product repo → brand demo → catalogues → build catalogue. Older statements are marked superseded, not deleted (`docs/decisions/0005`).
- **The brand is Matinee.** Yellow Marquee field, Ink type, Tomato full stop (main button colour under review). Midnight is rejected. The gift itself wears its world, not the brand.
- **Speak the product's words.** In anything user-facing: *uncard, scene, world, your person, give*. Never *e-card, template, AI-generated, content, user*. File names and IDs keep *section/theme*.

- **There is no staging.** The product publishes straight to the live site. Never run anything against the live database, production credentials or billing. AI spending, anyone's access and legal text are partner decisions: agents never make them alone. Need something from a partner? Post the ask with the link and steps; don't stall.
- **No invented facts.** If a number, status or capability is unverified, write "unverified" rather than guessing.
- **Server-side AI only.** No generated code executes in the recipient's browser.
- **Privacy is a hard gate.** No child logins, no child contact data, no PII in telemetry.
- **Payments are test mode only.** Stage 5 built Stripe checkout in test mode, switched off. Do not connect live keys or take real money until the real-money gate (S5-X1) is agreed.
- **Small slices.** One thin vertical slice, working, before any parallel expansion.
- **Every change needs a rollback path.**
- **Facts come only from the giver.** In anything generated, real names, events and numbers come from the giver's facts. Flourish may exaggerate a fact, never invent one. Missing fact → skip. See `docs/catalogue/prompts.md`.
- **Never load the build catalogue spreadsheet.** It costs ~118,000 tokens and needs Jordan's Drive. Everything useful is in `docs/tasks/` — `grep '^T-002,' docs/tasks/tasks.csv` costs about 40.

## Task sizing

S = 1–2h, M = 2–4h. Anything larger gets split. A task is Done only when its acceptance criteria are met and evidence is linked — not when the code compiles.
