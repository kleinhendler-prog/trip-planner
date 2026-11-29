# Tour-guide skill upgrade, using Trip Builder's ideas — design

**Date:** 2026-11-29
**Status:** draft, awaiting Eyal's approval
**Effect on Trip Builder:** development pauses. The app stays deployed and untouched, so it can be
revisited one day. Nothing is deleted or shut down.

---

## Why

Eyal plans trips for his own family only. Nothing has gone wrong with either tool; the question was
which route gives the best plans, and whether a whole web app is needed for personal use.

A side-by-side reading of the two (2026-11-29) found:

| | Trip Builder app | tour-guide skill |
|---|---|---|
| How a plan is made | One AI call, from memory, no web access | Live web research, step by step |
| Opening hours, closures | Asked for, never checked | Every place verified on a fetched page, with a receipt (ledger) |
| Weather | Invented ("specific forecast" within 2 weeks, with no data) | Real forecast fetched first |
| Quality checks | 13 checks on the plan's shape (fields present, no overlaps) | Script that also catches "closed that weekday", arriving after closing, impossible travel legs |
| Community tips | None | Public forums + Eyal's own Facebook groups |
| Wired but unused | Weather, transit, Google Places, 55 curated sources (none feed generation) | — |
| Leftover limits | Exactly 5 activities/day, 10-word descriptions (from the old timeout) | Pace and attraction cap from the profile |
| Personalisation | ~35-category profile form | Hand-written family profile, more specific in practice |
| Delivery | Web page, saved trips, phone-friendly, family logins (in progress) | Word document, interactive map, calendar file |

**Decision (Eyal, 2026-11-29):** the tour-guide skill becomes the trip-planning tool. The app's ideas
that the skill lacks get ported into it. The app stays as it is.

## Goals

1. Better plans, by porting the app's ideas the skill doesn't have yet (list below).
2. A phone-friendly view of each finished trip, replacing the app's main remaining advantage.
3. A skill that gets better after every trip (a post-trip debrief that updates the profile).
4. A proper home for the skill: one master copy, change history, and a clean way to update the
   claude.ai copy.

## Non-goals

- No changes to Trip Builder's code, hosting or database. The `feat/family-google-signin` branch
  stays paused at 6 of 9 tasks, unmerged.
- `family-outing-planner` (Israel day outings with the kids) stays a separate skill; not merged.
- No budget estimates or cost totals (the profile says: no budget ceiling, choose on quality).
- No affiliate or constructed booking links.
- No new paid services, API keys or accounts.
- The skill is not published or shared publicly.

## Anti-goals (would make this a failure even if it "works")

- **Weakening the cardinal rule.** Every new feature (lodging, nearby finds, stories) obeys the
  existing rule: nothing enters the plan unless verified on a page fetched this session; otherwise
  it is replaced or flagged `⚠️ UNVERIFIED`.
- **More questions per trip.** New profile fields are asked once and stored, never re-asked each trip.
- **Padded days.** The profile's 1–3 attraction cap and relaxed pace stay in force; nearby finds and
  stories don't count as attractions and must not be used to fill a day.
- **A bloated SKILL.md.** New logic lives in reference files; SKILL.md gains a few lines per feature.

## Constraints

- **Where it runs:** **Claude Code on Eyal's Mac** is the home. Eyal's answer: "where it has the
  best capabilities", and only Claude Code has all of them together: the filesystem, the skill's
  Python scripts, web search/fetch, Claude in Chrome for his Facebook groups, and a tool for
  publishing a private web page (an "Artifact" tool, present in Claude Code desktop sessions). Cowork
  and claude.ai are not design targets; the skill may still load there, with reduced features.
- **Where trips are saved (Eyal, 2026-11-29):** one folder per trip under
  `~/Library/CloudStorage/OneDrive-Personal/Claude Cowork/Trips/<YYYY-MM destination>/`: Word plan,
  `itinerary.json`, verification ledger, maps, `trip.html`, `.ics`. Backed up, readable on his phone
  through the OneDrive app, and never inside a code project (this keeps trip files with names and
  dates out of public repos). Eyal approved this as a standing exception to his "write only inside
  the project folder" rule, for this skill's trip output only.
- **Where the master copy lives:** today the only copy arrives by claude.ai sync (into
  `~/.claude/remote/plugins/…/tour-guide` and `~/.claude/skills/synced/…/tour-guide`, identical).
  Edits there get overwritten by the next sync. Following Eyal's global convention and the
  `code-cartoon-studio` precedent, the master moves to
  `~/Library/CloudStorage/OneDrive-Personal/Claude Cowork/Skills/tour-guide/`, with git history
  pushed to a new **private** GitHub repo, and a `.skill` package (built without the `.git` folder)
  for uploading to claude.ai.
- **Uploading to claude.ai is Eyal's step**, done in his account settings. Until he uploads, Claude
  Code sees two `tour-guide` skills (old synced, new linked); the upload resolves it.
- **The profile lives inside the skill.** The skill tells Claude to keep a live profile at
  `~/.claude/tour-guide-profile.md`, but that file has never existed; the real preferences and the
  Sep 2026 trip lessons were written into `references/profile-template.md` instead. With the master
  copy in OneDrive (linked live into Claude Code, backed up, in a private git repo), the old reason
  for keeping the profile outside the skill (reinstalls wiping it) is gone. So that file becomes
  **the** profile (renamed, e.g. `references/traveler-profile.md`), every mention of the external
  path is removed, and the debrief writes there. Assumption: no newer profile exists on Eyal's
  other computer.
- **Trip Builder's repo is public:** this document deliberately contains no personal details. The
  skill and its profile hold those, privately.
- Unchanged rules: reply in the language of the request (Hebrew in → Hebrew out); never apply kosher
  considerations.

## Approaches considered

- **A — the skill becomes the one tool, improved with the app's ideas. Chosen**, with Eyal's
  amendment that the app stays deployed rather than retired. Reason: plan quality comes from live
  verification, which the skill already does and the app can't; for personal use the app's
  remaining strengths (saved trips, phone view) have cheap substitutes.
- **B — skill plans, app stores and displays.** Rejected: keeps a website, database and logins to
  maintain, for a viewer that A provides almost free.
- **C — upgrade the app to research and verify live.** Rejected: the most work. Verifying ~25 places
  doesn't fit the app's 5-minute function limit, so it needs a background-job redesign; it rebuilds
  the skill inside a website for an audience of one family.

## What gets built

### 0. The skill's new home (no behaviour change)

- Copy the synced `tour-guide` folder into the OneDrive Skills folder.
- `git init`, first commit = the skill exactly as synced (the baseline to diff against), push to a
  new private GitHub repo.
- Link it with `link-skills.command`; add it to the Skills `README.md` list of skills made with Claude.
- Turn the filled-in template into the live profile (see Constraints) and point the skill at it.
- Create the OneDrive `Trips/` folder and make it the skill's default save location; update the
  skill's environment section to name Claude Code as its home.

### 1. Where to stay — new

*From the app's hotel recommendations and its "propose 2–3 overnight bases" logic for regions.*

When the trip's base isn't fixed yet, recommend 1–2 areas to stay (why, trade-offs: drive times to
the plan's clusters, parking, quiet/kid-friendliness) and 2–3 verified places per area (name, type —
hotel, apartment, farm stay —, why it fits the profile, location). For regional or multi-base trips,
propose the bases, nights per base and drive times between them. Verify existence, location and
family suitability; **don't** claim availability or prices for the dates (they change by the minute):
mark them "check availability for your dates". Links only if copied from a fetched page. When the
base is already booked, this step is skipped.

### 2. Mixed trips — new

*From the app's multi-segment trip builder.*

A trip can be several segments, each with its own mode — e.g. 3 nights in a city (walking), a
4-day road trip, then 3 nights at a regional base. Detect this from the request, confirm the segment
list in one line, plan each segment with its mode's existing logic, number days continuously, and
treat changeover days (check-out → drive → check-in) as light travel days. The JSON plan, map,
calendar export and validator all understand segments.

### 3. Must-see vs. nice-to-have — new

*From the app's 1–5 priority on every activity.*

Each stop is tagged **anchor** (the reason for the day) or **optional** (drop it if the day runs
long, it rains, or the kids are done). Shown in every deliverable; the validator warns on a day with
no anchor.

### 4. Nearby finds — new

*From the app's "local finds" (2–3 hidden gems near each day's activities).*

Per day or cluster, 1–3 small "while you're here" finds that fit the profile — a bakery, a food
market, a toy or design shop, a viewpoint, a pretty street. Verified like restaurants. Don't count
against the attraction cap; never used to pad a day.

### 5. A story for the day's anchor sight — new

*From the app's tour-guide narration on top sights, in the spirit of the `landmark-tour-guide` skill.*

For each day's anchor attraction (at most 1–2 per day), a short story to tell on the way — 3–5
sentences pitched at the children's current ages: a legend, how it was built, a surprising fact.
Facts must come from pages fetched this session; legends are labelled as legends; nothing invented.
Can be switched off in the profile.

### 6. A richer profile — extended

*From the app's ~35-category profile.* Add only what fits this family, asked once and stored:

- **Day rhythm:** usual start time, downtime/rest needs, dinner time, bedtime (the app's
  "chronotype").
- **Lodging preferences:** hotel vs. apartment, must-haves (pool, separate kids' room, parking,
  kitchen).
- **Lessons from past trips:** best and worst trips, and why.
- **Bucket list:** places or experiences to fit in when a trip allows.
- **Food:** how adventurous each person is; picky-eater notes for the kids.
- **Trusted sources per destination:** the app's curated-sources idea, merged into the existing
  "Community sources" table (source, what it's good for, how much to trust it).

App categories that don't fit (nightlife, sports, wellness, etc.) are left out unless Eyal asks.

### 7. Phone page — new

*Replaces the app's trip page.*

After the final audit, build one phone-friendly page from the validated `itinerary.json` (so it can
never drift from the checked plan): day by day — times, verified hours, booking flags,
anchor/optional, parking, restaurant picks, nearby finds, the story, and a per-day "open in Google
Maps" directions link; trip-level pre-book checklist and weather read at the top.

- **Always** save a self-contained `trip.html` in the trip's folder. It can be sent to anyone
  (WhatsApp, AirDrop) and reads without mobile data, except for any map background.
- **Also**, when a page-publishing tool is available: publish the same page as a **private** page
  and give Eyal the link (he decides whether to share it).
- Navigation relies on the per-day "open in Google Maps" links, which keep working abroad with
  Google Maps' offline maps; whether the page also embeds the interactive map is the builder's call.

The Word document stays the primary planning document (Eyal's stated preference in the profile);
the page is the "on the trip" view.

### 8. Post-trip debrief — new mode

*From the app's trip "reflect" page (what did you love, what disappointed, what to remember, tips).*

Triggered by e.g. "debrief", "we're back from …", "סיכום טיול". Finds the trip in the `Trips/`
folder and lists its stops — from `itinerary.json` when there is one, otherwise from the trip's Word
plan, otherwise by asking (trips planned before this upgrade, such as Sep 2026's Black Forest trip,
have only Word files). Then asks a few quick questions (multiple choice where possible): highlights, what to skip next time, surprises,
tips worth keeping. Turns the answers into dated, durable lessons in the profile ("Confirmed strong:
…", "Avoid: …"), shows Eyal the proposed profile changes, and saves them only on his approval.

### Checked and deliberately not ported

- **Booking-urgency labels:** the skill already has a priority-ranked pre-book checklist with
  deadlines. One small addition: base deadlines on local booking norms (some cities' popular
  restaurants need a week or more).
- **Rainy-day alternatives:** already covered by the skill's per-day plan-B.
- **Weather and QA checks:** the skill's are stronger.
- **Budget totals, affiliate links:** excluded (see non-goals).

## How it gets verified

- The validator still passes on the skill's example plan; each new check (segments, anchor per day,
  new fields) is exercised with a small sample plan, including one built to fail.
- The map, calendar and phone-page scripts run cleanly on a sample mixed-segment plan.
- **A practice trip, end to end, right after building** (Eyal's choice): a realistic mixed trip
  (e.g. a city stay plus a road trip) with no lodging booked, so every new feature is exercised.
  Every new item has a ledger receipt; files land in the `Trips/` folder; Eyal judges the result.
- **The debrief, tried on the Sep 2026 Black Forest trip** (Word files only), with Eyal answering
  the questions and approving the profile changes.
- Optional, Eyal's choice: run the same trip through Trip Builder for a side-by-side comparison
  (costs one generation on the app).
- The `.skill` package builds without the `.git` folder; after Eyal uploads it, the synced copy
  matches the master.

## Rollout

1. New home + baseline commit (no behaviour change).
2. Features, each committed separately, in order of value: phone page → where to stay → mixed trips
   → anchor/optional tags + nearby finds → stories → profile fields → debrief.
3. Build the `.skill` package; Eyal uploads it to claude.ai, replacing the old tour-guide.
4. Trip Builder memory: a DECISIONS.md entry (planning moved to the skill; app paused, not retired;
   family sign-in paused at 6/9) and a CLAUDE.md status update.

## Calls made during review (Claude's, Eyal can overrule)

- Optional ("nice-to-have") stops **count** toward the 1–3 attractions-per-day cap, so tagging
  can't be used to pad a day.
- The phone page is always saved as a file, and additionally published when possible (above).
- The debrief works for older trips from their Word plan or by asking (above).

## Left to the builder

Exact wording of reference files, JSON field names, script structure, page styling (plain and
readable on a phone; reuse the existing map script's look where sensible), and whether the phone
page embeds the map or links to it.

**Watch out:** the skill's trigger description is already ~1,019 characters, close to the limit
for claude.ai uploads (believed to be 1,024). Adding debrief trigger words means shortening it.
