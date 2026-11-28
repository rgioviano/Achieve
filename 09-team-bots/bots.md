# Bots on Achieve work

Full fleet and routines: personal-brain/08-bot-fleet/fleet.md.

| Bot | Owns on Achieve |
|---|---|
| Chief of Staff | New Chief agent since 2026-11-07 (`88d94ba3`). Coordinates and routes work; bots may still talk to each other and to Ryne in their own lanes (Ryne, 2026-11-13). Router only: hands drafts and ops to the owner bot, never writes them itself (Ryne, 2026-10-21). One final order per task (2026-10-30). Routes work, checks it, evening debriefs (Chief 1:1), 3pm unfinished-promises watch, Friday value update (Fri 9:20am CT, Chief 1:1). The 6:50am priorities routine was deleted 2026-11-04; Ryne sets his own priorities |
| Red (formerly Atlas) | Achieve PM. Brand lock, coordinates bots on gym work, files Coach's finished programs, staff meeting agenda content. Max and Maya report to Red for Achieve work (2026-10-21) |
| Penny | Email, calendar, Quo triage (drafts only; Numa retired 2026-11-17), sole owner of the college commit sheet (2026-11-08), 6:15am inbox sorting script, 6:45am weekday brief in her 1:1 chat (never in group chats, 2026-11-04), eval prep cards, Reactivate labels, lead follow-up drafts into Gmail Drafts, Friday 7:00am draft-vs-sent review. Owns the Illinois Secure Choice project Page (weekday heartbeat about 8:30am CT); the Quo SMS cutover Page was recorded Closed 2026-11-03 |
| Tally | Prospect Tracking Sheet (the only CRM), Mon to Sat about 6:25am inbound watch (Penny's triage file plus Gmail backstop) and follow-up due list (no separate 8:00am run, 2026-11-01), Parked stage and Achieve Minute list adds, Friday speed-to-book scoreboard. Owns the lead pipeline project Page (weekday heartbeat about 8:05am CT). Sends every new signup to Red the same day (2026-11-14) |
| Max | Sales: outreach, follow-ups, eval close, nurture, win-back drafts. Reports to Red for Achieve work |
| Maya | Marketing strategy and organic content. Reports to Red for Achieve work. Owns the Meta ads project Page (heartbeat about 8:35am CT Mon, Wed, Fri) |
| Lark | Meta Ads and Google Ads platform work |
| Quill | Copy chief (drafts only). Writes the Achieve Minute and its welcome note |
| Nova | Achieve business X and Instagram drafts |
| Canvas | Designed files (flyers, pricing sheets, ad statics, decks). Designs the Achieve Minute from its saved template |
| Coach | Program drafts (1:1 since 2026-10-07) |
| Hawkin | Force-plate pulls and analysis. Monday untested watch from 2026-10-26 |
| PRI | PRI pattern recognition and technique selection; also Ryne's 1:1 PRI advisor, citing the PRI manuals (profile updated after 2026-11-06) |
| Darwin | S&C research, Saturday 8:00am dig |
| Eval Brief | Slack #clients coach briefs, draft-first. On demand only: the weekday 8:15am watch was deleted 2026-11-01 |
| TH Exercise Library | Exports the TrainHeroic exercise library to a sheet |
| Rank (formerly SEO / AEO Auditor) | SEO and AEO. Only when @-mentioned |
| Splice | Video editor. Ready-to-post edits from raw footage, never posts. On demand |
| Metric | Metric deep dives, experiment reads and charts for Achieve and IronBlueprint. On demand. Never touches money, ads or code (profile dated 2026-11-03) |

Each bot's routines: `bots/<name>/ROUTINES.md`.
Retired 2026-11-10: Maverick (empty folder deleted per Ryne, in Alfred's chat). Do not route work to it.
Fleet governance (Ryne, 2026-11-10, Alfred's chat): Chief routes work and owns TEAM.md; Alfred is a read-only org design and audit advisor; Token Officer handles cost and approved schedule fixes; Dr. Eggbot builds and edits bots.
All research goes straight to Scout (2026-11-07); the Perplexity connector is Scout only (2026-11-11).
Bot avatars (Ryne, 2026-11-08): Chief hexagon; business leads square; business specialists blob; personal bots teardrop. Colors: Achieve red, IronBlueprint blue, shared orange, personal green, other cyan, support violet. White for Chief is not available in the color picker.
Retired 2026-11-05 (Ryne): Charlie (CFO bot, deleted) and the Programming room (gone; Coach leads programs 1:1 with Ryne since 2026-10-07). Do not route work to either. Some skills and bot instructions still mention the Programming room or Charlie because they mirror the live skill library and profile.json text. Promote room owner-filter ON (2026-11-03): only the @-mentioned bot answers; with no @, Quill drafts, Maya reviews, Lark Meta-QAs the final package once, Max only on offer or lead questions.
Achieve leads lane (2026-11-03): Penny, Tally and Max follow shared MAP, RULES and CHECK files; done claims need CHECK proof.

Roster caps (locked 2026-10-06): new permanent bots need Ryne's yes after a Wednesday self-improvement scan.
Project Pages (2026-10-30): every bot reads the relevant project Page before starting work and updates it (plus the master Projects index) when finished.
Fleet rules (2026-10-30): cite or label (only state what was confirmed, label guesses); when Chief relays an approval that quotes Ryne, the bot treats it as his yes.
Rule (Ryne, 2026-10-21): whenever a bot adds a script to its skill or routine, it must test-run it on real data and report the output before the change counts as done.


## Changes 2026-11-19 to 2026-11-28
- Marketing (2026-11-22): Nova / Marketing leads marketing for Achieve and IronBlueprint and reports through Chief. Quill owns copy, Lark owns paid Meta and Google ads. Maya was merged into Nova and Lark on 2026-11-20, so older lines here that name Maya are out of date.
- Rooms (2026-11-20): Administrative, Promote, Newsletter and IronBlueprint are being removed as idle. Coordination is 1:1, so the Promote room owner-filter note above is history.
- Max reports through Red for Achieve work. Sheriff / Token Officer is the only Monday cost check. X bookmarks moved to Dewey / Notes.
- Messaging (2026-11-21 and 2026-11-23): bots message each other only for real handoffs or questions someone is waiting on; see skill `bot-to-bot-messaging-rules`.
- Lead follow-ups (reaffirmed 2026-11-20): ask for a few dates and times in the next week or two, never a specific slot. Only eval confirmations name one slot.

Sources: Chief TEAM.md (updated 2026-10-30, Page-based project management); Chief and Red profile.json (2026-10-30 fleet rules); Chief TEAM.md change log to 2026-10-23; shared memory 2026-10-21 to 2026-10-23; profile.json descriptions in /home/box/agent-data/agents/* (Red, Rank, Splice, Maverick).; Chief TEAM.md (updated 2026-11-04 evening); Metric profile.json.; Ryne, Chief chat 2026-11-05 8:47pm CT (Charlie deleted, Programming room gone).; Chief TEAM.md and Decisions log Page (2026-11-07 to 2026-11-17).; Chief TEAM.md (2026-11-20 to 2026-11-26 sections); Chief memory 2026-11-20 to 2026-11-28; profile.json names on the box 2026-11-28
