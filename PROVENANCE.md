# Provenance: Utah 2025 First Special Session

This repo is the archive of one finished legislative session: **Utah 2025 First Special Session**
(OpenStates session id `2025S1`, 2025-10-06 to 2025-10-10). It holds only that session's folder:

    country:us/state:ut/sessions/2025S1/

| | |
|---|---|
| Bills | 18 |
| Bills with roll-call votes | 18 |
| Roll-call votes | 36 |
| Bills with extracted text | 18 |
| Checked against | OpenStates' API (2026-11-28): 18 bills, every one here. Votes not compared (no OpenStates export of this session); this repo has 36, all with voters |
| Scraped | run [47568572836](https://github.com/govbot-archive/ut-2025s1-scraper/actions/runs/47568572836), 2026-12-05, on a GitHub-hosted runner: OpenStates' `ut` scraper, `bills` |
| Raw scrape | [`govbot-archive/ut-2025s1-scraper`](https://github.com/govbot-archive/ut-2025s1-scraper) @ [`8c5faf35`](https://github.com/govbot-archive/ut-2025s1-scraper/tree/8c5faf35c8ae4391864435997b392eafbacce396) |
| Formatted | run [47569414429](https://github.com/govbot-archive/ut-2025s1/actions/runs/47569414429), Govbot's formatter (`actions/format`) at [`fb624bd1`](https://github.com/chihacknight/govbot/tree/fb624bd1d4c428c5008dd2ac38f1e21703c7216e) |
| Moved here | 2026-12-06: this repo from `govbot-data/ut-2025s1`, the scraper repo from `govbot-openstates-scrapers/ut-2025s1-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#430](https://github.com/chihacknight/govbot/pull/430)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/ut-2025s1-scraper` and `govbot-data/ut-2025s1`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-12-05 throughout.
- The extract-text workflow then downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
