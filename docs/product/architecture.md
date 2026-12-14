# How Uncard Fits Together (Architecture)

**Status:** Draft. This is a snapshot, and the product repo is the source of truth.
**Updated:** 2026-12-14
**Owner:** Brian Lapp
**Method:** 2026-12-14 refresh: read from the product repo [`JNabsRepo/uncard-starter`](https://github.com/JNabsRepo/uncard-starter) at `origin/main` = **`10e9fec5`** (13 Dec), 411 commits after `327d4a47` (22 Nov). Read: `docs/README.md` (checked by its builders on 9 Dec), `db/applied.txt`, `release/MANIFEST.md` and `release/switches.json`, the route table and the writer's default model, `gh pr list` (merged since 22 Nov, and open) on 14 Dec, the open pull request #184 (Jordan's agent's record of live SQL), the team's Roadmap (UR-42, UR-62, UR-78) and the agents' board. The live site was read once in a browser on 14 Dec, for its release tag only. Nothing was checked against the live database. Older refreshes (23 Nov at `327d4a47`, 15 Nov at `e4867c71`, 6 Nov at `6e0997d6`) are kept below as history, marked with their dates.

## TL;DR

- **Since 22 Nov about 110 pull requests reached `main`,** in seven merge rounds from 1 to 13 Dec. The big ones: the **launch version** ("Ready to invite", UR-46, 9 Dec), **email** through Customer.io (11 Dec, switched off), the first stages of **the Astra build** (UR-62, 12 Dec), the **phone redesign** with Stage in the Studio (12 Dec) and **UR-77** (13 Dec). `main` = `10e9fec5`.
- **What a giver gets on `main`:** the Studio tells the true wait (3 to 5 minutes, then "Still writing"); words typed on Home survive sign-in; writing and the Studio's questions stay above a phone's keyboard; Stage shows the uncard inside the Studio with a picture board and direct editing; a new card no longer borrows from the giver's other cards. UR-77's new writer instructions and its personal ending are on `main` behind settings that are off by default. Photos are off for the first invited wave.
- **Models** (route table and writer default at `10e9fec5`): the card writer is `openai/gpt-6.3-astra` (since 12 Dec); the Studio chat is `openai/gpt-6.2-sol` (since 13 Dec); the Studio's readiness review stays on Gemini 3.8 Flash, and the show builder's plan, build and fix on Claude Opus 5.5.
- **What is live:** the launch version was published by 11 Dec (the live release tag read `de416ec0` that day, UR-42). On 14 Dec the live tag reads **"unknown"**, so which commit is published now cannot be read from the site. SQL: through **0181** in `main`'s record, plus **0182 to 0186 and 0193 to 0206** recorded as live by Jordan's agent in open pull request #184. **0187 to 0192** (friend passes, launch counts, the child count guard, email) are not live. No invitation has gone out: the "Ready to invite" card is still Building (the Roadmap, 14 Dec).
- **The Workers:** card builds were refused from 18 Nov until 0193 went live on 12 Dec; an hourly watch now mails the team when builds stop finishing (0194, 12 Dec). The gifts Worker still runs 1 Nov code (`workers-live` is 1,064 commits behind `main`), so cards open on uncard.app. There is no photo converter Worker.
- **What is open:** 30 pull requests (14 Dec). Brian's side: 21 (Better covers, the skills library, two email pieces, friend passes, three check fixes). Jordan's side: 9 (Astra PRs 1 to 9, #174 to #182, of which 1 to 3 already reached `main` through #185), plus #184 and #188. `main` fails its own merge gate until #200 merges and the paid writer exam runs once.

## What changed since 22 Nov

| When (merged, UTC) | What landed on `main` | Builder |
|---|---|---|
| 1 Dec | #74 to #88: browser and database checks brought up to today's screens; Jordan's two Promotions Manager rulings (docs); tool-chain library updates; the privacy notice reachable on both hosts; a returning visitor starts at moment 1; a size limit on the gifts Worker's doors. #105 and #108: Tim's 25 Nov desktop test, the plain bugs and the layout (right arrow, game keys, song button, side margins, scratch panel) | Brian's Claude Code (Opus 5.5); merged by Jordan's Claude |
| 8 Dec | #89 (SQL 0176) and #109 to #123: library advisories (zod 4) and size limits on the agents' doors and server functions; a lost writer call stops its build; a tapped age beats a chat age; only uncard.app may frame its own pages; Tim's desktop test steps 2 to 4 (a visible Back and Next, a fair catch game, the top bar takes the example's colour) | Brian's Claude |
| 9 Dec | **The launch version** (UR-46), merged in order from the tested release candidate (#150, `release/MANIFEST.md`): the true wait, launch limits a giver can understand (all empty), Admin's Launch page with the cost of a given uncard, sign-ins counted from an uncard, photos off, true words on Home and How it works, sign-in keeps the words from Home, a child's uncard counts only opened and finished; the learning spine (every build records its cost and what the giver did next); the live quality test (the five test orders, the Exam page and its guard); the nightly rebuild fixed (0181) | Brian's Claude (#107, #122 to #143, #152); Jordan's builder (#147, #149, #150) |
| 11 Dec | Tim's Home words ("Not just a card. A whole little world.", prices free while we launch); the footer shows hello@uncard.app; **email** (#154 to #158): Customer.io's reports reach the data lake, Customer.io is told when an uncard first goes live and when a payment lands, two templates, a giver's own "Send me news" yes, two nightly nudges. All off until the Customer.io keys are set; their SQL (0190 to 0192) is not live. Also: the Studio stops repeating itself; the chat's own age buttons save; builds say why the Worker did not send one; an emailed sign-in link's new tab keeps where the visit came from | Brian's Claude; footer and How it works by Jordan's builder |
| 12 Dec | **Card builds sent again** (0193) and **the hourly build watch** (0194). **The Astra build, stages 1 and 2** (UR-62): release evidence, private data and gift recovery (#173), weekly outcomes (#183), and #174 to #176 integrated in one Worker deployment (#185). **The phone redesign** (#189 to #194): Stage on phones in the player and the gifts viewer; Stage in the Studio with a picture board and direct editing; the real ending reviewed and corrected without a model; drawings directed, a keepsake reveal and three musical cues; an earned ending; the writer switched to GPT-6.3 Astra | Jordan's builder (the Astra spec names GPT-6.3 Astra as its builder); #169, #171, #186 by Brian's Claude |
| 13 Dec | Phone writing and the Studio's questions stay visible, and edits apply while a card is being made (#195, UR-74 to UR-76); the Studio chat on GPT-6.2 Sol, Yes and No above the reply field (#196); two sections saved together without remaking the uncard (#197); **UR-77** (#198): a new card no longer reads the giver's other cards; new writer instructions and a "choice seal" ending behind settings that are off by default | Jordan's builder |

## What changed from 11 Nov to 22 Nov (history, 23 Nov refresh)

| When | What landed on `main` | Builder |
|---|---|---|
| 14–17 Nov | Pull requests #5 to #39, opened for review, landed through the integration base: "Great cards from little input" parts 1 to 6c; the database and integration checks green on today's schema; Promotions Manager fixes (Toronto dates, delete rules, 44 px tabs); UX-review fixes; a guest can take their words back; a card made before "under 13" is not given as an adult's; show builder Phase 3b on today's code | Brian's Claude Code (Opus 5.5) |
| 17–18 Nov | **Studio fix** (UR-33), slices S0 to S9 (#45 to #54): each uncard has its own lane; the same problem twice ends a step with a receipt; direct answers and "Make it now"; "Update the uncard"; the Worker carries the writer's step; one paragraph, several meanings; writer pack `studio-5.1`. Then Brian's rulings and review fixes (#55) and pack `studio-5.2` (six details, tap answers, #56) | Jordan's builder (Claude Opus 5.5); Brian's Claude |
| 18–19 Nov | **The integration base** (#57): every open pull request except #1 and #11, merged into one branch. It became `main` on 19 Nov | Brian's Claude |
| 19–20 Nov | **The new look** (UR-34, slices U0 to U9, addenda 1 to 4): one set of colours, type, buttons and spacing on every screen a visitor or giver sees. The recipient's uncard is not restyled ("Yellow outside. Their world inside."). SQL 0150 to 0169 applied live on 20 Nov (UR-35). Jordan published `503dec06` on 20 Nov | Claude Code cloud sessions for Jordan (Opus 5.5), spec by Claude Fable 5.2 |
| 20 Nov | A whole-system review of `503dec06` (UR-37, #67). Build 6 was written from it; the findings are in the product repo | Jordan's Codex |
| 21 Nov | **Build 6** (UR-38), slices 0 to 8 and Part C: one age rule; under 13 the one refusal; a child's uncard stays a child's; nothing typed at the start is lost; the first reply arrives by itself; a line that lost its source is left out; the loop rule holds; a guest finds their words again on the same device; the pricing page says a free-launch link stays open. SQL 0170 to 0174, live 21 Nov | Claude Code cloud sessions for Jordan (Opus 5.5), spec by Claude Fable 5.2 |
| 21–22 Nov | **Build 7** (UR-39), slices 0 to 3 and Part C: the record of live SQL is true; a second message waits as queued words and both changes land; Move up and Move down work; a build that stopped says so; a finished card shows by itself; Home, About and Pricing say what a free-launch link does today. SQL 0175, live 22 Nov | The same |
| 22 Nov | On Jordan's instruction: #71 (the build guards), #68 (the Promotions Manager's review faults), #69 (a failed night now fails visibly; deletion replay gets "Go on"; it changes `cron/`, so the Worker redeployed), #72 and #73 (checks), #70 (the recipient's first screen is lighter) | Merged by Jordan's Claude (Fable 5.2); #68 and #69 taken to ready by Brian's Claude |

## What changed from 19 Oct to 11 Nov (history, 15 Nov refresh)

| When | What landed on `main` | Builder |
|---|---|---|
| 20–24 Oct | **M13**: honest public pages, sample uncards, an invite-only test window (pull request #3). Security pins and in-browser photo clean-up | Codex |
| 25–27 Oct | **Studio practice**: a two-pane studio, photos, the age line at 13, practice windows. The **agent door's database part** was applied on 27 Oct | Claude (Sonnet 5.5) |
| 28 Oct | **Delight**: a new card pack, a theme engine, sound, 21 new kinds of moment, sandboxed "hero" moments | Claude (Sonnet 5.5) |
| 29–30 Oct | **Big Bold Beautiful**: the shared Uncard Viewer, 20 themes, picture, music and narration paths, free-launch giving. It removed most switches, budgets and time limits | Codex |
| 30 Oct–1 Nov | Its SQL applied in parts (0112 to 0154). Then 0155 to 0160, for the cron Worker owning each model call | Claude and Lovable |
| 1–2 Nov | The Worker's minute timer switched off after an unattended build made 13 unreadable calls in a row. Then **one call per card**; the old 27-role pipeline frozen | Claude (Sonnet 5.5, Opus 5.5) |
| 3 Nov | **Show builder** Phases 1 to 3, and the show kit | Devin, Claude (Sonnet 5.5) |
| 7–10 Nov | Library security updates. **Kit 1.1**: five toys, the finale recap, opt-in weather | Devin; Claude |
| 11 Nov | **Promotions Manager** (P1 to P6), pushed to `main` without pull requests; its SQL applied live the same day | Jordan's Codex (GPT 6.1 Sol) |

## The moving parts

| Part | What it is | State (as of the sources) |
|---|---|---|
| **uncard.app** | The website, the studio, the account and admin pages, and every server route. TanStack Start (React, Vite, TypeScript), built and hosted by **Lovable**. Commits sync both ways with GitHub `main`. Since 8 Dec every page carries a public release tag (the commit it was built from) and `/release.json` says the same, so a go-live check can compare the live site with the tested release. | The launch version was published by 11 Dec (the release tag read `de416ec0`, UR-42). On 14 Dec the tag reads **"unknown"** (the build did not write it), so the published commit cannot be read from the site. No invitation has gone out (the Roadmap, 14 Dec). |
| **Database** | **Lovable Cloud = Supabase Postgres.** Lovable's migration files are in `drizzle/migrations/`. Files applied with the database tool are in `db/pending/`, and `db/applied.txt` names each one that is live. | 161 migration files plus 78 `db/pending/` files. `main`'s `db/applied.txt` names everything through **0181**. Open pull request #184 (Jordan's agent) records **0182 to 0186 and 0193 to 0206** as live too. **0187 to 0192 are not live.** From 0170 on, a file cannot be applied twice. |
| **Card-call Worker and nightly job** | Cloudflare Worker **`uncard-cron`** (`cron/`). (1) It **owns each model call**: the app wakes it, a Durable Object (one per call) streams the answer from the AI gateway, keeps it, and hands it back until the app says "saved". It also carries the Studio writer's step. (2) Every night at 07:17 UTC it copies data to a private R2 bucket, **`uncard-lake`**, and rolls up the metrics. (3) Since 12 Dec, an **hourly build watch** mails the team when card builds stop finishing (0194). | Cloudflare's own Builds deploys it whenever `main` moves (`cron/README.md`). Card builds were refused at dispatch from 18 Nov until 0193 went live on 12 Dec. The nightly rebuild step works again since 0181 (live by 3 Dec). |
| **uncard.gifts** | Cloudflare Worker **`uncard-gifts`** (`gifts/`). The card page and the PIN form; it also serves the show frame and the hero frame. It has **no database key**. It asks uncard.app through a private API with a shared secret. | Deploys only when the branch `workers-live` moves (`gifts/README.md`). That branch is still at `ada61906` (1 Nov), **1,064 commits behind `main`** (14 Dec). Cards open on `uncard.app/c/<id>` until the owner's "Cards open on uncard.gifts" switch moves them. |
| **Photo converter** | Cloudflare Worker **`uncard-photo-convert`** (`photo-convert/`). Turns iPhone HEIC photos into JPEG for browsers that can't open them. It stores nothing. | **Not deployed.** Photos are off for the first invited wave (`docs/README.md`, 9 Dec). |
| **AI** | The **Lovable AI gateway**, through three "doors". No provider keys. The **route table** (`src/uncard/generator/routes.ts`) puts the Studio chat on **`openai/gpt-6.2-sol`** (13 Dec), the Studio's readiness review and the show reviews on Gemini 3.8 Flash, and show plan, build and fix on Claude Opus 5.5. The one-call card writer is **`openai/gpt-6.3-astra`** (since 12 Dec). | Jordan made full uncards on the live site on 13 Dec ("Uncard is now letting me do full uncards", Slack). Whether the 12–13 Dec merges are published: **unknown** (see the release tag above). |
| **Email** | **Customer.io** sends every email, sign-in links included (Brian's decision, 10 Dec). Two sending addresses on our own domain are verified: one for sign-in and service mail, one for everything else. hello@uncard.app forwards to two partners. | The account was approved on 13 Dec. The email code on `main` (#154 to #158) stays off until the Customer.io keys are set, and its SQL (0190 to 0192) is not live. Sign-in mail through Customer.io (#161) and the Privacy words (#160) are open pull requests. Nothing has been sent to a customer. |
| **Payments** | Stripe, test mode only (Stage 5 code). | **Free while we launch**: hosting is not charged, and a link stays open until the giver closes it (0118, 0135). No real money. |
| **DNS** | Both domains are on Cloudflare. | See `live-product.md`. |

## The diagram

```
 WHO               LANDS ON                                    TALKS TO
 ───────────────   ─────────────────────────────────────────   ───────────────────────────────────
 Sender         ─► uncard.app (Lovable hosting)               ─► Lovable Cloud Postgres (Supabase)
                   pages, /make studio, /account, /admin         row-level security on every table;
                   (server code holds the keys)                  writes only through server code
                   studio chat, Make, a show press ─► wakes   ─► Lovable AI gateway (one call per
                                     Worker "uncard-cron"          step; the Worker keeps the answer
                                     (one object per call)         and hands it back to uncard.app)
                   HEIC photo ─► "uncard-photo-convert" (no such Worker deployed)

 Recipient      ─► uncard.app/c/<id> today                    ─► the same server code and database
                   later: uncard.gifts, Worker "uncard-gifts" ─► uncard.app private gifts API
                   (shows and hero moments play in               (shared secret; the Worker has
                   sandboxed frames)                              no database key)

 Outside AI app ─► uncard.app /oauth, /api/v1, /mcp           ─► the same server code and database
                   owner approves it on /account/agents

 Nightly job    ─► Worker "uncard-cron", 07:17 UTC            ─► uncard.app cron doors  ─►  R2 "uncard-lake"
```

## How a card gets made and given (on `main` at `10e9fec5`)

Steps 1 to 7 are from the 23 Nov refresh; the **Since 22 Nov** lines are new and name the pull request.

1. **A sender opens uncard.app.** No invitation has gone out yet (the Roadmap, 14 Dec). Start offers **Quick & Easy** (a short form: name, occasion, age, tone, a detail, closing words, Colour and Energy) or **The Full Experience** (the chat). Switching between them keeps what was typed (Build 6). **Since 22 Nov:** words typed on Home survive sign-in, and the birthday step brings the giver back (#143); on a phone the story and "Make their uncard" stay above the keyboard (#195).
2. **The gate.** The stop button refuses chat and builds while it is closed. **One age rule** (Build 6, live 21 Nov): anyone 13 or older can do everything an adult can. A birthday under 13 is refused and not stored; the person is told to ask a parent and is signed out, and an empty account is removed. Suspended accounts can't make. Quick & Easy has no age chosen, and Make waits until the recipient's age is tapped. When a birthday and a tapped age disagree, the uncard is made for the younger. **Since 22 Nov:** a tapped age range or a birthday beats an age said in the chat (#106), and the chat's own age buttons save (#167). Launch limits a giver can understand exist, every number empty until the owner sets one (0182, #126).
3. **Chat.** Two panes in the new look (on a phone, two tabs). A progress bar fills at six details and says what is still to add. The first reply arrives with no press (Build 6). A second message sent while the first is being answered waits as queued words, then both changes are made (Build 7). Long answers save. **Since 22 Nov:** the chat runs on GPT-6.2 Sol with Yes and No above the reply field (#196); a repeated save ends the turn with one question about what is missing (#165); edits asked for while a card is being made are applied to it (#195). Photos are not offered for the first invited wave (#132).
4. **One call writes the card** (since 2 Nov). Make sends one request through the cron Worker. The card is as long as what the giver gave: 3 to 8 moments (0163). A line that claims to be the giver's or a guest's own words but cannot be traced to what they told us is left out, and the giver is told which (Build 6). With the page open, a finished card shows by itself; after a while the page says "This is taking longer than usual. Check now." A build that stopped says so, with Details and Try again (Build 7, 0175). **Since 22 Nov:** the writer is GPT-6.3 Astra (#189); the Studio tells the true wait, 3 to 5 minutes, then "Still writing" (#125); a lost writer call stops its build (#139); every build records its cost and what the giver did next (0185, #137); a new card no longer reads the giver's other cards (#198).
5. **Shape it.** One cover on the Uncard pane, then the moments as rows. Edit words, lock, Move up and Move down, remove; undo, redo and history; Colour and Energy sliders (no AI call); "Update the uncard" when the details changed after a build. Full-screen play in the shared Uncard Viewer. **Since 22 Nov:** Stage shows the uncard inside the Studio with a picture board and direct editing (#191); two sections asked for together are saved together without remaking the uncard (#197); a locked moment says that making it again still rewrites it (#136).
6. **Ready and give.** Review & give plays the uncard on top of the panel. For a child's uncard the review reads every word, playable pages included, and a flagged playable page is not kept. A card made for the wrong age is refused until it is made again. Giving uses the free-launch path: a private link, an optional PIN, open until the giver closes it. **Since 22 Nov:** the real ending is reviewed and corrected without a model call, and the giver gets one link (#192).
7. **The recipient opens the link** (today `uncard.app/c/<id>`). The v2 player plays it. Since #70 the first screen loads much less, and the player is fetched once the cover has drawn. **Since 22 Nov:** Stage plays it on phones, in the player and in the gifts viewer (#190); a returning visitor starts at moment 1 (#86); a child's uncard counts only opened and finished (#134).

## The show builder (3 Nov, updated 23 Nov)

- **What it is.** A card made as a **show**: the recipient plays one section at a time, each built from a real story. Plan, then one build, then a free test drive, then fix only what you press. A show is a version of an uncard; sections run in a sandboxed frame on both uncard.app and uncard.gifts, from one kit (`src/uncard/show/kit/`). Paid steps go through the cron Worker.
- **Where it stands:** Phases 1 to 3, Kit 1.1 and **Phase 3b** (sound after the first tap, an always-there close button, shows read-only in the classic studio and the agent door; #34, on `main` since 19 Nov) are all staff-only Lab tools. Their SQL is live: 0137 and 0139 to 0145 (0142 to 0145 by Jordan's sweep of 7 Nov) and the show account cover (staged as 0166, live since 6 Nov).
- **Not on `main`:** Phase 4 (the sender's board) and Phase 5 (the model bake-off). No record on `main` says either was authorized or started. Phone checks for Phases 2 to 3b are Jordan's; none is recorded.

## Where things live in the code

| Path | What it holds |
|---|---|
| `src/routes/` | One file per page or API route. Includes `/make`, `/account`, `/admin*`, `/c/$cardId`, `/add/$token`, `/discover/$slug`, `/agents`, `/mcp`, `/oauth.*`, `/api/v1/*`, and the sandboxed frames `/show-frame` and `/hero-frame`. Added since 22 Nov: `/release.json` (the public release tag) and two server doors, one for the Worker's hourly build watch and one for Customer.io's email reports |
| `src/uncard/site/` | The pages and the new look's parts, the start screen, the Studio (`site/studio/`, `site/make/`), the Back layer |
| `src/uncard/show/` | The show builder: the frozen contract, the kit, the player and test drive, the press engine |
| `src/uncard/generator/`, `src/uncard/creative/`, `src/uncard/conversation/` | The route table and gateway doors; the one-call author and its mend; the Studio's writer turn and its packs |
| `src/uncard/player/`, `player-v2/`, `themes/`, `hero/`, `audio/` | The card players, the 20 themes (and Colour and Energy), hero moments and sound |
| `cron/`, `gifts/`, `photo-convert/` | The three Cloudflare Workers, each with its own packages and deploy |
| `drizzle/migrations/`, `db/pending/`, `db/applied.txt` | Lovable's 161 migration files; the 47 files applied with the database tool; the list of which are live |
| `db/proposals/`, `db/tests/` | About 140 proposal files (never apply one as written; `db/proposals/README.md` sorts them), 130 SQL test files |
| `tools/ci/`, `tools/db/`, `tools/qa/` | The check runner, the database checks, the browser suites (now with `look/`, `build-7/`, `ready-to-invite/`, `go-live/`, `exam/`, `site/`) |
| `docs/README.md` | **What is current**: where plans live, what is live in the database, which documents are records |
| `release/` | The release record: the tested candidate's manifest, the switch register, the door rules, the Astra build's evidence (UR-63 to UR-65) |
| `docs/ready-to-invite/`, `docs/email/`, `docs/launch/`, `docs/go-live/`, `docs/exam/`, `docs/learning-spine/` | The builds since 22 Nov: how each works, how to apply its SQL, how to undo it |
| `docs/build-7/`, `docs/build-6/`, `docs/look/`, `docs/studio-fix/`, `docs/better-cards/`, `docs/review-2026-11-20/` | The builds since 11 Nov: spec, hand-back, how to apply the SQL, receipts |
| `docs/show-builder/`, `docs/offers/`, `docs/big-bold-beautiful/`, `docs/studio/`, `docs/phase-3/` | Earlier builds. Records, not instructions (`docs/README.md`, section 5) |

## The data layer

- **Main table groups:** as before. Accounts and roles; the studio and cards (`card_roots`, `card_versions`, `conversations`, `facts`, `people`); generation and spend (`generation_*`, `creative_*`, `model_prices`, `prompt_packs`); measurement and the lake; evaluation; settings, including `creative_settings` (the stop button); and the Promotions Manager's sixteen private tables. Build 6 added one small server-only table, the record of applied SQL files. Packs: card pack `uncard-4.1`; studio pack `studio-5.0`, with `studio-5.1` and `studio-5.2` registered as candidates, and the rows of `studio-5.3` and `studio-5.4` live since 27 Nov (0177, 0178) while the code that uses them waits in the skills pull requests. **Since 22 Nov:** launch limits and their counts, build traces, the exam's records, release state, invite slots, giver reports and weekly numbers (0182 to 0206, see below).
- **The security pattern** (`db/README.md`) still holds. Row-level security is on every table. The browser never writes account, job or card tables, and can call only a short allow-list of database functions, checked on every migration. Roles live in one table, with exactly one owner. Since Build 6 one database rule decides whether a person is old enough to act, and a check fails if a second age test appears.
- **What sits in `db/pending/`** (78 files at `10e9fec5`, 47 at `327d4a47`): `db/applied.txt` names each live one; `docs/README.md` says which are waiting. Never apply one again and never edit one: a change to a live function goes in a new file. The test tools build the database two ways: **as live** (what `db/applied.txt` names) and **as next** (every file).
- **How SQL reaches the live database** (`db/README.md`, `docs/build-7/APPLY.md`): the SQL and its checks are written in `db/pending/` and `db/tests/`. On Jordan's yes, **Jordan's Claude applies each file through Lovable's database API**: a dry run that is rolled back, then the file and its checks in one guarded transaction that commits only if every check passes. Its name goes into `db/applied.txt` in the same commit as the record. From 0170 on, a second apply changes nothing. SQL is never pasted into Lovable chat.
- **Applied since 22 Nov:** 0176 to 0180 on 27 Nov and 0181 by 3 Dec (in `main`'s `db/applied.txt`); 0193 and 0194 on 12 Dec, 01:03 and 01:04 UTC; 0182 to 0186 and 0195 to 0206 recorded as live by Jordan's agent in open pull request #184 (13 Dec). **Not live:** 0187 (friend passes, #142), 0188 and 0189 (launch counts and the child count guard), 0190 to 0192 (email). Until #184 merges, `main`'s "as live" database stops at 0181.
- **Applied from 11 to 22 Nov** (history): 0150 to 0169 on 20 Nov (UR-35); 0170 to 0174 on 21 Nov (Build 6); 0175 on 22 Nov (Build 7).

## The Promotions Manager (11 Nov, updated 14 Dec)

- **What it is.** Admin → Offers: the one place that decides what Uncard sells, at what price and on what terms. Every change is a reviewed, versioned decision. Assistants can read and draft offers through a private connection the owner grants; they never activate anything.
- **How it fits.** Sixteen private tables, closed to browser roles. Quotes are fixed when made and re-checked at payment. Real checkout (UR-15) is not built, and the order tables are not applied live.
- **State:** the four SQL files of 11 Nov are live, and so are the follow-ons for Toronto dates and delete rules (20 Nov). #68 (merged 22 Nov; it reaches the live site with the publish of `327d4a47`) fixes the review's five faults, adds "End it now" with a scheduled version and fixes the done screen on a phone. The manager and Growth offers were **off** on 12 Nov; their state today is unknown. #75 (Jordan's two rulings, docs) merged on 1 Dec. Jordan handed the manager and the Growth Engine to Brian on 13 Nov. The prices are the three list prices: 5.99, 9.99 and 2.99 Canadian dollars (`docs/README.md`, 9 Dec).
- **The TY Growth Engine** (UR-26) is in its own repo with nothing deployed (hand-off card, 12 Nov). Connecting it is UR-17, UR-19 and UR-29.

## Switches

The Big Bold Beautiful build (29–30 Oct) **removed most switches, budgets, call caps and time limits**. The Studio fix and Builds 6 and 7 add none back, on purpose (Jordan's rule: "no brakes at the starting line"). The safety rules stay: sign-in, ownership, suspension, age, the sandbox and content safety.

**Since 8 Dec there is one register of switches,** `release/switches.json`: every switch constant in the code, its value in the release and who may turn it on. A check fails when a switch is missing from it, and the Astra spec v5 (14 Dec) adds the server settings that change what the card writer is sent. At `10e9fec5` it lists 12 switches, all off and all the founder's: the giver's "How did it turn out?" question, five giver reports, invite batches, weekly numbers, cohort cost, the 6-digit sign-in code, and two card-end and source asks. The other switches, at `10e9fec5`:

| Switch | Kind | What it holds back |
|---|---|---|
| The stop button (`creative_mode`) | Database switch, set in a guarded transaction when Jordan says | Every card build, show press and studio chat. State today: unknown |
| Cards open on uncard.gifts (`cards_on_gifts`) | Owner-only database switch | Moving card links to uncard.gifts. Cards open on uncard.app today (the Roadmap, 22 Nov) |
| Offers manager on/off, Growth offers on/off | Owner-only database settings | Offer-driven prices on the public pages; Growth's offer tests. Off on 12 Nov |
| Which writer pack the Studio uses | App setting, after Jordan approves a pack | `studio-5.1` or `studio-5.2` instead of `studio-5.0` |
| Photos offered | Code constant, off (#132) | Photo intake, until the photo converter is deployed |
| UR-77's writer instructions, closing rule and choice seal | Server settings, off by default (#198) | The new prompt, the explicit closing passage and the sealed ending, each rolled out on its own |
| The Customer.io keys | Server settings, unset | Every email: events, nudges, "Send me news", and (with #161) sign-in links |
| Final terms approved; the contact address | Code constants | Final Terms and Privacy; the "Report this uncard" link. The footer shows hello@uncard.app since #163 (11 Dec); whether the legal pages' placeholders are filled was not read for this refresh |
| Consent and recipient measurement; the gallery and share pictures; test-mode checkout; asking for a birthday on the account page | App and Worker settings from the Phase 3 stages | Those parts of the site |
| Two build flags committed in `.env` | Build settings | Photo intake and the agent access screen |

Which settings are set live is **unknown**. Their names are in the product repo (`docs/phase-3/completion/FLAGS.md`, last changed 20 Oct, before the removals).

## How a change reaches the live site

From `docs/README.md`, `cron/README.md`, `gifts/README.md`, `release/MANIFEST.md` and the Roadmap (UR-53, UR-62, UR-78), read 14 Dec:

1. **Code:** a builder works on a branch and opens a pull request against `main`. Since 11 Dec each title names its Roadmap card and its door: **two-way** (easy to undo: checks, words, code behind an off switch) or **one-way** (live SQL, Workers, sign-in, email, anything hard to undo). Never rewrite pushed history; both app repos are connected to Lovable.
2. **Merge (the door map, UR-53):** a two-way pull request merges once someone who did not build it has run the checks and passed it; Jordan's Claude merges on that pass. A one-way pull request needs Jordan's word. `tools/ci/gates.sh static` is the merge gate, run by hand on the exact commit (no GitHub Actions since 9 Oct).
3. **SQL:** staged in `db/pending/` with its checks and a rollback; Jordan's agent applies it through Lovable's database API, a dry run first, then one guarded transaction (see "The data layer").
4. **Publish:** Jordan presses Publish in Lovable. The launch version was merged from one tested release candidate (#150): the published commit must have the same files as the tested one, and the go-live check compares the live release tag with `release/MANIFEST.md`. A tag that reads "unknown" counts as a mismatch, never as a pass.
5. **Workers:** `uncard-cron` redeploys whenever `main` moves, so a Worker change is live the moment it is on `main`, and it must work with the app already published. `uncard-gifts` deploys only when `workers-live` moves. There is no photo converter Worker.
6. **Check & release on the Roadmap:** a released item goes to Delivered only after a verification by someone who did not build it, a release decision and, for public words, an approval by a partner who neither drafted nor built it. **Delivered is still 0** (the Roadmap's ExO check, UR-78, 14 Dec). UR-42 (Tim's desktop test) and UR-40 (Better covers) wait in Check & release.
7. **Paid tests:** nothing starts or retries a build on a timer (`cron/README.md`). Since 9 Dec a change to what the card writer is sent owes one run of the live quality test (the "exam", seven calls); the guard on `main` is red until the first paid run (the Roadmap, board 423).

**What waits on whom** (14 Dec). The decisions belong to the partners:

- **Jordan:** merges and publishes; the paid exam run; applying 0187 to 0192 when each feature is wanted; setting the Customer.io keys in the site's settings, which only his Lovable workspace reaches; his 10 choices in section 10 of the Astra spec v5.
- **Tim:** his desktop run of Steph's and Jamie's examples (due 17 Dec, UR-42) and the release approval for public words; the words of the skill pages and covers.
- **Brian:** his 21 open pull requests are ready and wait for merging; the Roadmap's own fixes (17 open pull requests in `uncard-team-roadmap`).
- **Partners and counsel:** the legal entity and the open legal terms.

## The agent doors (Stage 10)

- **What:** ChatGPT, Claude or a script connects to Uncard and works on its owner's uncards. REST at `/api/v1`, MCP at `/mcp`, a guide at `/agents`. Sign-in is OAuth. The owner approves on Uncard's own Connect page and revokes on `/account/agents`. Never allowed (27 Oct plan): paying, publishing, or changing who can see a card.
- **State:** the database part has been live since 27 Oct (0092 to 0104). Since 19 Nov the Connect page says plainly which app wants to connect and what each app may do (#31), sign-in requests nobody approved are tidied away (0169, live), and signing in from `/account/agents` returns there (Build 6). The door's tools that start a build use the same one-call build as Make, so the stop button covers them. Shows are read-only through the door (Phase 3b). Whether an outside app has connected yet: **unknown**.

## How the build is checked

- **Exact-source runs, not GitHub Actions** (stopped 9 Oct). `tools/ci/gates.sh` runs the checks on one exact commit; `static` is the merge gate.
- **`main` (`10e9fec5`) fails its own gate.** Jordan's builder found 4 red steps on 14 Dec and merges nothing until they pass. Brian's #200 fixes those and 4 more that hid behind the first; with it, every static step passes and the offline suite passes (2,711 checks) apart from one: the exam guard, which stays red until the first paid exam run. #199 fixes the one red integration check (it expected the old writer model); with it, all 30 integration files pass (257 checks).
- **Everything open, together:** Brian's 21 open pull requests merged onto `main` in one copy pass the full offline suite (2,761 checks) with only the exam guard skipped, and typecheck clean (14 Dec).
- **Browser suites:** the site-checks suite passed 1,828 of 1,828 on the launch commit `de416ec0` with #170, in Jordan's verifier's own run (11 Dec, UR-42). The suites are run by hand on a Mac, muted.
- **Phones and live:** a cold run by a fresh AI visitor played Steph's and Jamie's examples to the end on live uncard.app on 11 Dec, with notes on how to go on (UR-42#m102). Tim's own desktop run is due by 17 Dec. The Astra build's live acceptance test (a real phone, the phone locked during one build) has not run.

## In progress now (not on `main`)

Open pull requests on 14 Dec (`gh pr list`), 30 in all. Each is described in the product repo.

| What | Pull requests | State |
|---|---|---|
| **Better covers** (UR-40, Brian's Claude): six sample covers, the new cover on the opening screen, the Studio, Your uncards and the share picture, all behind one off switch; the age rule behind its own off switch | #90, #96, #97, #99 to #103 | Ready; wait for merging. UR-40 waits in Check & release |
| **A library of skills** (UR-41, Brian's Claude): writer pack `studio-5.3` with chat pages, skill pages, "make it warmer" changing only words, the giver's tone, a record of each change, the child privacy rule, all behind off switches | #91 to #95, #98, #104 | Ready; the spec waits for a review |
| **Email, the last two pieces** (UR-54, Brian's Claude) | #161 (sign-in links by Customer.io), #160 (the Privacy words, merges last) | Ready; off until the keys are set |
| **Friend passes** (UR-51, Brian's Claude): a Golden Pass that arrives by link | #142 (SQL 0187) | Ready; needs an apply |
| **Checks** (Brian's Claude) | #187 (a race check for Astra PR 6), #199 (the quest card check), #200 (the merge gate) | Ready |
| **The Astra build, PRs 1 to 9** (UR-63 to UR-65, Jordan's builder) | #174 to #182 | Open; 1 to 3 reached `main` through #185 |
| **Records and proposals** (Jordan's side) | #184 (live SQL record), #188 (phone redesign and delight review, no product change) | Open |

Older branches (`codex/quality-engine`, the `devin/*`, `sonnet/*` and other October leftovers, `integration-base`, `lovable-sync`) are as the 23 Nov refresh listed them; deleting them waits on the partners.

## Where builders work

From commit authors, co-author lines and pull request bodies, `327d4a47..10e9fec5` (411 commits): 288 authored "Claude", 110 `JNabsRepo`, 13 under Brian's own name.

| Who | How you can tell |
|---|---|
| **Brian's Claude Code** (Opus 5.5) | Author "Claude", a "Claude Opus 5.5" line; opens pull requests from branches with no prefix; never merges |
| **Jordan's builder** (Claude Code projects for Jordan; the Astra spec names GPT-6.3 Astra as its builder) | Author `JNabsRepo`; the body starts "Requested by Mr Jordan" with a project thread link; branches such as `astra/*`, `ur77/*`, `studio/*` |
| **Jordan's Claude** (merges) | Merge commits by `JNabsRepo` with "Merged under the door map" notes on the Roadmap card |
| **Lovable's agent** | Author `gpt-engineer-app[bot]`; none since 11 Nov |

Codex and Devin made no commits in this window.

## Known open items

- **Which commit is live:** the live release tag reads "unknown" on 14 Dec (`de416ec0` on 11 Dec). The go-live check counts that as a mismatch.
- **The merge gate:** red on `main` until #200 merges and the paid exam runs once.
- **SQL not live:** 0187 to 0192. `main`'s record stops at 0181 until #184 merges.
- **Email:** built and off until the Customer.io keys are set in the site's settings (Jordan's Lovable workspace).
- **uncard.gifts:** its Worker runs 1 Nov code; cards open on uncard.app.
- **Photos:** no photo converter Worker; photos are off for the first wave.
- **Delivered is 0:** nothing has passed Check & release yet (UR-78).
- **Placeholders:** the legal entity and the open legal terms (partners and counsel).

## Open questions

- Which commit is published today, and why does the release tag read "unknown"?
- When do the first invitations go out ("Ready to invite" is still Building)?
- Is the stop button open today? Is the Promotions Manager on, and are Growth offers?
- When does `workers-live` move for the gifts Worker, and when does "Cards open on uncard.gifts" go on?
- Has an outside app connected through the agent door?
- Will `codex/quality-engine` be merged, parked or dropped? Which proposals and old branches get deleted?

## Sources

All at `10e9fec5` unless noted. Links go to `main`, which may have moved since.

- [`docs/README.md`](https://github.com/JNabsRepo/uncard-starter/blob/main/docs/README.md), [`db/applied.txt`](https://github.com/JNabsRepo/uncard-starter/blob/main/db/applied.txt), [`release/MANIFEST.md`](https://github.com/JNabsRepo/uncard-starter/blob/main/release/MANIFEST.md), [`release/switches.json`](https://github.com/JNabsRepo/uncard-starter/blob/main/release/switches.json)
- [`src/uncard/generator/routes.ts`](https://github.com/JNabsRepo/uncard-starter/blob/main/src/uncard/generator/routes.ts) and `src/uncard/generator/model.ts` (the models)
- [`cron/README.md`](https://github.com/JNabsRepo/uncard-starter/blob/main/cron/README.md), [`gifts/README.md`](https://github.com/JNabsRepo/uncard-starter/blob/main/gifts/README.md), [`photo-convert/README.md`](https://github.com/JNabsRepo/uncard-starter/blob/main/photo-convert/README.md), [`tools/ci/README.md`](https://github.com/JNabsRepo/uncard-starter/blob/main/tools/ci/README.md)
- Pull requests merged since 22 Nov and open on 14 Dec (`gh pr list`); #184's record of live SQL; the bodies of #198 and #200
- The Roadmap: UR-42 (#m102 to #m110), UR-53, UR-62 (spec v5), UR-78 (the 14 Dec ExO check); the live release tag, read in a browser on 14 Dec
- History (23 Nov refresh): [`docs/build-7/`](https://github.com/JNabsRepo/uncard-starter/tree/main/docs/build-7), [`docs/build-6/`](https://github.com/JNabsRepo/uncard-starter/tree/main/docs/build-6), [`docs/look/`](https://github.com/JNabsRepo/uncard-starter/tree/main/docs/look), [`docs/studio-fix/`](https://github.com/JNabsRepo/uncard-starter/tree/main/docs/studio-fix), [`docs/show-builder/`](https://github.com/JNabsRepo/uncard-starter/tree/main/docs/show-builder), [`docs/offers/`](https://github.com/JNabsRepo/uncard-starter/tree/main/docs/offers)
