# 城市观察 City Insight

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | **English**

> 洞察城市，观见未来。 — "Insight into cities, a view of the future."

**City Insight （城市观察）** is a data-driven short-video channel about Chinese cities. Its one-line positioning: **Where exactly do Hefei and Anhui rank — and how far behind are they?** Using official statistics, like-for-like comparisons and verifiable gap accounting, it turns city rankings into short videos that anyone can understand, take a side on, and save for later.

- 7,000 Douyin followers, 1,100+ videos, 87,000+ total likes
- A self-built city & industry database of 3,300+ rows (CSV / SQLite / JSON)
- Brand animation *One Line Across China*: hand-painted in an East Asian style, travelling across the country and ending back in Hefei

The creator, You Ge （悠哥）, is a Hefei native with a pharmacy background who spent years in pharmaceutical sales before switching to media in midlife. "The first half of life: watching the bustle of the world. The second half: watching cities grow."

## Content columns

| Column | Focus | Share |
|---|---|---|
| A. Industry Ledger | Rankings by industry scale, revenue, imports/exports | ~40% |
| B. Central-China Face-Off | Hefei vs. Wuhan, Changsha, Zhengzhou — real rivals | ~25% |
| C. Ranking Explainers | How ranking criteria work, the math behind the lists | ~20% |
| D. Milestone Moments | Breakthrough moments for Anhui and Hefei | ~15% |
| Weekend Fun Comparisons | Non-economic, playful city comparisons | Weekends |

Three videos a day, every day (07:00 / 11:30 / 17:30), with weekends focused on fun comparisons.

## Production workflow (11 steps)

1. **Topic de-duplication** — every new topic is checked against the publishing ledger and topic-screening archive; substantive repeats are blocked.
2. **Rolling confirmation** — only the next two unscheduled dates are offered; already-scheduled dates are skipped. Each item is confirmed, deleted or swapped; nothing is produced before confirmation.
3. **Data verification** — official sources first, two-source like-for-like checks; estimated figures are labelled as in-house estimates, unverifiable numbers are never used.
4. **Method & voice selection** — applicable production methods are listed and ranked as a recommendation, never a decision; the voice track is chosen at the same time.
5. **Still frame first** — new styles are validated with a still frame before full production.
6. **Production** — local rendering pipeline, subtitles over continuous animation, zero production jargon on screen.
7. **Cover & copy** — unified real-scene cover standard; three title variants, each character-counted.
8. **Dual-role review & QC gate** — opening 3-second hook, completion structure, real rival, closing stance vote, big cover number, consistent criteria. Fail the gate, no delivery.
9. **Delivery sync** — video, cover, title, tags and description as a one-click publish pack; ledger and scheduling board updated in the same round.
10. **Published by the creator** — never posted by proxy.
11. **Daily reconciliation** — checked against actual platform publishing data, never the original plan.

## Features

### Data & topics
- **City & industry database** — 3,300+ rows of city and industry indicators; check the database before making a video, verify and ingest new data before use; preliminary figures are replaced by revisions, conflicting criteria flagged in red.
- **Topic screening** — every topic made or rejected is archived and screened before recommendation; substantive duplicates are removed.
- **Red line** — city/regional macro and industry aggregates only; no individual company finances or negative stories.

### Visual method library
- Glowing starfield light pillars, light-mode illumination, two-city templates, multi-city races, light-pillar maps, Remotion event effects, animated map push-ins, pure-code stick-figure whiteboard, and slow East Asian ink-style scenes with negative space.
- **37 style cards** — East Asian, children's healing, novel trailers, playful styles and more, recommended by topic; first use always validated with a still frame.
- China maps always include Taiwan and Hainan; landmarks must be real and recognisable — AI-invented landmarks are banned.

### Voice & music
- **Track A** — cloned-voice narration + subtitles, music ducked underneath (voice ~25 dB above music).
- **Track B (default)** — no narration, subtitles + music.
- Music rotates from a licensed library; only four light sound effects are kept — loud risers and transition whooshes are banned.

### Cover standard
- Real-scene photo with type: two cities stacked with real landmarks, single city full-bleed; a navy band across the middle carries the title hook and a big gold number.
- The original "城观 City Insight" logo is never redrawn, placed semi-transparent at bottom right; 9:16 and 3:4 versions.
- Titles ≤ 20 characters, hashtags ≤ 5, counted one by one before delivery.

### Comparison storytelling
- Two-city comparisons show a multi-dimension win/loss ledger, wins and losses both on screen; long-run comparisons span at least 15 years for population and 10–15 years for income, never just first vs. last year.
- Change topics tell the full chain: how it was → the change itself → what it brought → a horizontal reference.

### Current process sync (2026-12-30)
- 3 posts daily (07:00 / 11:30 / 17:30, weekends included); industry ledger + multi-city matchups ~70%, rankings/fun ≤30%; multi-city fields by default, opponents rotate.
- A 100-topic pick pool is kept full; hooks use three non-repeating layers (cover number / title question / first screen); newest data period is mandatory, otherwise the year is stated; own database is queried first with a checklist.
- Voice tier A: sentence-by-sentence cloned narration, transcript-checked head trimming, strong denoising, 1.25x tempo, subtitles aligned per sentence, check report attached. Covers: real landmarks, semi-transparent navy band, gold big number, complete scenery, dual 9:16 + 3:4.
- Six animation techniques enter city data videos: semantic subtitle breaks, loudness measurement, 3-second hook review, 2.5-second stillness rule, 9 narration patterns, on-screen source citations. Asset IDs, still-first and style cards stay on the narrative line.
- Delivery gates: script checks, reconciliation, visual/audio inspection, independent verification; publish packs carry check output; every correction becomes a new check the same round.
- Novel toolchain: market scan and structure teardown before writing, staged writing, import/cover/publish-pack after; five-gate chapter review and triple review are never replaced.

## Sites

- City site: https://fieldyoyo-yy.github.io/city-observer-workflow/
- Personal page: https://fieldyoyo-yy.github.io/city-observer-workflow/personal/

## Notes

This repository documents the workflow and methods. Data follows official statistical releases; estimated figures in videos are labelled as such. Custom work is quoted case by case, and only work that has been validated as deliverable is accepted.
