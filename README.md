# North Carolina legislature: 2026 Extra Session 1 (2025E1)

**A finished legislative session, archived.** 2026-10-07 to 2026-10-08 (OpenStates' dates).
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped daily by Govbot from 2026-11-28 to 2026-12-09, after the
session had ended, until it was archived. It was `govbot-data/nc-2025e1` until it moved here; its git history is
those scrapes and the text extraction after them.
Nothing here is scraped again. Corrections are made as visible commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrapes it was built from | [govbot-archive/nc-2025e1-scraper](https://github.com/govbot-archive/nc-2025e1-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- None known.

## Layout
`country:us/state:nc/sessions/2025E1/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first saw it (2026-11-28 for every item here: the first scrape found everything, and the daily scrapes after it found nothing new).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `files/`: bill text (PDFs and web pages) and its extracted text, for the bills that have them

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
