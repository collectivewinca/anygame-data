# Sim-thesis check + 10-store refresh (2026-11-27)

Tests the froessell / Gemini "ugly spreadsheet sims" claim (https://x.com/froessell/status/2126319483279093926, posted 2026-11-27 9:17 AM ET) against fresh scrapes of all 10 storefronts, with a sim-category timeline.

- Brief (locked, noindex, off-profile): https://sable-ravine-hc34.here.now/ — committed `index.html` is that page as of 14 Dec 2026. The 27 Nov 2026 page is [`november-2026.html`](november-2026.html) and https://sable-ravine-hc34.here.now/november-2026.html. Store art in `img/` is not committed. `build_brief.py` re-downloads art and rebuilds `index.html` from the November verdicts, which would drop the December sections. Do not run it over this file. Open product step: [`TODO.md`](TODO.md).
- Verdicts on Steam: (a) median paid game earnings — Supported; (b) sims highest median revenue — Partly (colony/city/factory high, idle/clicker last of 206 tags); (c) 300–2,000 reviews ≈ $150k–$800k — Partly; (d) playtime forgives plain art — Not supported. SteamSpy on 14 Dec 2026: 7 of 22 shortlist games have a median of 10 hours or more, 9 are under, 6 have no sample. Sims with 100+ reviews are 85%+ positive less often (41% vs 48%). Art is still not scored as plain.

## Runs
- Steam: `collectivewin/steam-catalog-scraper` 0.1.3, same input as Oct run FwiVYa7CgChoV7Tpc. SteamSpy's `request=all` listing kept failing ("Too many connections"), so the first same-input run `9bBfwOliPCfx0mQeK` (dataset `w2KKxCu9X9J1mXpkV`) stopped at 2,292 apps. Refreshed with 24 runs of the same actor/build: page-by-page runs (`startPage=p, maxPages=1`) plus runs resumed through the actor's own STATE record with the Oct app list + 45 box-fetched SteamSpy pages (enrich only). All ids: `refresh/runs-steam-2026-11-27.json`. Merged: 83,468 apps (`steam-catalog-2026-11-27.meta.json`); 8,709 apps whose Steam appdetails call failed keep fresh SteamSpy reviews/tags with store fields from the Oct snapshot.
- Other 9 stores: every Oct production batch re-run with identical input/build/memory/timeout; `skipDatasetIds` remapped to the new datasets. Old → new run/dataset ids: `refresh/runs-other-stores-2026-11-27.json`. Normalized with each store's `tools/<store>/merge.py` (+ `fix_free.py`) + `derive_tags.py` (`refresh/normalize_all.py`).
- Apify spend: about $11.3 Steam (parallel 4 GB runs) + $1.9 other stores.

## Files
| File | What |
|---|---|
| `merge.py` | Steam: merge page datasets, dedupe, Oct fallback for failed appdetails |
| `analyze.py` | Steam claims (a)–(d), genre comparison, screenshot-filter shortlist → `analysis.json` |
| `find_sim_gaps.py` | Gap engine limited to triples with a sim tag (bge-small-en-v1.5; reuses unchanged Oct embeddings) → `sim-gaps.json` |
| `analyze_stores.py` | Per-store sim mapping (`SIM_MAP`), sim vs other on each store's signals, timeline, breakouts → `stores.json` |
| `verdicts.py` → `verdicts.json` | Plain-language brief text; numbers read from the JSON outputs |
| `index.html` | Live brief as of 14 Dec 2026. Hand-updated after `build_brief.py`. Do not regenerate it. |
| `november-2026.html` | Archive of the brief as published 27 Nov 2026. Same file as https://sable-ravine-hc34.here.now/november-2026.html |
| `build_brief.py`, `brief.css` | Builds a November-era `index.html` + `robots.txt`. Running it overwrites the December page. |
| `refresh/` | Run drivers and run manifests |
| `TODO.md` | Open product step: colony, city, or factory on Steam; drop the plain-art and 10-hour gates |

Revenue = reviews × 20/30/60 copies per review (GameDiscoverCo 2020/2022 surveys) × list price; estimates, not sales. Empty ≠ sellable. Catalog JSON and `.npy` embeddings are not committed (rebuild from the datasets).

## Follow-up on the live brief (13–14 Dec 2026)

Same slug, still locked: https://sable-ravine-hc34.here.now/. No new store scrape. No paid Apify run. SteamSpy `appdetails` and the public Roblox games API are free. The December prose is on the live page, in committed `index.html`, and in this README. The 27 Nov page is kept as `november-2026.html` on the same site.

"Add it to the playbook" in this thread means the AnyGame notes on that brief. It does not mean the Alter3go workflow at https://zen-ponder-9t87.here.now/workflow/.

### Images (13 Dec 2026)

Six Google Play card files were PNG bytes stored as `.jpg` and served as `image/jpeg` with `X-Content-Type-Options: nosniff`, so browsers would not decode them. They were re-encoded to JPEG. Card CSS moved from `object-fit:cover` at 460/215 to `object-fit:contain`, so square icons and portrait box art stay whole. Six Roblox cards that said "no store art" now use place icons from `thumbnails.roblox.com` (512×512, saved as JPEG).

| Experience | Place id |
|---|---|
| Steal a Brainrot | 109983668079237 |
| Grow a Garden | 126884695634066 |
| Steal An Egg | 107778070777162 |
| Pet Simulator X | 6284583030 |
| +1 Speed Keyboard Escape | 95082159892680 |
| Escape Tsunami For Brainrots | 131623223084840 |

### Where playtime actually is

None of the ten store listings in the November scrape publish hours. Added as `#playtime` on the brief.

Steam, at catalog scale: one app at a time, `https://steamspy.com/api.php?request=appdetails&appid=APPID`. `median_forever` and `average_forever` are minutes, from a sample of public profiles. Owner counts are ranges. Sleep about 1.4s between calls. A star in the table means median equals average (thin sample). A zero is no sample.

Nearby numbers that answer a different question:

- HowLongToBeat is how long people say a run takes to finish.
- SteamDB and Steam Charts are people playing right now.
- One person's hours are a public Steam profile, or `IPlayerService/GetOwnedGames` when that profile's game details are public.
- Newzoo's Game Performance Monitor sells monthly and daily players. It is not a median of hours owned.

### SteamSpy run, 14 Dec 2026 (`#ran`)

28 apps, all returned. The 10-hour half of claim (d) does not hold for the shortlist: 7 of 22 at or above 10 hours, 9 under, 6 with no sample. The six large colony and factory games do clear 10 hours. Tale of Immortal clears the hours and fails the 85% bar (57% positive).

Shortlist, median / average / positive / owners. A star is a thin sample.

| Game | Median | Average | Positive | Owners |
|---|---:|---:|---:|---|
| Orb of Creation | 47.3 h | 47.3 h | 91% | 50,000–100,000 |
| Territory: Farming and Warfare | 42.6 h * | 42.6 h | 87% | 20,000–50,000 |
| Eden Crafters | 25.3 h * | 25.3 h | 87% | 50,000–100,000 |
| Void War | 25.3 h * | 25.3 h | 91% | 20,000–50,000 |
| Go-Go Town! | 21.6 h | 21.9 h | 94% | 100,000–200,000 |
| ShapeHero Factory | 20.7 h * | 20.7 h | 89% | 20,000–50,000 |
| Tobacco Shop Simulator | 13.1 h | 13.0 h | 93% | 20,000–50,000 |
| Saloon Simulator | 8.2 h * | 8.2 h | 87% | 20,000–50,000 |
| Craftomation 101 | 7.5 h | 7.4 h | 86% | 100,000–200,000 |
| Dungeon Inn | 5.0 h * | 5.0 h | 91% | 20,000–50,000 |
| Incremental Traffic | 3.6 h * | 3.6 h | 90% | 50,000–100,000 |
| Punch The Walls | 3.3 h * | 3.3 h | 90% | 20,000–50,000 |
| The Farmer Was Replaced | 3.1 h | 7.2 h | 97% | 200,000–500,000 |
| Mycelarium | 2.6 h | 2.7 h | 87% | 50,000–100,000 |
| Ale Abbey | 1.9 h * | 1.9 h | 92% | 50,000–100,000 |
| Airborne Empire | 0.6 h * | 0.6 h | 91% | 50,000–100,000 |
| Clothing Store Simulator | no sample | — | 92% | 50,000–100,000 |
| Gods of Sand | no sample | — | 87% | 50,000–100,000 |
| Roman Triumph | no sample | — | 91% | 20,000–50,000 |
| Dark Hunting Ground | no sample | — | 95% | 20,000–50,000 |
| Ark Nova | no sample | — | 92% | 0–20,000 |
| The Succession of Changing Kings | no sample | — | 88% | 20,000–50,000 |

Reference hits: Schedule I 19.5 / 33.5 h, 98%, 10–20M owners. Satisfactory 47.1 / 109.8 h, 97%, 10–20M. Cities: Skylines 11.7 / 58.5 h, 93%, 5–10M. RimWorld 59.6 / 286.6 h, 98%, 2–5M. Factorio 51.5 / 200.2 h, 98%, 5–10M. Tale of Immortal 39.2 / 73.0 h, 57%, 5–10M.

App ids, shortlist then reference: 2195120 Go-Go Town!, 2060160 The Farmer Was Replaced, 5181520 Mycelarium, 2570210 Eden Crafters, 1910680 Orb of Creation, 2923390 Clothing Store Simulator, 1876930 Saloon Simulator, 2552310 Dungeon Inn, 5455340 Punch The Walls, 5475960 Incremental Traffic, 1431230 Gods of Sand, 2389040 ShapeHero Factory, 2789460 Ale Abbey, 1724140 Craftomation 101, 2438680 Airborne Empire, 1864880 Roman Triumph, 3211680 Tobacco Shop Simulator, 1455910 Territory, 2853590 Void War, 2494810 Dark Hunting Ground, 2438990 Ark Nova, 3218880 The Succession of Changing Kings, 3164500 Schedule I, 526870 Satisfactory, 255710 Cities: Skylines, 294100 RimWorld, 427520 Factorio, 1468810 Tale of Immortal.

Spot checks on the same API, in the source section rather than the shortlist table: RimWorld median 3,578 min / average 17,194 min. Stardew Valley (413150) median 1,430 / average 4,693.

The ratings half of claim (d) was already in the November scrape and did not change: among Steam games with 100+ reviews, 41% of sims are 85%+ positive, against 48% of all paid games. Colony sims are at 40%.

### What players say (`#rooms`)

Read 14 Dec 2026. Reddit listing feeds returned 429 when fetched together (`gamedev.rss` was 404), so the brief uses public thread pages, not a subreddit scrape. The local reddit scraper under `projects/apify-actor-replacements/reddit-community-scraper/` was not run. Do not start the Apify platform Reddit actor for this.

Reddit threads on the brief:

- How marketable is an ugly game? (`r/gamedev` `1f54tcb`). People leave before the trailer. Named exceptions are a deep game (Dwarf Fortress) or an ugly style with a point (Caves of Qud, Cruelty Squad). Plain-ugly and styled-ugly are different.
- Programmer art on Cow Life Sim RPG (`1bfl2lx`). Art shrinks the audience, and the trailer has to show the verb. The capsule decides the click.
- Nybble, Dec 2026 (`1ya4ij3`). 111 copies. Median playtime 1 hour 24 minutes. Refunds 12.6%, inside Steam's 2-hour window.
- Sir, We Have an Orc Problem, July 2026 (`1v9z4vi`). Ugly physics prototype. Short clips passed 100,000 views. About $362,000 gross on day one, 7,684 peak players, 88% positive on the first 500 reviews. The clip showed the verb.
- Sqroma art overhaul (`yuvpos`). Six months and €1,500 added about $90.
- A bug clicker, Dec 2026 (`1yaz2vm`). 72 copies from about 200 wishlists.

How to get a playtime or sales number from Reddit: there is no catalog. Developers paste Steamworks figures (median time played, 10-minute buckets, wishlists, refunds, peak CCU) into `r/gamedev` and `r/GameDevelopment` postmortems. Search `"median playtime"` and `"median time played"`. A Dec 2026 post cites Chris Zukowski / How To Market A Game demo tiers of 7, 18, 38, and 65 minutes.

X, from @froessell. Hours and plays on X are whatever the poster publishes. Search the handle plus playtime, plays, or session.

- 27 Nov 2026, https://x.com/froessell/status/2126319483279093926 (about 94,000 views). The original Gemini screenshots. Replies: balance and fun stay hard, a spreadsheet game needs playtesting, the genre feels like work.
- 29 Nov, https://x.com/froessell/status/2126967674420732211. He is not building the three sims. $1M gross is about $500–550k after the Steam cut. His browser math: $15,000 needs 1 to 15 million plays.
- 4 Dec, https://x.com/froessell/status/2128817438561317201. Rob a Garden: 700,000 CrazyGames plays in five weeks. Supermarket Brawl: 190,000+ plays, sessions about 9 minutes, about $450. CrazyGames plays and session minutes come from the creator.
- 8 Dec article post https://x.com/froessell/status/2130305143455277372 was low engagement and is not used as evidence.

4chan has no hours field. The live catalog is one board: `https://a.4cdn.org/vg/catalog.json` (also `/v/`). Desuarchive does not archive `/v/` or `/vg/`. The archive that does is B4K, FoolFuuka search `https://arch.b4k.dev/_/api/chan/search/?boards=vg&text=...` (HTTP 200 on 14 Dec 2026 for `median playtime`). `archived.moe` returned 403 for the same query. The B4K body was overwritten before it was parsed, so that search is not evidence on the page. The page still records the Desuarchive miss.

The thread that is on the page: 10 Dec 2026 `/vg/` amateur general https://boards.4chan.org/vg/thread/590625550/agdg-amateur-game-development-general. It pointed at games that are already very positive (example Timber Rush, Steam app 4298880), not at hours. A `/vg/` catalog grep for sim and tycoon mostly hit generals and is not a sales dataset.

### Beyond Steam (14 Dec 2026)

None of the other nine stores publishes a SteamSpy-style median for the whole catalog. The hours, when they exist, belong to one account or to the developer. This is `#playtime` on the brief, under "The other nine stores."

| Store | Public, no login | Where the hours are |
|---|---|---|
| Roblox | Who is playing now, lifetime visits, favorites, like ratio. `games.roblox.com/v1/games?universeIds=` and `/v1/games/votes`. Visits count sessions. Playing is one moment. | Average session time, retention, and revenue are on the creator dashboard. Public stand-in: GameAnalytics, median large game about 9.8 minutes a session (Aug 2025 to Jul 2026). That is not these six games' dashboards. |
| Xbox | TrueAchievements completion, from profiles people have linked. A hunter sample. | One gamertag, when the game reports time. My Year on Xbox falls back to achievements when Microsoft's hours are missing. |
| PlayStation | PSNProfiles trophy owners and average completion. Progress, not hours. | One account: PS5 profile, game by game. PlayStation Wrap-Up 2026 is that account's year, open until 8 Jan 2027, and it needs 10 hours played in 2026. |
| Nintendo | The eShop page has no playtime. | The signed-in Switch account. |
| App Store, Google Play | Ratings, chart rank, and a Google Play download band. | App Store Connect and Play Console. A paid panel such as Sensor Tower estimates the rest. |
| Epic | Store page. Epic's year in review is store-wide: 6.65 billion hours in 2025 (7.72 billion in 2024; third-party hours 2.78 billion). | Time Played in the Epic launcher. No public per-game feed. |
| GOG | Price, reviews, catalog. Galaxy time is the owner's. | GOG Galaxy, including platforms Galaxy is connected to. Atlas (`atlas.boreale.dev`) has metadata, not hours. |
| itch.io | Ratings, and `https://itch.io/games/newest.xml` plus `top-rated.xml`. | Views and downloads on the creator dashboard. No hours. |

Place to universe, public, no key: `https://apis.roblox.com/universes/v1/places/{placeId}/universe`.

| Experience | Universe | Playing | Visits | Like | Ratings (up + down) |
|---|---:|---:|---:|---:|---:|
| Steal An Egg | 10563114921 | 518,252 | 13,183,349,902 | 91% | 4,964,647 |
| Steal a Brainrot | 7709344486 | 98,345 | 74,799,007,751 | 85% | 18,309,277 |
| Grow a Garden | 7436755782 | 22,142 | 36,060,630,217 | 90% | 10,516,448 |
| +1 Speed Keyboard Escape | 9584852943 | 10,923 | 6,800,489,539 | 97% | 10,512,175 |
| Escape Tsunami For Brainrots | 9363735110 | 2,166 | 5,762,456,544 | 83% | 2,344,043 |
| Pet Simulator X | 2316994223 | 542 | 8,998,320,229 | 91% | 4,617,164 |

The six Roblox cards on the brief were updated to these visits, ratings, and playing counts. The November category stats stay the 27 Nov scrape: tycoon and incremental-simulator experiences are 30% of 12,464 experiences, liked 85%+ more often (67% vs 39%), median visits lower (1.8M vs 5.2M).

### What the brief now tells AnyGame

Ship a colony, city, or factory game on Steam. Prototype one screen and measure how long people stay before spending on art or the $100 fee. Watch the capsule and the first two hours. The long medians in this run are factory, colony, and territory games. Idle and clicker stay off the Steam plan. Console, mobile, Epic, GOG, and itch.io are doors for hours, not a second catalog median. Roblox is a free product measured in who is playing and in lifetime visits, with sessions on the order of minutes. The checklist is [`TODO.md`](TODO.md).
