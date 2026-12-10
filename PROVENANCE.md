# Provenance: North Carolina 2026 Extra Session 1

This repo is the archive of one finished legislative session: **North Carolina 2026 Extra Session 1**
(OpenStates session id `2025E1`, 2026-10-07 to 2026-10-08). It holds only that session's folder:

    country:us/state:nc/sessions/2025E1/

| | |
|---|---|
| Bills | 5 |
| Bills with roll-call votes | 4 |
| Roll-call votes | 7 |
| Bills with extracted text | 5 |
| Checked against | OpenStates' API (2026-12-10): 5 bills, every one here, with the same latest action (HB 3, signed 2026-10-09). Votes not compared (no OpenStates export of this session); this repo has 7 |
| Scraped | daily, 2026-11-28 to 2026-12-09 (11 runs, all green), on GitHub-hosted runners through Govbot's proxy: OpenStates' `nc` scraper, `bills`; the last run [48371077112](https://github.com/govbot-archive/nc-2025e1-scraper/actions/runs/48371077112) |
| Raw scrape | [`govbot-archive/nc-2025e1-scraper`](https://github.com/govbot-archive/nc-2025e1-scraper) @ [`751147f8`](https://github.com/govbot-archive/nc-2025e1-scraper/tree/751147f82e715ee3bfdad077b0d9158e5b83f12f) (the last) |
| Formatted | after each scrape, by Govbot's formatter (`actions/format`); the last run that changed data: [48371295596](https://github.com/govbot-archive/nc-2025e1/actions/runs/48371295596), at [`41f030e5`](https://github.com/chihacknight/govbot/tree/41f030e5b1d7cf3e9aca057811199b98a8ead9ff) |
| Moved here | 2026-12-10: this repo from `govbot-data/nc-2025e1`, the scraper repo from `govbot-openstates-scrapers/nc-2025e1-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a daily pair ([chihacknight/govbot#331](https://github.com/chihacknight/govbot/pull/331)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/nc-2025e1-scraper` and `govbot-data/nc-2025e1`.
- The scraper ran daily from 2026-11-28 to 2026-12-09, after the session had ended; after each run the formatter
  wrote what was new into this repo. `first_seen` says when Govbot saw an item, not when it happened (every
  action and vote carries its own date): 2026-11-28 throughout.
- The extract-text workflow downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.
- OpenStates' id for this session is `2025E1`, but it now names it "2026 Extra Session 1" (2026-10-07 to 2026-10-08); the repo keeps the id. Daily scrapes began with [chihacknight/govbot#333](https://github.com/chihacknight/govbot/pull/333).

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
