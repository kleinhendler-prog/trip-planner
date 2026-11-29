# Tour-guide Skill Upgrade Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give the tour-guide skill a permanent home and port Trip Builder's best ideas into it: phone page, where to stay, mixed trips, must-see tags, nearby finds, stories, a richer profile and a post-trip debrief.

**Architecture:** The skill is a `SKILL.md` plus reference markdown files plus small stdlib Python scripts that all read one `itinerary.json` contract. Every feature extends that contract with optional fields, teaches the validator to check them, teaches the renderers (map, new phone page) to show them, and adds the writing/verification rules to a reference file. Old itineraries without the new fields must keep working.

**Tech Stack:** Markdown, Python 3 standard library only (tests use `unittest`), Leaflet/OSM HTML (existing map), git + private GitHub repo.

**Spec:** `docs/superpowers/specs/2026-11-29-tour-guide-skill-upgrade-design.md` (in the trip-planner repo). Read it before starting.

## Global Constraints

- `SKILL` below means `"$HOME/Library/CloudStorage/OneDrive-Personal/Claude Cowork/Skills/tour-guide"` (quote it: the path has spaces). All skill work happens there.
- Never edit the claude.ai-synced copies: `~/.claude/skills/synced/…/tour-guide` and `~/.claude/remote/plugins/…/tour-guide`. They are the copy source in Task 1 only.
- New scripts and all tests use the Python standard library only. No `pip install`, nothing heavy inside the skill folder. (Existing `make_overview_map.py` keeps its matplotlib dependency.)
- Cardinal rule unchanged: every new item type (lodging option, nearby find, story) is verified on a page fetched this session and logged in `verification-ledger.md`, or flagged `⚠️ UNVERIFIED`.
- Reply language follows the request (Hebrew in → Hebrew out). Never apply kosher considerations. Never put personal identifiers in community-tip sources.
- `SKILL.md` frontmatter `description` stays ≤ 1024 characters (claude.ai upload limit).
- The 1–3 attractions-per-day cap counts optional stops too.
- Trip output folder: `~/Library/CloudStorage/OneDrive-Personal/Claude Cowork/Trips/<YYYY-MM destination>/`. Scripts keep defaulting their output beside the input `itinerary.json`.
- Never claim lodging availability or price for the dates. Every lodging option shows: "Check availability and price for your dates".
- Commit after every task in the skill repo and push to the private GitHub repo `kleinhendler-prog/tour-guide`. Conventional Commit messages, ending with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- The trip-planner repo is public: nothing committed there may contain personal details (family members' names, kids' ages, itineraries or booking details of real trips).
- Test command (run from `SKILL`): `python3 -m unittest discover -s tests -v`. Every task ends with the full suite green.

## Review Focus

1. **Web-sourced text with HTML characters** (`<`, `&`, quotes) in names, tips or stories must render as text in the phone page and map, never as markup. Test: Task 3 `test_escapes_html_in_names`.
2. **Hebrew trips** must render right-to-left with Latin names intact. Test: Task 3 `test_hebrew_page_is_rtl`.
3. **Itineraries written before the upgrade** (no segments, priority, lodging, finds or stories) must stay DELIVERABLE and render. Test: Task 1's `test_baseline_fixture_is_deliverable`, plus Task 7 `test_pre_upgrade_fixture_renders_everywhere`.
4. **Lodging options or nearby finds without coordinates** must not crash the map; they're listed on the page and skipped on the map. Test: Task 4 `test_lodging_without_coords_does_not_crash_map`.
5. **Changeover days** belong to the segment being entered (where the family sleeps that night), including its travel mode. Test: Task 5 `test_changeover_day_uses_entering_segment_mode`.

---

### Task 1: New home, baseline and test harness

**Files:**
- Create: `SKILL/` (copied from the synced folder), `SKILL/.gitignore`, `SKILL/tests/helpers.py`, `SKILL/tests/fixtures/base_trip.json`, `SKILL/tests/test_validator.py`, `SKILL/tests/test_skill_meta.py`
- Modify: `"$HOME/Library/CloudStorage/OneDrive-Personal/Claude Cowork/Skills/README.md"` (not in git)

**Interfaces:**
- Produces (in `tests/helpers.py`): `SKILL_DIR: Path`, `FIXTURES: Path`, `load_fixture(name: str) -> dict` (fresh deep copy each call), `run_script(script: str, itin: dict, *args: str) -> tuple[int, str, Path]` (writes `itin` as `itinerary.json` in a new temp dir, runs `python3 scripts/<script> <that path> *args`, returns exit code, combined stdout+stderr, the temp dir), `run_validator(itin: dict, *args: str) -> tuple[int, str]`. Also puts `SKILL_DIR/scripts` on `sys.path`.
- Produces `tests/fixtures/base_trip.json`: a 2-day Lisbon walking trip, `language: "en"`, days dated `2027-05-04` (Tuesday) and `2027-05-05` (Wednesday), 3 stops per day (2 attraction-category + 1 food), one dining option per day, every stop and dining option with `hours`, matching `hours_structured`, `verified: true`, lat/lon, and each day with `plan_b`. No fields introduced by this plan.

- [ ] **Step 1: Copy the skill and check the copy**

```bash
SRC="$HOME/.claude/skills/synced/71c55c04-ef71-47c5-a17a-6f393b71fa7c_cde01416-d5c8-4e1d-8010-a43c1eae57a6/tour-guide"
SKILL="$HOME/Library/CloudStorage/OneDrive-Personal/Claude Cowork/Skills/tour-guide"
test ! -e "$SKILL" && cp -R "$SRC" "$SKILL" && diff -rq "$SRC" "$SKILL" && echo COPIED
```
Expected: `COPIED`. If `SKILL` already exists, stop and ask Eyal.

- [ ] **Step 2: Baseline commit and private repo**

`.gitignore`: `__pycache__/`, `.DS_Store`, `*.skill`. Then `git init`, commit everything as `chore: baseline tour-guide skill as synced from claude.ai`. Check `gh repo view kleinhendler-prog/tour-guide` fails (no such repo; if it exists, stop and ask), then `gh repo create kleinhendler-prog/tour-guide --private --source . --push`.
Expected: `gh repo view kleinhendler-prog/tour-guide --json visibility` → `"PRIVATE"`.

- [ ] **Step 3: Link and list it**

Run `"$HOME/Library/CloudStorage/OneDrive-Personal/Claude Cowork/Skills/link-skills.command"`. Expected: `readlink ~/.claude/skills/tour-guide` prints `SKILL`. In the Skills `README.md`, change "Made with Claude for me (5)" to "(6)" and add `tour-guide`; add one line under "Other files": `tour-guide/` has git history pushed to the private repo `kleinhendler-prog/tour-guide`; package with `zip -r tour-guide.skill tour-guide -x '*/.git/*' '*/tests/*' '*/__pycache__/*' '*.DS_Store'`.

- [ ] **Step 4: Write the harness and failing-first tests**

`tests/test_validator.py`:
```python
def test_baseline_fixture_is_deliverable(self):
    code, out = run_validator(load_fixture("base_trip.json"))
    self.assertEqual(code, 0, out)
    self.assertIn("DELIVERABLE", out)

def test_stop_on_closed_weekday_fails(self):
    itin = load_fixture("base_trip.json")
    itin["days"][0]["stops"][0]["hours_structured"]["tue"] = None
    code, out = run_validator(itin)
    self.assertEqual(code, 1, out)

def test_closed_dining_option_fails(self):
    itin = load_fixture("base_trip.json")
    itin["days"][0]["dining_options"][0]["hours_structured"]["tue"] = None
    code, out = run_validator(itin)
    self.assertEqual(code, 1)
    self.assertIn("CLOSED on tue", out)
```
`tests/test_skill_meta.py` parses the YAML frontmatter of `SKILL.md` with plain string handling (no yaml library):
```python
def test_name_is_tour_guide(self): self.assertEqual(meta["name"], "tour-guide")
def test_description_fits_claude_ai_limit(self): self.assertLessEqual(len(meta["description"]), 1024)
```

- [ ] **Step 5: Run the suite**

Run: `cd "$SKILL" && python3 -m unittest discover -s tests -v`
Expected: all PASS (these pin today's behaviour). If the fixture fails validation, fix the fixture, not the validator.

- [ ] **Step 6: Commit and push**

`git add -A && git commit -m "test: pin validator behaviour and skill metadata before the upgrade" && git push`

---

### Task 2: Profile and trip-folder locations

**Files:**
- Rename: `references/profile-template.md` → `references/traveler-profile.md`
- Modify: `SKILL.md` (Environment, Step 0, Step 6, Files list), any reference file naming the old paths
- Create: `"$HOME/Library/CloudStorage/OneDrive-Personal/Claude Cowork/Trips/"` (empty folder, not in git)
- Test: `tests/test_skill_meta.py`

**Interfaces:**
- Produces: the live profile path `references/traveler-profile.md` (Tasks 8–9 write to it) and the trip-folder rule (Tasks 3, 9, 10 rely on it).

- [ ] **Step 1: Write failing tests**

```python
def test_no_reference_to_external_profile(self):
    for f in [SKILL_DIR / "SKILL.md", *(SKILL_DIR / "references").glob("*.md")]:
        self.assertNotIn("tour-guide-profile.md", f.read_text(encoding="utf-8"), f.name)

def test_profile_file_exists(self):
    self.assertTrue((SKILL_DIR / "references" / "traveler-profile.md").exists())

def test_skill_names_trips_folder(self):
    self.assertIn("Claude Cowork/Trips/", (SKILL_DIR / "SKILL.md").read_text(encoding="utf-8"))
```

- [ ] **Step 2: Run, confirm the three fail**

- [ ] **Step 3: Make the changes**

`git mv` the profile. Rewrite the profile's opening "template" paragraph: this file **is** the live profile, read at Step 0 of every trip; edit it in place (one-off trip overrides are not written). SKILL.md:
- Environment: Claude Code on Eyal's Mac is the home (filesystem, scripts, web, Claude in Chrome, private page publishing); Cowork/claude.ai may load the skill with reduced features.
- Step 0: read `references/traveler-profile.md`; drop the "create it from the template" branch.
- New rule before Step 6: create the trip folder `~/Library/CloudStorage/OneDrive-Personal/Claude Cowork/Trips/<YYYY-MM destination>/` (destination in the request's language; replace `/` and `:` with `-`), write `itinerary.json` and the ledger there, and run every script on that file so all outputs land beside it. Never save trip files inside a code project.
- Files list: show `traveler-profile.md`.

Then `mkdir -p` the Trips folder.

- [ ] **Step 4: Run the suite** — Expected: all PASS.

- [ ] **Step 5: Commit and push** — `refactor: make the profile live inside the skill and save trips to OneDrive`

---

### Task 3: Shared helpers and the phone page

**Files:**
- Create: `scripts/itinerary_common.py`, `scripts/make_trip_page.py`, `tests/test_trip_page.py`, `tests/test_map.py`
- Modify: `scripts/make_map.py` (import moved helpers), `references/output-template.md` (new optional fields, deliverables), `SKILL.md` (Step 6, Step 7, Files list)

**Interfaces:**
- Produces in `scripts/itinerary_common.py` (moved verbatim from `make_map.py`; `make_map.py` imports them): `esc(x) -> str`, `gmaps_point_link(stop: dict) -> str`, `gmaps_day_dir_link(stops: list[dict], travelmode: str) -> str | None`, `travel_mode_for(itin: dict) -> str`.
- Produces in `scripts/make_trip_page.py`: `build_trip_page(itin: dict) -> str` (complete HTML document) and CLI `python3 scripts/make_trip_page.py itinerary.json [--out PATH]`, default `trip.html` beside the input; prints the output path.
- New optional top-level fields in the contract: `weather_note: str`, `prebook: [{"item": str, "deadline": str, "day": int | null}]`.

- [ ] **Step 1: Write failing tests**

`tests/test_map.py`:
```python
def test_map_builds_with_day_directions_link(self):
    code, out, tmp = run_script("make_map.py", load_fixture("base_trip.json"))
    self.assertEqual(code, 0, out)
    self.assertIn("google.com/maps/dir/", (tmp / "route_map.html").read_text(encoding="utf-8"))
```
`tests/test_trip_page.py` (import `build_trip_page`):
```python
def test_page_lists_every_stop_in_order(self): ...        # each stop name appears; index order matches day order
def test_page_is_self_contained(self):
    html = build_trip_page(load_fixture("base_trip.json"))
    self.assertNotRegex(html, r"<script[^>]+src=")
    self.assertNotRegex(html, r"<link[^>]+href=")
    self.assertIn('name="viewport"', html)
def test_page_has_day_directions_link(self): ...          # "google.com/maps/dir/" present
def test_unverified_stop_is_flagged(self): ...            # verified=False, reason "site down" → "UNVERIFIED" and "site down" in html
def test_escapes_html_in_names(self):
    itin = load_fixture("base_trip.json"); itin["days"][0]["stops"][0]["name"] = "<script>alert(1)</script>"
    html = build_trip_page(itin)
    self.assertNotIn("<script>alert(1)</script>", html); self.assertIn("&lt;script&gt;", html)
def test_hebrew_page_is_rtl(self):
    itin = load_fixture("base_trip.json"); itin["language"] = "he"
    self.assertIn('dir="rtl"', build_trip_page(itin))
def test_weather_and_prebook_shown_when_present(self): ...  # both strings appear; absent fields → no empty headings
def test_cli_writes_trip_html_beside_input(self): ...     # run_script("make_trip_page.py", ...) → tmp/"trip.html" exists
```

- [ ] **Step 2: Run, confirm the new tests fail** (map test may already pass — fine).

- [ ] **Step 3: Move the helpers, then write `make_trip_page.py`**

Page contents, top to bottom: title, region, `weather_note`, `prebook` checklist; then per day: title + date, each stop in order (arrival, name, verified hours, booking, `why`/`tip`, `⚠️ UNVERIFIED — <reason>` when `verified` is false, parking block when present), dining options, `plan_b`, and the day's Google Maps directions link (from `gmaps_day_dir_link`). Inline CSS only, readable at 375 px wide, no JavaScript needed. Escape every value with `esc`. `lang`/`dir` from `language` (`he` → `rtl`).

- [ ] **Step 4: Update the skill text**

`output-template.md`: document `weather_note` and `prebook`; add `trip.html` to deliverables. `parking-and-dining.md` booking guidance gains one line: pre-book deadlines follow local booking norms (popular restaurants in some cities need a week or more), not a generic "a day or two". SKILL.md Step 6: after the Word document and maps, run `make_trip_page.py`; then, if an Artifact/page-publishing tool is available in the session, publish `trip.html` as a **private** page and give Eyal the link (he decides whether to share). Word stays the primary planning document; the page is the on-the-trip view. Step 7 audit: add "trip.html generated from the final validated itinerary.json".

- [ ] **Step 5: Run the suite** — Expected: all PASS.

- [ ] **Step 6: Commit and push** — `feat: add a self-contained phone page for each trip`

---

### Task 4: Where to stay

**Files:**
- Create: `references/lodging.md`, `tests/test_lodging.py`
- Modify: `scripts/validate_itinerary.py`, `scripts/make_map.py`, `scripts/make_trip_page.py`, `references/output-template.md`, `SKILL.md` (Step 1 table, new step pointer)

**Interfaces:**
- Consumes: `build_trip_page`, `esc`, helpers from Task 3.
- Produces contract fields: top-level `lodging: [{"segment": str | null, "area": str, "why": str, "nights": int | null, "drive_note": str, "options": [{"name": str, "type": "hotel"|"apartment"|"farm_stay"|"guesthouse"|"other", "lat": float, "lon": float, "address": str, "why": str, "url": str, "verified": bool, "unverified_reason": str}]}]`; per-day optional `base: str`.
- Produces in validator: `check_lodging(itin: dict, rep: Report) -> None`, called from `main()`.

- [ ] **Step 1: Write failing tests**

```python
def test_area_with_one_option_warns(self):      # message contains "1 option(s) — offer 2–3"
def test_area_with_four_options_warns(self):    # "4 option(s) — offer 2–3"
def test_option_without_name_fails(self):       # exit 1, "lodging option with no name"
def test_unverified_option_warns(self):         # "lodging '<name>': UNVERIFIED"
def test_page_has_where_to_stay_with_availability_line(self):
    # "Where to stay" heading (or Hebrew equivalent when language he) and
    # "Check availability and price for your dates" once per option
def test_map_has_lodging_layer(self):           # route_map.html contains the lodging overlay label
def test_lodging_without_coords_does_not_crash_map(self):  # exit 0; option still listed on the page
def test_no_lodging_field_is_fine(self):        # base fixture: no lodging messages at all
```

- [ ] **Step 2: Run, confirm they fail**

- [ ] **Step 3: Implement**

Validator `check_lodging` with exactly the messages above. Map: a toggleable lodging layer built like the dining layer, skipping options without lat/lon. Page: "Where to stay" section after the weather/prebook block: per area — area, nights, why, drive note, then each option (name, type, why, link only if `url` present, the availability line, UNVERIFIED flag).

- [ ] **Step 4: Write `references/lodging.md` and wire it into SKILL.md**

Rules (from the spec): run only when the base isn't fixed; recommend 1–2 areas with trade-offs (drive times to the plan's clusters, parking, quiet/kid-friendliness) and 2–3 verified options per area; for regional or multi-base trips propose bases, nights and drive times between them; verify existence, location and family suitability; never claim availability or price; `url` only if copied from a fetched page; use the profile's lodging preferences when present; log every option in the ledger. SKILL.md Step 1 table: "base location or hotel — if not fixed, run Where to stay (`references/lodging.md`) before building days". Update the Files list.

- [ ] **Step 5: Run the suite** — Expected: all PASS.

- [ ] **Step 6: Commit and push** — `feat: recommend verified places to stay when the base isn't booked`

---

### Task 5: Mixed trips (segments)

**Files:**
- Create: `tests/fixtures/mixed_trip.json`, `tests/test_segments.py`
- Modify: `scripts/itinerary_common.py`, `scripts/validate_itinerary.py`, `scripts/make_map.py`, `scripts/make_ics.py`, `scripts/make_trip_page.py`, `references/route-logic.md` (§7), `references/output-template.md`, `SKILL.md` (Step 1 mode detection)

**Interfaces:**
- Produces contract fields: top-level `segments: [{"id": str, "label": str, "mode": "walking_tour"|"multi_day"|"road_trip", "travel_mode": "walking"|"driving"|"transit"|"bicycling"}]`; top-level `mode: "mixed"` when segments exist; per-day `segment: str` (an id) and `changeover: bool`. A changeover day belongs to the segment being entered.
- Produces in `itinerary_common.py`: `segment_for_day(itin: dict, day: dict) -> dict | None`, `travel_mode_for_day(itin: dict, day: dict) -> str` (segment's `travel_mode`, else `travel_mode_for(itin)`). Validator `check_day`, map day-directions links and the page switch to `travel_mode_for_day`.
- Produces in validator: `check_segments(itin: dict, rep: Report, max_attr: int) -> None`.
- Fixture `mixed_trip.json`: 4 days — segment `s1` "Lisbon" walking (days 1–2), segment `s2` "Alentejo road trip" driving (days 3–4), day 3 `changeover: true` with 1 attraction and parking on a stop; DELIVERABLE.

- [ ] **Step 1: Write failing tests**

```python
def test_mixed_fixture_is_deliverable(self):            # exit 0
def test_unknown_segment_fails(self):                   # "unknown segment"
def test_gap_in_day_numbers_fails(self):                # "day numbers must run 1..N without gaps"
def test_non_contiguous_segment_fails(self):            # days s1,s2,s1,s2 → "segment 's1' days are not contiguous"
def test_segment_without_days_warns(self):              # "segment 's3' has no days"
def test_busy_changeover_day_warns(self):               # 2 attractions on day 3 → "changeover day has 2 attractions — keep it to 1"
def test_changeover_day_uses_entering_segment_mode(self):
    itin = load_fixture("mixed_trip.json")
    self.assertEqual(travel_mode_for_day(itin, itin["days"][2]), "driving")
def test_parking_warning_only_on_driving_days(self):     # remove parking from day 1 → no parking warning; from day 4 → warning
def test_page_and_map_label_segments(self):              # both outputs contain "Lisbon" and "Alentejo road trip" as section/legend labels
def test_ics_still_builds_for_mixed_trip(self):          # make_ics.py exit 0; trip.ics contains the segment label in day 3's events
```

- [ ] **Step 2: Run, confirm they fail**

- [ ] **Step 3: Implement** the helpers, `check_segments` with exactly the messages above (all checks skipped when `segments` is absent), segment labels on page/map/ics, per-day travel mode everywhere it was trip-level.

- [ ] **Step 4: Update the skill text**

`route-logic.md` §7 "Mixed trips": detect from the request, confirm the segment list in one line, plan each segment with its own mode's logic, number days continuously, changeover days are light (check-out → drive → check-in, at most 1 attraction), lodging per segment via `lodging.md`. SKILL.md Step 1 mode detection gains "mixed".

- [ ] **Step 5: Run the suite** — Expected: all PASS, including Task 1's baseline tests.

- [ ] **Step 6: Commit and push** — `feat: plan trips that mix city stays, road trips and regions`

---

### Task 6: Must-see tags and nearby finds

**Files:**
- Create: `tests/test_priority_and_finds.py`
- Modify: `scripts/validate_itinerary.py`, `scripts/make_map.py`, `scripts/make_trip_page.py`, `references/route-logic.md`, `references/parking-and-dining.md`, `references/output-template.md`, `SKILL.md` (Step 4)

**Interfaces:**
- Produces contract fields: per-stop `priority: "anchor" | "optional"`; per-day `nearby_finds: [{"name", "lat", "lon", "address", "type": "bakery"|"market"|"shop"|"viewpoint"|"street"|"other", "why", "hours", "hours_structured", "verified", "unverified_reason"}]`.
- Produces in validator: `check_recommendation(item: dict, kind: str, label_day: str, weekday: str | None, date_s: str | None, rep: Report) -> None` — the existing dining-option checks extracted unchanged in meaning (name, hours, verified, closed-that-weekday, coordinates), with `kind` in the messages; used for `dining_options` (kind `"dining"`) and `nearby_finds` (kind `"nearby find"`). The `"CLOSED on <weekday>"` wording is kept.

- [ ] **Step 1: Write failing tests**

```python
def test_day_without_anchor_warns(self):                 # "no anchor stop"
def test_attraction_without_priority_warns(self):        # "attraction stop has no priority"
def test_optional_attractions_count_toward_cap(self):
    # day with 4 attraction stops, 2 of them "optional", cap 3 → exit 1
def test_closed_nearby_find_fails(self):                 # "CLOSED on tue"
def test_more_than_three_finds_warns(self):              # "4 nearby finds — keep it to 1–3"
def test_finds_do_not_count_as_attractions(self):        # 3 attractions + 3 finds → no cap failure
def test_page_shows_anchor_badges_and_finds(self):
def test_map_has_nearby_finds_layer(self):
```
Task 1's `test_closed_dining_option_fails` must still pass after the extraction.

- [ ] **Step 2: Run, confirm they fail**

- [ ] **Step 3: Implement** the extraction, the new checks with exactly those messages, a finds layer on the map (like dining), anchor/optional badges and a "Nearby finds" list per day on the page.

- [ ] **Step 4: Update the skill text**

`route-logic.md`: every stop is tagged anchor (the reason for the day) or optional (drop first if the day runs long, it rains, or the kids are done); optional stops still count toward the cap. `parking-and-dining.md`: new "Nearby finds" section — 1–3 per day that fit the profile, verified like restaurants, logged in the ledger, never used to pad a day.

- [ ] **Step 5: Run the suite** — Expected: all PASS.

- [ ] **Step 6: Commit and push** — `feat: tag must-see stops and add verified nearby finds`

---

### Task 7: A story for the day's anchor sight

**Files:**
- Create: `references/stories.md`, `tests/test_stories.py`
- Modify: `scripts/validate_itinerary.py`, `scripts/make_trip_page.py`, `references/output-template.md`, `references/verification-checklist.md` (ledger rows for story sources), `SKILL.md` (Step 4)

**Interfaces:**
- Consumes: `priority` from Task 6.
- Produces contract field: per-stop `story: {"text": str, "is_legend": bool, "sources": [str]}`.

- [ ] **Step 1: Write failing tests**

```python
def test_story_without_sources_fails(self):              # exit 1, "story has no sources"
def test_story_on_optional_stop_warns(self):             # "story on a non-anchor stop"
def test_three_stories_in_a_day_warns(self):             # "3 stories — keep it to 1–2"
def test_long_story_warns(self):                         # 6 sentences (count of . ! ? terminators) → "story is longer than 5 sentences"
def test_page_labels_legends(self):                      # is_legend true → a "Legend" label (Hebrew equivalent for he)
def test_pre_upgrade_fixture_renders_everywhere(self):
    # base_trip.json: validator exit 0; make_map, make_ics, make_trip_page all exit 0
```

- [ ] **Step 2: Run, confirm they fail**

- [ ] **Step 3: Implement** the checks with exactly those messages and the story block on the page (under its stop).

- [ ] **Step 4: Write `references/stories.md`** — for each day's anchor (at most 1–2 per day): 3–5 sentences pitched at the children's current ages (computed from profile birth years at the trip dates); legend, how it was built, or a surprising fact; every fact from a page fetched this session, listed in `sources` and in the ledger; legends labelled as legends; nothing invented; skip entirely when the profile says `Stories: off`. Point SKILL.md Step 4 at it.

- [ ] **Step 5: Run the suite** — Expected: all PASS.

- [ ] **Step 6: Commit and push** — `feat: add sourced kid-friendly stories for each day's anchor sight`

---

### Task 8: A richer profile

**Files:**
- Modify: `references/traveler-profile.md`, `references/route-logic.md` (§3 timing), `references/community-intel.md`, `SKILL.md` (Step 0)
- Test: `tests/test_skill_meta.py`

**Interfaces:**
- Produces profile headings that Tasks 4, 7 and 9 read or write: `## Day rhythm`, `## Lodging preferences`, `## Lessons from past trips`, `## Bucket list`, plus a `Stories: on` line, food-adventurousness and picky-eater lines under `## Dining`, and `Good for` / `Trust` columns in the Community sources table.

- [ ] **Step 1: Write the failing test**

```python
def test_profile_has_new_sections(self):
    text = (SKILL_DIR / "references" / "traveler-profile.md").read_text(encoding="utf-8")
    for h in ["## Day rhythm", "## Lodging preferences", "## Lessons from past trips", "## Bucket list", "Stories:"]:
        self.assertIn(h, text)
```

- [ ] **Step 2: Run, confirm it fails**

- [ ] **Step 3: Edit the profile**

Add the sections with `←fill in` placeholders. Keep every existing preference and the Sep 2026 lessons untouched; move the "Confirmed strong (Sep 2026 trip planning)" note under `## Lessons from past trips` (keep its text). Add `Good for` and `Trust (high/medium/low)` columns to the Community sources table. Leave out nightlife, sports and wellness.

- [ ] **Step 4: Teach the skill to fill gaps once**

SKILL.md Step 0: if a profile field relevant to this trip still says `←fill in` or `←confirm`, ask once (multiple-choice tool), write the answer into the profile, and never ask again; one-off trip overrides are not written. `route-logic.md` §3: use the profile's day rhythm for the first start time, downtime and dinner time. `community-intel.md`: search the profile's trusted sources for the destination first.

- [ ] **Step 5: Run the suite** — Expected: all PASS.

- [ ] **Step 6: Commit and push** — `feat: extend the traveler profile with day rhythm, lodging, lessons and trusted sources`

---

### Task 9: Post-trip debrief

**Files:**
- Create: `scripts/docx_text.py`, `references/debrief.md`, `tests/test_docx_text.py`
- Modify: `SKILL.md` (frontmatter description, new "Debrief mode" section, Files list)
- Test: `tests/test_skill_meta.py`

**Interfaces:**
- Consumes: the trip-folder rule (Task 2), profile headings (Task 8).
- Produces in `scripts/docx_text.py`: `docx_paragraphs(path: Path) -> list[str]` (stdlib `zipfile` + `xml.etree`, reads `word/document.xml`, one string per non-empty paragraph, in order) and CLI `python3 scripts/docx_text.py FILE.docx` printing one paragraph per line.

- [ ] **Step 1: Write failing tests**

`tests/test_docx_text.py` builds a minimal `.docx` in a temp dir (a zip with `[Content_Types].xml` and `word/document.xml` holding three `w:p` paragraphs, one Hebrew, one empty):
```python
def test_reads_paragraphs_in_order(self):   # returns the two non-empty texts, in order, Hebrew intact
def test_cli_prints_paragraphs(self):        # exit 0, both lines in stdout
```
`tests/test_skill_meta.py`:
```python
def test_description_mentions_debrief(self):
    self.assertIn("debrief", meta["description"].lower())
```
(The existing ≤ 1024 test keeps guarding the length.)

- [ ] **Step 2: Run, confirm they fail**

- [ ] **Step 3: Implement `docx_text.py`**

- [ ] **Step 4: Write `references/debrief.md` and the SKILL.md section**

Triggers: "debrief", "we're back from …", "סיכום טיול". Find the trip folder under `Trips/` (ask with the multiple-choice tool if more than one matches). Stops from `itinerary.json`; else from the Word plan via `docx_text.py`; else ask. Questions (multiple-choice where possible, listing the stops): highlights, what to skip next time, surprises, tips worth keeping. Save the answers as `debrief.md` in the trip folder. Propose dated profile changes ("Confirmed strong: …", "Avoid: …" under `## Lessons from past trips`, plus any bucket-list or lodging updates), show them to Eyal, write them only on his approval, then commit and push the skill repo (`docs(profile): lessons from <trip> debrief`). Shorten the frontmatter description to fit the debrief trigger words within 1024 characters, without dropping the Hebrew triggers or the verified-open promise.

- [ ] **Step 5: Run the suite** — Expected: all PASS.

- [ ] **Step 6: Commit and push** — `feat: add a post-trip debrief that turns lessons into profile updates`

---

### Task 10: Package, real-world checks, Trip Builder memory

**Files:**
- Create: `"$HOME/Library/CloudStorage/OneDrive-Personal/Claude Cowork/Skills/tour-guide.skill"`, trip folders under `Trips/`
- Modify (trip-planner repo, `main`): `CLAUDE.md` (Current status, Where we left off, Planned)

**Interfaces:**
- Consumes: everything above.

- [ ] **Step 1: Build the package**

From the Skills folder: `zip -r tour-guide.skill tour-guide -x '*/.git/*' '*/tests/*' '*/__pycache__/*' '*.DS_Store'`.
Expected: `unzip -l tour-guide.skill` lists `tour-guide/SKILL.md` and `tour-guide/scripts/make_trip_page.py`, and nothing under `.git/` or `tests/`.

- [ ] **Step 2: Practice trip, end to end**

Ask Eyal (multiple-choice tool) for a realistic mixed destination with no lodging booked, e.g. a city stay plus a short road trip. Plan it with the upgraded skill in a fresh Claude Code session. Check: the trip folder exists under `Trips/`; the validator says DELIVERABLE; the plan has where-to-stay options with the availability line, segments, anchor/optional tags, nearby finds, at least one sourced story; every lodging option, find and story source has a ledger row; `trip.html` exists and, if the tool was available, a private page link was given. Eyal judges the result. Offer (don't assume) running the same trip through Trip Builder for a side-by-side; it costs one generation on the app. Fix anything found, re-run the suite, commit.

- [ ] **Step 3: Debrief on the Black Forest trip**

Ask Eyal before touching his files. With his OK, **copy** (never move) the Sep 2026 Black Forest Word plan and files from `~/Downloads/Travel` into `Trips/2026-09 Black Forest/`, run the debrief with Eyal answering, and confirm the approved profile changes landed and were committed.

- [ ] **Step 4: Hand the package to Eyal**

Tell Eyal where `tour-guide.skill` is and that uploading it in claude.ai (replacing the old tour-guide) is his step; until then Claude Code shows two tour-guide skills. Once he says it's uploaded and a sync has run: `diff -rq` the synced copy against `SKILL` (ignoring `.git` and `tests`) shows no differences.

- [ ] **Step 5: Update Trip Builder's memory**

In the trip-planner repo on `main`, update `CLAUDE.md`: Current status (app paused, trip planning lives in the tour-guide skill), Where we left off, and Planned (NAS move and family sign-in paused along with the app). No personal details. Commit `docs: record that trip planning moved to the tour-guide skill` and push (docs only).
