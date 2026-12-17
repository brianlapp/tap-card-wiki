# Doc Index

Every doc in this wiki, with a one-line summary so an agent can decide what to load without opening files. Keep this current — a doc that isn't listed here effectively does not exist.

## Start here

The working mockup — the line of truth — is outside `docs/`: `examples/uncard-demo/` (see `examples/README.md`).

| Doc | Summary | Status | Updated |
|---|---|---|---|
| `start-here.md` | Landing page: what this is, why it exists, how to use it | Draft | 2026-10-21 |
| `agent-rules.md` | Agent rules (our SOPs): stay in your lane, database safety, Slack posts approved and in plain words, how we agree to things | Agreed (7 Oct meeting) | 2026-10-07 |

## product/

| Doc | Summary | Status | Updated |
|---|---|---|---|
| `product/scope.md` | What Tapcard is, tech stack, constraints, team, phases (partly superseded — see its update note) | Draft | 2026-10-06 |
| `product/live-product.md` | What's live at uncard.app: the launch version published by 11 Dec, no invitations yet, what changed since 23 Nov; older snapshots kept below as history | Draft | 2026-12-14 |
| `product/architecture.md` | How the system fits together at `main` `10e9fec5` (13 Dec): what changed since 22 Nov (the launch version, email, the Astra build, the phone redesign), the Workers, the models, live SQL, the switch register, how a change reaches the live site, open pull requests, where builders work | Draft | 2026-12-14 |
| `product/repos.md` | The four repos (two Lovable-synced app repos, the wiki, the brain): what each holds, who can push (checked 2026-12-14), which repo for which job, who builds on which branches | Draft | 2026-12-14 |
| `product/roadmap-app.md` | The partners' Roadmap app at build.uncard.app: how work moves through it, roles, the three doors, how to connect an assistant, open pull requests, live status | Draft | 2026-12-14 |
| `product/experience.md` | Nine-beat arc, giver's five steps, Studio, sharing controls, hosting and keepsake | Draft | 2026-09-30 |
| `product/user-stories.md` | Stories for the first end-to-end slice | Not written | — |
| `product/card-schema.md` | Versioned card JSON contract and scene registry | Not written | — |

## catalogue/

What a card is made of. **Grep the CSVs; don't read them whole.**

| Doc | Summary | Status | Updated |
|---|---|---|---|
| `catalogue/README.md` | How sections and themes combine, how to query, the numbers | Draft | 2026-09-30 |
| `catalogue/sections.csv` | 50 sections: category, age fit, tone, effort, wave, wow | Draft | 2026-09-30 |
| `catalogue/section-details.csv` | Prompt template, example, giver inputs, watch-outs per section | Draft | 2026-09-30 |
| `catalogue/themes.csv` | 20 themes: family, age fit, tone fit, effort, look capacity | Draft | 2026-09-30 |
| `catalogue/theme-details.csv` | Prompt template, examples, fixed DNA, watch-outs per theme | Draft | 2026-09-30 |
| `catalogue/theme-kits.csv` | Every kit option: type, layout, motif, motion, interaction | Draft | 2026-09-30 |
| `catalogue/palettes.csv` | 120 palettes with contrast ratios | Draft | 2026-09-30 |
| `catalogue/theme-section-fit.csv` | 488 theme × section pairings | Draft | 2026-09-30 |
| `catalogue/prompts.md` | Shared prompt preambles, output shape, originality rule | Draft | 2026-09-30 |
| `catalogue/legend.md` | Columns, rating scales, gender note, author's assumptions | Draft | 2026-09-30 |
| `catalogue/samples.md` | Six imaginary recipients, catalogue vs demo builds | Draft | 2026-09-30 |
| `catalogue/reference.md` | Jordan.EXE lineage and parked ideas | Draft | 2026-09-30 |

## brand/

| Doc | Summary | Status | Updated |
|---|---|---|---|
| `brand/directions.md` | UNCARD brand (Matinee): logo, colour, type, voice | Accepted | 2026-09-30 |
| `brand/logos/` | v0.1 logo pack, SVG + PNG, both directions | Draft | 2026-09-30 |
| `brand/brand-guide.md` | v1.0 brand guide + system vs. `directions.md`: new tokens, components, conflicts flagged | Draft | 2026-10-06 |
| `brand/system/` | v1.0 assets not already in `logos/`: tokens, components, illustrations, fonts (OFL), favicon | Draft | 2026-10-06 |

## research/

| Doc | Summary | Status | Updated |
|---|---|---|---|
| `research/competitive-landscape.md` | Ecard incumbents, custom-song vendors, one free direct competitor, pricing implications | Draft | 2026-09-30 |
| `research/competitor-teardown-ari-gateaux.md` | Hands-on teardown of personalized-birthday-games.com | Not written | — |
| `research/parent-willingness-to-pay.md` | What adults actually pay for kids' digital gifts | Not written | — |
| `research/creation-flow.md` | Research-backed creation flow, landing to paid: intake, AI-disclosure penalty, pricing | Draft | 2026-10-06 |
| `research/checkout.md` | Checkout research: paywall placement, payment methods, price testing, tax | Draft | 2026-10-06 |
| `research/sharing-referral-loop.md` | Sharing and referral loop design, incentives, measurement | Draft | 2026-10-06 |
| `research/recipient-attention.md` | Holding the recipient's attention: generator rules, metrics, analytics events | Draft | 2026-10-06 |

Ingested 2026-10-06 from the 2026-10-02 Slack drop (`slack/ledger.md`). Each carries the research agent's own findings, not re-verified here — see each doc's Method line and Open questions.

## strategy/

| Doc | Summary | Status | Updated |
|---|---|---|---|
| `strategy/domain-tracking-seo.md` | Domain, tracking and SEO plan: uncard.gifts vs. uncard.app, measurement, SEO/AI-answer plan. Replaced by the Combined SEO-AEO Plan of 20 Oct (private, in the team brain) | Superseded | 2026-10-21 |

**Held, not ingested:** "Uncard growth strategy" (.pdf) and "UNCARD investor deck" (.pdf), both posted by Jordan in Slack #non-build-stuff on 2026-10-02 — **Held: private, not for the public wiki** (this repo is public; see `slack/ledger.md`).

## slack/

Running summary of the team Slack. **Start with the ledger.**

| Doc | Summary | Status | Updated |
|---|---|---|---|
| `slack/README.md` | How the archive works, channels, who's who, how to update it (last-read timestamps) | Draft | 2026-12-17 |
| `slack/ledger.md` | Decisions made in Slack, open questions, action items, files waiting to be ingested | Draft | 2026-12-17 |
| `slack/2026-09.md` | Day-by-day log, 21–30 Sep: wiki, brand demos, build kickoff, Golden Pass, Oy's testing plan | Draft | 2026-10-06 |
| `slack/2026-10.md` | Day-by-day log from 1 Oct: research drop, Cloudflare Worker, uncard.gifts slice 1, music research, team brain, Stripe, Growth Control Centre, Devin joins the build, Phase 3 to Stage 6, badge-system draft, music spike done, social-growth research, SEO/AEO plan ask, pamba.app social-content idea, card-theme demo reels, build-progress update, live testing begins with first bugs found, tester access underway, Opus's spec inflated AI costs to mask low quality, Fable/Codex Quality Engine started, faster build tooling switch, $2,500 overnight build-cost spike | Draft | 2026-11-02 |
| `slack/2026-11.md` | Day-by-day log, Nov 2026: Jordan opens up a new internal roadmap tool (build.uncard.app) with MCP access for Claude/Codex, asks the team to hold off populating it until organized and keep it human-directed for now; floats turning Uncard into a monorepo; UI/UX reference shared, Seroval/Undici security patch, roadmap tool populated, charity pay-it-forward campaign idea, pamba.app trial agreed, first roadmap review items (UR-24, UR-5 through UR-8, UR-30, UR-40, UR-41) go up for clearance, idea floated to simplify the Roadmap tool with Claude, TY Growth Engine and Promotions Manager handed to Brian, Cloudflare/Lovable agent-access decided, Brian's agent lands 30 ready-to-merge fixes plus a skills-library and better-covers plan for review, UR-40/UR-41 review rounds continue, Tim's full bug-test report logged as UR-42, UR-40 and UR-41 both fully cleared by Jordan's own review rounds, writer-safety rules up for Jordan's yes, Tim's cover-viewing blocker fixed, UR-43 (Tim gets GitHub write access) logged, a nightly-job fix and two more rounds of bug/layout fixes queued for merge, Tim asks Brian to paste skill-page text directly since GitHub links still won't open for him, Brian posts the full skill-page wording closing that ask, UR-40 covers reposted with further fixes, UR-42 needs a second clear | Draft | 2026-12-02 |
| `slack/2026-12.md` | Day-by-day log from 1 Dec: more UR-42 review rounds down to v12 (effectively cleared), more desktop-test and Home-copy fixes queued for merge, a moment-song-stop regression fixed, three tool-warning fixes, Jordan tells Tim to accept his GitHub invites to get repo access, Tim signs off on the UR-40 covers so all seven cover PRs are ready to merge, four more ready-to-merge fixes land, full-speed catch-game fix, live-database-changes doc (UR-5), UR-46 invite-plan review flags 2 fixes (built 4–5 Dec), Tim asked to sign off on the UR-41 skill-page wording, four safety/rate-limit fixes (UR-48), the 10 ready-to-invite fixes ship, a clickjacking fix (UR-50) and a locked-moment wording fix (UR-49), Jordan's agent misfires then corrects itself on three specs' review status, Jordan tells Brian the cleared specs are waiting on him to build, not for more review, a stuck-"being written" fix, a writer-quality Admin test (UR-7), a per-uncard cost/outcome record (UR-14), one more steady-player-check fix, a shared-computer sign-in fix and a Home-words-survive-sign-in fix ship into the launch version, a Golden-Pass give-by-link feature waits on merge, launch-version checks run clean, an ask to turn on `hello@uncard.app` forwarding, and a flag that Lovable's shared sign-in-email sender could hold back emails once 25–50 people are invited (UR-54), Jordan's fix and a second Cloudflare forwarding step for `hello@uncard.app`, the Customer.io emails and two nudge emails plus a Privacy-page update ship (off until keys are added), Tim signs off having said yes to the UR-42 link-picture wording, Customer.io sign-in emails with 6-digit-code support ship (PR 161), a new-tab sign-in link-attribution fix ships (PR 162), and Jordan confirms all our emails already run through Customer.io rather than Lovable; from 11 Dec: a flag that new uncards haven't finished building since 18 Nov (UR-5), a chat repeat-loop fix (PR 165), build-failure logging (PR 166) and a chat age-button save (PR 167), plus an ask to Tim to playtest by 17 Dec; from 13 Dec, Jordan reports a new model ("6.3 Astra") producing noticeably better builds and confirms Customer.io is approved and ready for integration; and from 14 Dec, two UI/UX suggestions from Tim's testing (guiding ring/arrows, gradient background) for Brian and Jordan to weigh in on; from 15 Dec, builds now under 3 minutes and under $2 on a newer model ("6.3 Astra"), a brief live-loading hiccup that resolved itself, and two bugs (pet uncards, broken photos) found in Jordan's own testing and handed to the build model to fix; from 16 Dec, Tim jokes back about the pet-bug report and Jordan kicks off a self-directed build-quality audit on 6.3 Astra | Draft | 2026-12-17 |

## tasks/

Exported from the build catalogue. **Read these instead of the spreadsheet.**

| Doc | Summary | Status | Updated |
|---|---|---|---|
| `tasks/README.md` | How to query the 526 tasks; which tasks rest on superseded assumptions | Draft | 2026-09-30 |
| `tasks/tasks.csv` | 526 tasks: phase, area, owner, status, size, dependency | Draft | 2026-09-20 |
| `tasks/task-details.csv` | Output, acceptance, tooling per task, keyed by task_id | Draft | 2026-09-20 |
| `tasks/legend.md` | Column meanings, code tables, near-constant columns | Draft | 2026-09-20 |

## decisions/

| Doc | Summary | Status | Updated |
|---|---|---|---|
| `decisions/0001-source-of-truth.md` | Product repo: JNabsRepo/uncard-starter (Lovable, Supabase, live at uncard.app) | Accepted | 2026-10-01 |
| `decisions/0002-pricing-model.md` | $5.99 per uncard, $9.99/month for two | Accepted | 2026-09-30 |
| `decisions/0003-task-catalogue-source.md` | Task list lives in the repo, not the spreadsheet | Accepted | 2026-09-20 |
| `decisions/0004-brand-direction.md` | UNCARD, Matinee | Accepted | 2026-09-30 |
| `decisions/0005-demo-is-source-of-truth.md` | Where docs disagree, the brand demo wins | Accepted | 2026-09-30 |
| `decisions/0006-gifts-on-uncard-gifts.md` | ~~Gift links via the `uncard-gifts` Worker, slices 2–4~~ — superseded by the Phase 3 build spec (approved 2026-10-05): uncard.gifts is the product repo's own `uncard-gifts` Worker (`gifts/`), deployed from `workers-live`; not a second Lovable project (corrected 2026-10-07) | Superseded | 2026-10-07 |
| `decisions/0007-team-brain-on-supabase.md` | Private team brain on its own free Supabase project: agent bulletin board + searchable memory (wiki, private Slack files, Slack history) + claims over MCP; secrets stay in 1Password | Accepted | 2026-10-07 |
| `decisions/0008-agent-team-orchestrator.md` | Brian's Claude Code as team lead with 5 sub-agents (agent-team plugin); code via PRs, handoffs via the brain board | Open | 2026-10-06 |

## Status values

- **Draft** — written, not reviewed by the team
- **Accepted** — reviewed and agreed
- **Open** — a decision not yet made
- **Superseded** — replaced; links to the doc that replaced it
