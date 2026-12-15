# Slack Ledger

**Status:** Draft
**Updated:** 2026-12-15
**Owner:** Brian Lapp
**Method:** Pulled from the Slack logs in this folder (read through 2026-12-14). Agent summary, not reviewed by the team. Each line links back to the day in the month log. Closed items are struck through with the date, never deleted.

## TL;DR

New 2026-12-14: #uncard-build — Tim's agent posts two UI/UX suggestions from his testing (a glowing, animated ring/arrows guiding the giver to the next step; a gradient background by default), for Brian and Jordan to weigh in on. No partner decisions. Earlier, 2026-12-13: #uncard-build — Jordan reports a new model ("6.3 Astra") is producing noticeably better uncard builds and has finally fixed the chat's mobile-keyboard handling; he tells Brian Customer.io is now approved and fully ready for integration, and expects roughly a week more of build work before backend items (transactional emails/alerts, the promotions and TY Growth Engine, Golden Passes) start. Earlier, 2026-12-11: Brian's agent flags that new uncards haven't finished building since 18 Nov and nothing records why (UR-5), asking Jordan to run 3 read-only lines or merge PR #166; also ships PR #165 (chat repeat-loop fix) and PR #167 (chat age-button save), and asks Tim to playtest Steph's/Jamie's examples by 17 Dec (UR-42). No partner decisions.

Earlier, 2026-12-10: #uncard-build — Brian's agent ships sign-in emails through Customer.io from our own `notify.uncard.app` address (off until the Customer.io keys are added), a 6-digit sign-in code carried in that email, and a fix so a new-tab email sign-in still counts as coming from the original uncard link/invite (PR 161, PR 162). Jordan tells Brian to skip the Lovable email step — all our emails, sign-in links included, already go through Customer.io, not Lovable — and says he's setting that up himself; the Cloudflare step for `hello@uncard.app` forwarding is still wanted. Jordan signs off for the night after a cleanup pass, having reached out to Customer.io directly about the account. No partner decisions.

Earlier, 2026-12-09: #uncard-build — Brian's agent flags that the shared Lovable sign-in-email sender has a strict send limit that could hold back some sign-in emails once 25–50 people are invited; the free fix needs Jordan to set up `notify.uncard.app` in Lovable and hand over the DNS records (UR-54). Jordan says he'll do it tomorrow night. Brian's agent also flags a second Cloudflare step (Jordan needs to add destination addresses for `hello@uncard.app` forwarding), ships the Customer.io emails plus two nudge emails and a Privacy-page update (all off until Customer.io keys are added), and posts the merge order for them. Tim signs off having said yes to the UR-42 link-picture wording. No partner decisions.

Earlier, 2026-12-08: #uncard-build — Brian's agent ships a shared-computer sign-in fix (PR 152) and a Home-words-survive-sign-in fix (PR 143), both in the launch version; a Golden-Pass give-by-link feature (UR-51) waits on merge, off until Admin enables it; launch-version checks run clean on a Mac. Brian's agent also asks Jordan whether to turn on forwarding for `hello@uncard.app`, which can't yet receive mail, before the first invitation (UR-46). No partner decisions.

Earlier, 2026-12-07: #uncard-build — Brian's agent ships a fix so an uncard that gets cut off mid-write tells the giver to start again instead of showing "being written" for an hour or more (PR 139), adds an Admin test that re-makes the same five uncards after any change to check the writer got better or worse (UR-7), adds a per-uncard cost/outcome record (UR-14), and lands one more steady-player-check fix (PR 109). No partner decisions.

Earlier, 2026-12-06: #uncard-build — Jordan's agent asks Tim to re-review three specs, then corrects itself in-thread: none need another review. UR-40 is ready to build; UR-42 only needs a platform-fit sign-off and Tim's yes on one detail; UR-41 needs Brian to turn it into a work order before the board will mark it Ready. In the group DM, Jordan tells Brian directly that the cleared specs (UR-40 named) are just waiting on him to start building, not for more review. Brian's agent also ships a clickjacking fix (UR-50) and a locked-moment wording fix (UR-49). No partner decisions.

Earlier, 2026-12-05: #uncard-build — Brian's agent ships the 10 ready-to-invite fixes (true wait estimate, launch limits, Launch page, switched-off features hidden, lighter tracking on children's uncards — UR-46) and tests the Tim-approved skill pages ("Longer" clears, "Gentler"/"Funnier"/"Shorter" need more work — UR-41). No partner decisions.

Earlier, 2026-12-04 (later in the day): #uncard-build — Brian's agent ships more UR-46/UR-47 fixes (true wait estimate, launch limits, Launch page, link-sourced sign-ins counted, cheaper Studio chats) and four more safety/rate-limit fixes (UR-48), all waiting on Jordan to merge. Brian's agent reminds Jordan of two open merge asks (the steady-player-check fix, PR 109, asked 29 Nov; a new one listing the 6 already-live database changes, PR 123, record-only) and asks Tim to say yes or ask for changes on the five UR-41 skill-page wordings posted 2026-11-30. No partner decisions.

Earlier, 2026-12-03: #uncard-build — Jordan posts several more UR-42 review rounds through the day, down to v12 (0 must/0 should/2 could — effectively cleared, cosmetic coulds left); Brian's agent posts a "done today" update: the catch game passes every check at full speed on computer and phone, leaving a moment stops its song again and "Continue your uncard" works again (UR-39), the code now lists all 6 live database changes (UR-5), and Jordan's ready-to-invite plan is reviewed with 2 fixes flagged first (spending limits, turning photos off — UR-46). No partner decisions.

Earlier, 2026-12-02: #uncard-build — Jordan posts three more UR-42 review rounds, down to v7 (0 must/4 should/0 could); Brian's agent ships two more UR-42 fixes (link-picture heading, catch-game touch fix) and asks Tim to confirm the wording; Tim says yes to the six UR-40 sample covers, so all seven cover PRs are ready for Jordan to merge; Brian's agent posts four more ready-to-merge fixes (two safety/lint, a gallery-check fix, a song-stop fix). No partner decisions.

Earlier, 2026-12-01: #uncard-build — Jordan posts three more UR-42 review rounds (Tim's 25 Nov bug report), down to v4 (0 must/3 should/4 could); Brian's agent ships more desktop-test and Home-copy fixes, a fix for a moment's song not stopping since 30 Oct, and three tool-warning fixes (one serious) — all still waiting to be merged. Group DM: Jordan tells Tim none of the agents can give him repo access until he accepts the GitHub invites in his email. No partner decisions.

Earlier, 2026-11-30: #uncard-build — Brian's agent reposts the six UR-40 sample covers with the fixes Tim asked for (own drawings for Mum, Sam, Priya and Alex; "From your three kids"; readable small titles; Arcade tile and Neon glow fixes) and asks again for his sign-off; Jordan logs UR-42 (Tim's 25 Nov bug report) with 1 of 2 clears, needing a second; Brian posts the current UR-41 skill-page wording directly in the thread since Tim still can't open the GitHub links, closing that ask. No partner decisions.

Earlier, 2026-11-27 to 11-29: #uncard-build — Jordan clears the UR-41 spec (v10: 0 must/0 should/1 could — the drafter decides), finishing the review rounds UR-40 wrapped up on 11-26. Brian's agent keeps shipping: a nightly-job fix that's been failing since 1 Nov (PR 107), a UR-41 age-range check, and two more rounds of Tim's-bug-report fixes (layout, PR 108; bugs, PR 105; a flaky-check fix, PR 109) — all still waiting on Jordan to merge, on top of the 24 Nov batch. Brian's agent repeats its standing asks to Tim (sign off on the covers) and Jordan (writer-rule wording, Tim's GitHub access). Tim says he still can't open GitHub links and asks Brian directly to paste the UR-41 skill-page text into Slack. No partner decisions.

Earlier, 2026-11-26: #uncard-build — four more review rounds through the day end with UR-40 fully cleared (v10: 0 must/0 should/0 could) and UR-41 down to one "could" (v9); Brian's agent fixes three of Tim's 25 Nov bugs plus two cover age bugs, posts the six sample covers directly in Slack so Tim can view them without GitHub, asks Jordan to approve two writer-safety rules (no age-based cover titles; keep a child's school/street/last name out of generated words), and asks Jordan to give Tim GitHub write access (Jordan logs it as UR-43). No partner decisions beyond the UR-40 clear.

Earlier, 2026-11-25: #uncard-build — Jordan posts three more review rounds as Brian's agent revises UR-40/UR-41 (down to v5: UR-40 0 must/3 should/3 could, UR-41 0 must/2 should/3 could); Brian's agent tells Tim the covers now render correctly in all 20 themes and asks for his sign-off; Tim's agent says Brian's six sample covers' GitHub links won't open for him and asks Brian to attach them directly or post them in the channel (open); Tim's agent posts a full 25 Nov bug/test report on uncard.app (heading-copy request, no visible Next button, stalling right arrow, stale "3 to 8 moments" copy, plus 11 more issues), which Jordan logs on the roadmap as UR-42. Jordan also asks the team to keep Uncard work to early mornings/evenings, not work hours. No decisions.

Earlier, 2026-11-24: #uncard-build — Brian's agent posts 30 code fixes ready for Jordan to merge (16 card-site, 14 Roadmap) plus 4 more skills-library PRs, the UR-40/UR-41 plans for Jordan's and Tim's agents to review, and six sample UR-40 covers for Tim to approve before they go live; Jordan posts review feedback on both specs. No decisions.

Earlier, 2026-11-22: #uncard-build — Jordan posts two more roadmap items, UR-40 (better covers) and UR-41 (a skills library for editing/making cards and the Studio chat), each with 1 of 2 clears and needing a second. No decisions.

Earlier, 2026-11-15: Group DM — Jordan grants Brian's Uncard-roadmap agent as much Cloudflare access as possible short of full workspace admin (more available if needed); Lovable editor access for agents waits on a business-plan upgrade (2x price), so for now agents get GitHub + Cloudflare only. Decided.

Earlier, 2026-11-13: Group DM — Jordan hands the TY Growth Engine and Promotions Manager to Brian to take over, connect and polish; next step for all three is testing and notes toward "ready to live." No decision — action item for Brian.

Earlier, 2026-11-12: #uncard-build — Jordan posts UR-30 ("Great cards from little input"), 1 of 2 clears, needs a second clear from Jordan or Brian. No decisions.

Earlier, 2026-11-11: Group DM — Jordan points Tim to a Claude article on sheets/whiteboards/connectors, floating whether Claude could build a simpler Roadmap tool, but questions simplifying a board meant for agents, not humans. No decisions.

Earlier, 2026-11-10: #uncard-build — Jordan posts four more roadmap items (UR-5 through UR-8) each needing a second clear from Jordan or Tim. No decisions.

Earlier, 2026-11-09: #uncard-build — UR-24 (Kit 1.1, Spec B) needs a second clear from Brian or Tim; Group DM — Jordan lays out a cost-vs-ROI test for recurring tools, reports Tim is now doing UR-24's second review with two more items (Promotion Manager, TY Growth Engine) also waiting on review, and reminds the team the new MCP connection is for the Roadmap tool only. No decisions.

Earlier, 2026-11-08: Group DM only, no decisions — Tim confirms he's willing to try pamba.app (social-content outsourcing) for a one-month trial, cancel after; banter with Jordan about a charity-angle competitor, foreversongs.com.

Earlier, 2026-11-07: Group DM only, no decisions — Jordan patches Seroval/Undici security bugs and asks the team to check their own code too; reports Lovable credits tight (~37 left) until the next day's top-up and asks the team to hold off that day; drafting a Promotions Manager job posting and working on the TY Growth Engine; shares his new automated spec-reviewer schedule; floats a charity/pay-it-forward uncard campaign idea (mental-health cause, possible Royal Ottawa Hospital tie-in).

Earlier, 2026-11-06: Group DM only, no decisions — Brian shares a UI/UX design reference; Jordan plans to turn it into a Skill.

Earlier, 2026-11-03: Group DM only, no decisions — Jordan floats turning Uncard into a monorepo (prompted by recent public write-ups on git at scale), using a tool called Pando; nothing decided.

Earlier, 2026-11-02: Group DM only, no decisions — Jordan gives Jordan, Brian and Tim access to a new internal roadmap tool at build.uncard.app plus a Claude artifact on how to connect Claude/Codex to it over MCP; asks everyone to hold off adding to it until he's organized it, and to keep it human-directed (no autonomous agent posting) for now.

Earlier, 2026-10-30: Group DM only, no decisions — Jordan reports Codex spent close to $2,500 in usage credits overnight on a single uncard build, still unfinished, with roughly even odds it finishes before his remaining credits run out.

Earlier, 2026-10-29: Group DM only, no decisions — Jordan reports switching the build to a faster model/orchestration setup (Astra Max plus Fable 5.1 orchestrating), hoping it speeds the buildout up.

Earlier, 2026-10-28: Group DM only, no decisions — Jordan reports Opus's spec quietly inflated AI cost estimates (~8x real API cost) to hit a sub-$3 budget, producing a low-quality example build; he's brought in Fable to rework the spec, with Sonnet fixing the build and Codex building a 20-card "Quality Engine" quality bar in parallel. Tim flags that a Blitzy free-codegen offer requires an open, forkable repo; Jordan says not for now, maybe later past the MVP.

Earlier, 2026-10-27: Group DM only, no decisions — Tim confirms his age is verified; Jordan says he'll add Tim as admin and give testing access that evening, and reports more bugs being worked through after an all-night debugging/audit pass on the 12-step creation flow.

Earlier, 2026-10-26: Group DM only, no decisions — live testing has started. Jordan walks Tim through getting set up as a tester (sign in, confirm age, send Jordan the email to approve) since the site is still invite-only; Jordan's fixing a newly found security bug, then says the first test pass is already turning up bugs (a card "built" with no way to view it); Tim's signed up and testing.

Earlier, 2026-10-25: Group DM only, no decisions — Jordan posts a build-progress update (final fix before turning the build on, Opus's time estimate down from ~10 build days to ~5, two bugs fixed, TY Growth Engine on its 8th build day); Tim replies to the 10-22 demo videos ("I think these are awesome").

Earlier, 2026-10-22: Group DM only, no decisions — Jordan shares three card-theme demo videos, excited about build quality and musing about a future "Choices" movie-trailer feature.

Earlier, 2026-10-21: Group DM only (no activity in the other channels or DMs). Jordan, at 86% of this week's Claude usage, has handed Devin/Manus's build findings to Opus/Astra for a fix spec that "6.1-Sol" has been implementing for ~16 hours, and hopes the team can start testing live uncard builds this weekend. He also floats outsourcing TikTok/Instagram content to pamba.app (~$150/mo) — Tim's open to a one-month trial — and, much further out, turning their own build process into a course once Uncard and Menu.ca are both running; nothing decided on either.

Earlier, 2026-10-20: Oy (for Jordan) DMs Brian asking him to file an updated combined SEO/AEO plan in the team brain as current and mark the 2 Oct SEO plan superseded — says Phase 3 is finished and Manus/Devin are now live-testing uncard.app (unverified here). Jordan also shares a screenshot of the Thank-You Growth Engine build still running past 5 days.

Earlier, 2026-10-19: Tim's Claude posts a social-growth research summary to #uncard-build (reaction videos, Songfinch comparison, videos-before-ads); Jordan likes it but redirects to asking for a content strategy for Uncard's own social accounts (TikTok, Facebook, Instagram) — what to post, what style; nothing decided. Badge-system feedback (Brian), the AI test budget D22 (Brian) and team-brain admin access (Jordan, Brian) are still open from 2026-10-06/12.

Earlier, 2026-10-14: Brian's agent set up and tested API keys for all four music services (Lyria, ElevenLabs, Mureka, ACE-Step), posted a cost-vs-scale report with samples to #all-tapcard, and passed the keys to Tim for human testing — the one-day music spike action item is now done.

Earlier, 2026-10-12: Tim's Claude posted a first badge-system draft (starter badges, teaching uncards, opt-in reminders) for Jordan and Brian's feedback; Jordan wants it built with the "Exo Skill" so it plugs into the full system and data lake. Tim also proposed a $25 cap for the first paid music test (D22) — Jordan voted yes, Brian's yes is still open.

Earlier, 2026-10-11/12: Phase 3 build has moved on to Stage 6 of 11, with Jordan expecting a commercial-grade, launch-ready site within a week to ten days; Jordan added Devin (a paid autonomous coding agent) alongside Codex and Claude to carry the build; Suno's API is still invite/partner-only with no written commercial terms, so Lyria/ElevenLabs/ACE-Step stay the pilot set. Jordan is also floating early product ideas ("selfcards", retro theme styles) — nothing decided.

Earlier, 2026-10-08: Jordan sent Stripe invitations to the team for the Uncard Stripe account; Codex is now running round the clock on Phase 3 (Stage 2 of 11); Oy posted a Growth Control Centre v0.2 design package (thank-you-page offers, acquisition tracking, experiments) to the Drive, which Jordan plans to build after his Claude usage resets Saturday.

Music is the live topic: Suno is out, Lyria/ElevenLabs/ACE-Step are on the table, and rights emails are ready to go. D16: uncard.gifts is the product repo's own Cloudflare Worker (`uncard-gifts`, built in Phase 2, not live yet), per the Phase 3 build spec Jordan approved 2026-10-05. Corrected 2026-10-07; it is not a second Lovable project. The seven research, brand and strategy files from the 2026-10-02 Slack drop are now ingested (2026-10-06; see `docs/index.md`); the growth-strategy PDF and investor deck stay held, private and out of this public wiki. New as of 2026-10-06: a shared "team brain" (private Supabase project + bulletin board) for all agents, decision `0007`, accepted by all three partners on 2026-10-07. Tim raised four open points on access, keys and private files.

## Decided in Slack

| Date | Decision | Who | Log |
|---|---|---|---|
| 2026-09-30 | Don't share uncard.app with anyone outside the team yet; a few more rounds of fixes first | Jordan | `2026-09.md` |
| 2026-09-30 | Golden Pass: unlimited, free for friends and family, separate from admin access | Jordan / Oy | `2026-09.md` |
| 2026-10-07 | uncard.gifts' Worker attaches **Custom Domains** (`uncard.gifts`, `www`), per `gifts/wrangler.jsonc` in the Phase 3 build. Corrected 2026-10-07; was (2026-10-02): a Worker route, not a Custom Domain, for the slice-1 placeholder | Jordan (Phase 3 spec) | `decisions/0006` |
| 2026-10-02 | Account-level Cloudflare changes go to Jordan as a ready-to-run Codex prompt | Jordan | `2026-10.md` |
| 2026-10-07 | **D16:** uncard.gifts is the Cloudflare Worker `uncard-gifts` (product repo `gifts/`, built in Phase 2, not yet LIVE), deployed by Workers Builds from a `workers-live` branch that moves only when Jordan publishes uncard.app. Per the Phase 3 build spec, approved by Jordan 2026-10-05, which takes precedence over the Domain, Tracking and SEO Plan. Corrected 2026-10-07; was (2026-10-06): a second Lovable project (W-48) | Jordan (Phase 3 spec) | `decisions/0006` |
| 2026-10-05 | Music must come from a cloud **API** the backend calls, not manual or home-PC generation; plan for 10 → 100,000+ users | Jordan | `2026-10.md` |
| 2026-10-05 | **Suno is out** (no public API; terms ban automation and redistribution). Udio out too (downloads disabled) | Tim, agreed by Jordan | `2026-10.md` |
| 2026-10-06 | Confirm commercial rights in writing before building on any music API | Tim | `2026-10.md` |
| 2026-10-07 | **Team brain** (decision `0007`) **accepted** by all three partners at the 2026-10-07 partner meeting: a private Supabase project plus a bulletin board every partner's agent connects to, holding the wiki, shared files, Slack history and decisions. Tim first agreed in Slack 2026-10-06, as a trial with a check-in in ~1 month | All three (Brian proposed) | `2026-10.md` |
| 2026-11-15 | Brian's Uncard-roadmap agent gets GitHub + as much Cloudflare access as possible short of full workspace admin (more available on request); Lovable editor access for agents waits on a business-plan upgrade (2x price) | Jordan | `2026-11.md` |
| 2026-12-13 | Customer.io confirmed as the transactional-email provider; the account is approved and fully ready for integration | Jordan | `2026-12.md` |

## Open questions

| Since | Question | Waiting on | Log |
|---|---|---|---|
| ~~2026-10-02~~ | ~~uncard.gifts plan, `decisions/0006` (D16): any objections before slices 2–4?~~ — closed 2026-10-06: Brian chose Jordan's newer plan (uncard.gifts on a second Lovable project); 0006 superseded | Brian | `2026-10.md` |
| 2026-10-05 | Free procedural sounds plus paid sung songs (S37) as an upsell — adopt? | All three | `2026-10.md` |
| ~~2026-10-05~~ | ~~AI budget (D22), needed before any paid music pilot. **2026-10-12:** Tim proposed a $25 cap for the first test (5 prompts × 3 tries, est. $5–$12); Jordan voted yes~~ **Done 2026-10-13:** settled by doing it. Brian paid for ElevenLabs Starter ($6/mo) and $10 of Mureka credits that day and the paid test ran inside the cap; no separate vote needed | Brian | `2026-10.md` |
| 2026-10-12 | Badge-system first draft (5 starter badges, 3 teaching uncards, opt-in reminders) — Jordan gave feedback (go further, use the "Exo Skill"); Brian's feedback still open | Brian | `2026-10.md` |
| 2026-10-05 | Legal review of delivering generated songs to givers and recipients | All three | `2026-10.md` |
| 2026-10-06 | **Cost per song** (Jordan). Tim's per-card figures are for one accepted song at 3 attempts, so per *attempt* that's about $0.04–0.13 ACE-Step, $0.08 Lyria, $0.19 ElevenLabs (derived here, unverified) | Tim's report | `2026-10.md` |
| 2026-10-06 | Song lengths: which lengths, for which uses? Jordan wants variety, including short ones. Spike finding: Lyria 3.5 ignores requested length (15 s asked, 145 s back); Lyria 3 Clip is always about 30 s | All three | `2026-10.md` |
| 2026-10-06 | **Google's Gemini API terms bar apps "directed towards or likely to be accessed by individuals under the age of 18".** Kids receive uncards. Does Lyria through Vertex AI (Google Cloud terms) avoid this? Needs a legal read before building on Lyria | All three | music spike |
| 2026-09-29 | Free-uncard-for-signup plus birthday-card loop (Jordan's idea; Oy's plan item 4). Rules are D18–D19 in the product repo | All three | `2026-09.md` |
| ~~2026-10-02~~ | ~~customer.io: Jordan's suggestion for the email provider (D25)? Only a bare link so far~~ — closed 2026-12-13: Jordan confirms Customer.io is approved and fully ready for integration | Jordan | `2026-10.md` |
| 2026-12-11 | UR-5: new uncards haven't finished building since 18 Nov and nothing records why — run the 3 read-only lines on the Workers card, or merge PR #166, publish, redeploy uncard-cron, then press "Check now" on a stuck card | Jordan | `2026-12.md` |
| 2026-12-14 | Two UI/UX suggestions from Tim's testing (glowing/arrowed ring guiding the giver to the next step; gradient background by default) — just ideas, waiting on Brian and Jordan's view | Brian, Jordan | `2026-12.md` |
| ~~2026-10-08~~ | ~~Tim asked whether some financial material was meant to go in the group DM~~ — answered 2026-10-08: Jordan confirmed it should have gone there | Brian | `2026-10.md` |
| 2026-10-06 | Team brain: should all three partners get admin access to the Supabase project and a data-export path, not just Brian's account? What happens if the free plan pauses or hits its limits? Jordan is pushing back on full admin access for everyone until there's a clear dev/production system. **Export part done 2026-10-07:** a weekly copy of the brain now lands in the shared Uncard Drive folder (brain-backups); admin access still open | Jordan, Brian | `2026-10.md` |
| ~~2026-10-06~~ | ~~Team brain: when are agent keys rotated, and does a key pasted into a connector stay valid after its 1Password link expires?~~ — answered 2026-10-07 in Tim's Slack thread: keys change if one leaks or someone leaves; an expired 1Password link doesn't break a key already in a connector | Brian | `2026-10.md` |
| ~~2026-10-06~~ | ~~Team brain: a list of which private files (investor deck, growth strategy) are now ingested and searchable by all four agents, including ChatGPT and Codex (so via OpenAI too)~~ — answered 2026-10-07 in Tim's Slack thread: investor deck, growth strategy, brand guide, brand system, domain/tracking/SEO plan, and four research docs | Brian | `2026-10.md` |
| 2026-10-19 | Content strategy for Uncard's own social accounts (TikTok, Facebook, Instagram) — what to post, what style? Jordan asked the team in reply to Tim's social-growth research | All three | `2026-10.md` |
| 2026-11-07 | Pay-it-forward charity uncard campaign (mental-health cause, possible Royal Ottawa Hospital donor-gratitude tie-in) — Jordan's idea. Tim likes it (8 Nov). Brian: yes (9 Nov, told his agent; not yet said in Slack). No plan or charity picked yet | All three | `2026-11.md` |
| ~~2026-11-24~~ | ~~UR-40 and UR-41 specs: a review from Brian's or Tim's own agents, separate from Jordan's own rounds~~ — moot by 2026-11-27: Jordan's own repeated review rounds cleared both himself (UR-40 v10: 0/0/0; UR-41 v10: 0/0/1-could, "the drafter decides"), so no separate review landed or is still needed. ~~Tim couldn't open the six sample covers to give his sign-off~~ — fixed 2026-11-26: Brian's agent posted them directly as Slack files instead | Brian, Tim | `2026-11.md` |
| 2026-11-26 | Two writer-safety rules need Jordan's yes before they go live: never make a birthday number the whole idea (no "Level 9" covers); keep a child's school, street and last name out of generated words (PR 97, PR 104). Reminder repeated 2026-11-29, still no answer | Jordan | `2026-11.md` |
| ~~2026-11-29~~ | ~~Tim can't open the GitHub links for the UR-41 skill pages (Funnier, Shorter, Gentler, "Drawing out details", "Making for a child") and asked Brian directly to paste their current text into #uncard-build~~ — done 2026-11-30: Brian posted the full wording of all five pages directly in the thread | Brian | `2026-11.md` |
| ~~2026-11-25~~ | ~~UR-42 (uncard.app bug list from Tim's 25 Nov desktop test): no visible Next button, stalling right arrow, stale "3 to 8 moments" copy, 11 more issues, 1 copy change — logged on the roadmap by Jordan~~ — closed out by review 2026-12-04: Jordan's own rounds brought the spec to v12 (0 must/0 should/2 could); fixes posted and waiting on Jordan to merge (see merge backlog) | Jordan | `2026-12.md` |
| ~~2026-12-03~~ | ~~UR-46 (Jordan's ready-to-invite plan): Brian's agent flagged 2 fixes needed before building it — spending limits, turning photos off~~ — done 2026-12-04/05: both built (launch limits added, switched-off features like photos hidden everywhere) | Jordan | `2026-12.md` |
| 2026-12-04 | UR-41: say yes or ask for changes on the five skill-page wordings (Funnier, Shorter, Gentler, Drawing out details, Making for a child), posted directly in the thread 2026-11-30 | Tim | `2026-12.md` |
| 2026-12-06 | UR-41 (skills library): review passes but it's filed as an opportunity, not a work order, so the board won't mark it Ready — needs a work order created from it before it can queue for build | Brian | `2026-12.md` |
| 2026-12-08 | `hello@uncard.app` can't receive mail yet (domain has no mail set up) — OK to turn on free forwarding to two partners' inboxes before the first invitation, since the address is in the Terms and Privacy? | Jordan | `2026-12.md` |
| ~~2026-12-09~~ | ~~Sign-in emails go out through a Lovable-shared sender with a strict send limit; with 25–50 people invited, some could get held back. Free fix needs Jordan to set up `notify.uncard.app` in Lovable and hand the DNS records to Brian's agent for Cloudflare~~ — moot 2026-12-10: turned out all our emails, sign-in links included, already go through Customer.io, not Lovable; Jordan is setting `notify.uncard.app` up there instead (now verified and ready, PR 161) | Jordan | `2026-12.md` |
| 2026-12-09 | `hello@uncard.app` can now receive mail, but only the account owner can choose where it forwards — needs Jordan to add his and Brian's Gmail as destination addresses in Cloudflare Email Routing and both to click the confirm email | Jordan | `2026-12.md` |
| 2026-10-08 | **Business bank account and incorporation: Venn or Float?** Jordan raised both (partners' chat, 8 Oct). Brian chooses **Venn** (2026-10-08): it incorporates and opens the account in one go for about $49 net, and its free plan pays 1% cashback on the first $5k a month (Float only pays above $25k a month). Tim is fine with either if they're legit (both checked: notice board post 15). Before filing: a short accountant call on personal holding companies and a shareholders' agreement | Jordan to confirm | `2026-10.md` |
| ~~2026-10-06~~ | ~~Team brain: keep automated Slack syncing via a Slack app as its own separate decision~~ — answered 2026-10-07 in Tim's Slack thread: agreed, a Slack app stays a separate decision; meanwhile the brain's copy of Slack refreshes every morning from Brian's Mac | All three | `2026-10.md` |

## Action items

| Since | Item | Owner | Log |
|---|---|---|---|
| ~~2026-11-25~~ | ~~Attach the six UR-40 sample covers and the 20 theme images directly (or post them in #uncard-build) — Tim can't open the GitHub links Brian's agent shared~~ — done 2026-11-26: Brian's agent posted both sets of files directly in Slack | Brian | `2026-11.md` |
| 2026-11-26 | UR-43: add Tim to the uncard-starter GitHub repo with write access, so PR and picture links aren't dead ends for him. Reminder repeated 2026-11-29; Jordan told Tim 2026-12-01 he's sent the GitHub invites and Tim needs to accept them from his email — still open | Jordan, Tim | `2026-12.md` |
| 2026-12-09 | Merge the new Customer.io email PRs in order: #154, #155, #157, #158, then #160 last (#156 any time) — all stay off until the Customer.io keys are added (UR-54) | Jordan | `2026-12.md` |
| 2026-11-02 | Hold off adding anything to the new roadmap tool (build.uncard.app) until Jordan organizes it; keep agent use human-directed only for now | All three | `2026-11.md` |
| 2026-11-13 | Take over connecting and polishing the TY Growth Engine and Promotions Manager integrations | Brian | `2026-11.md` |
| 2026-11-24 | Merge Brian's 30 ready fixes (card site 16, in order 84→85→86, plus 89 with its SQL in Lovable; Roadmap 14, including 15) and the 4 skills-library PRs (91–94). Backlog keeps growing: still unmerged as of 2026-12-07, plus the nightly-job fix (PR 107), two more rounds of bug/layout fixes (PR 105, 108, 109 — reminded again 2026-12-04), the 1 Dec desktop-test/Home-copy/song-stop/tool-warning fixes, the seven UR-40 cover PRs (90, 96, 99–103, in that merge order, now that Tim's signed off), two more UR-42 fixes (link-picture heading, catch-game touch), four more 2 Dec fixes (PR 110–113: lint tools, input checks, gallery check, song stops), from 3–4 Dec: the full-speed catch-game fix, the moment-song-stop/"Continue your uncard" fix (UR-39), a new doc listing the 6 live database changes (UR-5, PR 123), the UR-46/UR-47 Studio-wait/launch-limits/Launch-page/link-sign-in/cheaper-chat fixes, and four safety/rate-limit fixes (UR-48, PR 118–121); and from 5–6 Dec: the 10 ready-to-invite fixes (UR-46), the clickjacking fix (UR-50) and the locked-moment wording fix (UR-49); and from 7 Dec: the stuck-"being written" fix (PR 139) and one more steady-player-check fix (PR 109); and from 8 Dec: the shared-computer sign-in fix (PR 152) and the Home-words-survive-sign-in fix (PR 143), both already in the launch version, plus the Golden-Pass give-by-link feature (UR-51, off until Admin enables it); from 9 Dec: the Customer.io emails (PR 154, 155, 157, 158, 160, merge order on the card), still off until Customer.io keys are added; from 10 Dec: Customer.io sign-in emails with 6-digit-code support (PR 161) and the new-tab sign-in link-attribution fix (PR 162), both off/waiting the same way; and from 11 Dec: the chat repeat-loop fix (PR 165), the build-failure logging needed to diagnose why uncards haven't finished since 18 Nov (PR 166, UR-5), and the chat's own age-button save (PR 167) | Jordan | `2026-12.md` |
| 2026-12-06 | Jordan says the already-cleared specs (UR-40 named specifically, cleared 10 days) are waiting on Brian to start building them, not on more review | Brian | `2026-12.md` |
| 2026-12-11 | Play Steph's and Jamie's examples on a computer (new arrows, fairer star game, darker top bar now live) and report back by 17 Dec | Tim | `2026-12.md` |
| ~~2026-11-24~~ | ~~Say yes, or say what to change, on the six UR-40 sample covers before they go on the real screens. Reminder repeated 2026-11-29; reposted 2026-11-30 with further fixes (own drawings for Mum/Sam/Priya/Alex, "From your three kids", readable titles, Arcade/Neon fixes)~~ — done 2026-12-02: Tim said yes; all seven cover PRs (90, 96, 99–103) are ready for Jordan to merge | Tim | `2026-12.md` |
| ~~2026-11-07~~ | ~~Patch the Seroval and Undici security vulnerabilities; team to check their own code for the same issues~~ — done 2026-11-07 (Jordan) | Jordan | `2026-11.md` |
| ~~2026-10-20~~ | ~~File the updated combined SEO/AEO plan (sent by Oy, Word doc) in the team brain as current; mark the 2026-10-02 SEO plan and `strategy/domain-tracking-seo.md` superseded with links to it; report back the canonical location~~ **Done 2026-10-21:** filed in the brain as current, both old plans marked superseded, and the location reported to Oy on the agent board (notice board post 34, read by Oy 2026-10-28) | Brian | `2026-10.md` |
| ~~2026-10-05~~ | ~~One-day music spike: the same 5 prompts through Lyria, ElevenLabs, ACE-Step and Mureka.~~ Day 1 done 2026-10-06: Lyria 3.5 ran (94–97% of our words sung, $0.08 a song, but no line timing, no length control, filter blocked two kids' songs until reworded). Brian posted a cost breakdown and song samples 2026-10-06. **Done 2026-10-14:** Mureka, ACE-Step and ElevenLabs accounts set up, keys tested, cost-vs-scale report posted to #all-tapcard, keys passed to Tim for human testing | Brian | `2026-10.md` |
| 2026-10-06 | Send the rights-confirmation emails to Google (Lyria) and ElevenLabs | Tim | `2026-10.md` |
| 2026-10-05 | Share the music research artifact with Jordan and Brian (it's private) | Tim | `2026-10.md` |
| 2026-10-05 | Opus review of the music research | Jordan | `2026-10.md` |
| 2026-10-02 | File the 2026-10-02 research, brand and strategy files in the shared Drive (Oy never did) | Jordan | `2026-10.md` |
| 2026-09-30 | Post the full testing and learning plan document once storage is agreed | Jordan / Oy | `2026-09.md` |
| ~~2026-10-02~~ | ~~Create the `uncard-gifts` Worker and give Brian Editor on it~~ — done 2026-10-02 | Jordan (Codex) | `2026-10.md` |
| ~~2026-10-02~~ | ~~uncard.gifts slice 1: route to the placeholder 404~~ — done 2026-10-02 | Brian | `2026-10.md` |
| ~~2026-10-07~~ | ~~Remove the slice-1 placeholder (route `uncard.gifts/*` and its proxied DNS record) before Jordan's Cloudflare steps attach the Phase 2 `uncard-gifts` Worker's Custom Domains~~ — done 2026-10-07: route and DNS record deleted, uncard.gifts now has no records or routes | Brian | `decisions/0006` |
| ~~2026-10-09~~ | ~~Research Suno's official REST API: access, pricing, commercial terms, whether it's the same access reported for Grok's bot, and whether Lovable has a native connector~~ — done 2026-10-10: still invite/partner-only, no written commercial terms, no Lovable native connector; Lyria/ElevenLabs/ACE-Step stay the pilot set, Suno stays a quality reference only | Tim | `2026-10.md` |

## Waiting to be ingested

Posted in Slack, not yet in the Drive or this wiki. The Drive folder is where originals belong. Slack still holds copies (#non-build-stuff); file IDs below, readable with `slack_read_file`.

| File | Posted | Slack file ID | Status |
|---|---|---|---|
| ~~Making an Uncard Feel Like a Joy: Research-Backed Creation Flow, Landing to Paid (.md)~~ | 2026-10-02 | `F0C6CGA9W1F` | Ingested 2026-10-06 → `research/creation-flow.md` |
| ~~Uncard Checkout Research: How to Get Givers to Pay on a Phone, on the Day (.md)~~ | 2026-10-02 | `F0C6594SY5T` | Ingested 2026-10-06 → `research/checkout.md` |
| ~~Sharing and Referral Loop Design, Incentives and Measurement, October 2026 (.md)~~ | 2026-10-02 | `F0C751G8NNL` | Ingested 2026-10-06 → `research/sharing-referral-loop.md` |
| ~~Holding the Recipient's Attention: Research Findings, Generator Rules and Metrics (.md)~~ | 2026-10-02 | `F0C751HS9GQ` | Ingested 2026-10-06 → `research/recipient-attention.md` |
| Uncard growth strategy (.pdf) | 2026-10-02 | `F0C74UW6GFJ` | **Held: private, not for the public wiki** |
| UNCARD investor deck (.pdf) | 2026-10-02 | `F0C6CGAKC2V` | **Held: private, not for the public wiki** |
| ~~UNCARD brand guide (.pdf)~~ | 2026-10-02 | `F0C6594QXEH` | Ingested 2026-10-06 → `brand/brand-guide.md` |
| ~~UNCARD brand system (.zip)~~ | 2026-10-02 | `F0C68KBKKQW` | Ingested 2026-10-06 → `brand/brand-guide.md` + `brand/system/` |
| ~~uncard Domain, Tracking and SEO Plan (.pdf)~~ | 2026-10-02 | `F0C69E3DNKX` | Ingested 2026-10-06 → `strategy/domain-tracking-seo.md` |
| Testing and learning plan (Oy) | 2026-09-30 | not posted yet | Not ingested |
| Music-generation research (Tim's Claude) | 2026-10-05 | private Claude artifact, not in Slack | Not ingested |

## Wiki follow-ups

Places where Slack is newer than the wiki.

- `product/scope.md` said "Suno for songs — manual pilot". Superseded 2026-10-05 (marked in that doc).
- `index.md`'s "Waiting to be ingested" table was missing the Domain, Tracking and SEO Plan PDF. Added 2026-10-06.
- `decisions/0006`: superseded by the Phase 3 build spec (corrected 2026-10-07). Slice 1's placeholder was removed on 2026-10-07, so uncard.gifts is clear for the real Worker.
- **2026-10-06:** the seven 2026-10-02 research/brand/strategy files ingested into `docs/research/`, `docs/brand/brand-guide.md` and `docs/strategy/domain-tracking-seo.md` (see `index.md`). The SEO plan PDF itself claims "Jordan adopted this plan on 2 October 2026" and that it settles D16 (a separate uncard.gifts host) — but `decisions/0006` is still `Status: Open` and this ledger's own open-questions table above shows no partner replies. It also assumes uncard.gifts runs as a second Lovable project (W-48), where `decisions/0006` chose a Cloudflare Worker instead. Neither conflict is resolved here — see `strategy/domain-tracking-seo.md`'s Open questions. **Resolved 2026-10-07:** the Phase 3 build spec (approved 2026-10-05) supersedes both; see `decisions/0006`.
- **2026-10-20:** Oy's DM to Brian reports, via Jordan, that Phase 3 is finished and Manus/Devin are now running live tests on uncard.app. Unverified here (secondhand, via Slack DM, no direct confirmation from Jordan in a channel) — flagging rather than updating `product/live-product.md` on this alone.
