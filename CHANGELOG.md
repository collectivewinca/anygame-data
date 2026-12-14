# Changelog

## 2026-10-26

- Add Steam market-gap artifacts under `market-gaps/steam-2026-10-25/` (SOURCES, 82k gaps JSON, index brief, gap-engine scripts) and scrape → gap pipeline at `methodology/platform-scrape-pipeline.md`. Live brief: https://lemon-paddle-m6n3.here.now/

## 2026-10-28

### NEW: GOG catalog + gaps + idea brief

Alet greenlit ("we have Gog… + run this version too"). Actor `collectivewin/gog-games-scraper` ([apify-actor-replacements#54](https://github.com/collectivewinca/apify-actor-replacements/pull/54), Apify id `5WeGrFRbrMQGPkgwg`). 6,572 unique games across US/GB/CA/DE/FR/JP/AU. Tools under [`tools/gog/`](./tools/gog). Platform notes [`platforms/gog.md`](./platforms/gog.md), gaps [`platforms/gog-gaps-2026-10-28.md`](./platforms/gog-gaps-2026-10-28.md). Draft brief: https://cosmic-vision-3ac3.here.now/

## 2026-10-28 — itch.io

Actor `collectivewin/itch-games-scraper` ([apify-actor-replacements#55](https://github.com/collectivewinca/apify-actor-replacements/pull/55), `l7yIXTWjTL5hNJlzs`). 30,287 unique games (top-rated sample of 110 tag feeds). Tools `tools/itch/`, notes `platforms/itch.md`, gaps `platforms/itch-gaps-2026-10-28.md`. Draft brief: https://mystic-aurora-q32t.here.now/

## 2026-10-28 — Roblox experiences

Actor `collectivewin/roblox-experiences-scraper` ([aar#56](https://github.com/collectivewinca/apify-actor-replacements/pull/56)) (`tw3gPMN3uWG0c3ray`). 11,050 experiences (charts + search sample). Tools `tools/roblox/`, notes `platforms/roblox.md`, gaps `platforms/roblox-gaps-2026-10-28.md`. Draft brief: https://quiet-falcon-9yw7.here.now/

## 2026-10-28 — Epic, Nintendo, Xbox, PlayStation (#7–#10)

- Epic Games Store: added `tools/epic/` (`merge.py`, `fix_free.py` pre-release $0 guard, `derive_tags.py`, `find_gaps.py`), `platforms/epic.md` (5 runs, about $0.06, 7,233 unique games) and `platforms/epic-gaps-2026-10-28.md` (19 gaps). Brief: https://dusky-wisdom-zc6g.here.now/. ([#10](https://github.com/collectivewinca/anygame-data/pull/10))
- Nintendo eShop: added `tools/nintendo/` (`merge.py` with cross-region title merge, `derive_tags.py`, `find_gaps.py`), `platforms/nintendo.md` (5 runs, about $0.33, 31,151 unique games) and `platforms/nintendo-gaps-2026-10-28.md` (16 gaps). Brief: https://yearly-warden-5688.here.now/. ([#9](https://github.com/collectivewinca/anygame-data/pull/9))
- Xbox / Microsoft Store: added `tools/xbox/` (`merge.py`, `fix_free.py` Game Pass guard, `derive_tags.py`, `find_gaps.py`), `platforms/xbox.md` (5 runs/datasets, ~$0.23, 17,785 unique games) and `platforms/xbox-gaps-2026-10-28.md` (21 gaps); brief https://jolly-yarrow-t2xf.here.now/. ([#8](https://github.com/collectivewinca/anygame-data/pull/8))
- PlayStation Store: added `tools/playstation/` (`merge.py` with countries, `derive_tags.py`, `find_gaps.py`), `platforms/playstation.md` (6 runs/datasets, ~$0.39, 13,511 unique games) and `platforms/playstation-gaps-2026-10-28.md` (21 gaps); brief https://stormy-willow-g6jc.here.now/. ([#7](https://github.com/collectivewinca/anygame-data/pull/7))

## 2026-10-28 — Google Play (#6)

- Google Play: added `tools/google-play/` (`merge.py`, `derive_tags.py` with playChips first, `find_gaps.py`), `platforms/google-play.md` (runs, datasets, merge, tag coverage, caveats) and `platforms/google-play-gaps-2026-10-28.md` (22 ranked gaps); added `AGENTS.md`. Brief: https://dusky-sierra-jz6b.here.now/.

## 2026-10-26 — App Store (#4)

- App Store: added `tools/app-store/merge.py` and `tools/app-store/derive_tags.py` (v0 offline tagger); documented the three 2026-10-26 charts-only runs and their datasets, and the merge and tag coverage, in `platforms/app-store.md`. Brief: https://mineral-salmon-ytt2.here.now/.

## 2026-11-27 — Sim-thesis check + all 10 stores re-scraped

- Added `market-gaps/steam-sim-claim-2026-11-27/`: analysis scripts (`analyze.py`, `analyze_stores.py`, `find_sim_gaps.py`, `merge.py`), outputs (`analysis.json`, `stores.json`, `sim-gaps.json`), brief source (`index.html`, `build_brief.py`, `verdicts.py`) and run manifests in `refresh/`. Tests the froessell/Gemini "ugly sims" claim on Steam and compares sims vs other games on all 10 stores, with a release-year timeline.
- Re-ran all 10 storefront actors with their October inputs. Steam needed 24 runs because SteamSpy's app list was failing; run ids in `refresh/runs-steam-2026-11-27.json`. PlayStation's first US batch failed after 400 rows (as in October). Locked draft brief: https://sable-ravine-hc34.here.now/
- Relabelled the sim-thesis brief as the **November 2026 edition** (title, H1, edition label with the Nov 27, 2026 data date, footer line) and linked the previous edition (October 2026 storefront briefs hub). Content unchanged; republished in place at https://sable-ravine-hc34.here.now/ (still locked).

## 2026-12-14 — Sim-thesis brief: playtime, other stores, and the build call

Same locked brief, updated in place: https://sable-ravine-hc34.here.now/ (slug `sable-ravine-hc34`). No new paid store scrape. The write-up is [`market-gaps/steam-sim-claim-2026-11-27/README.md`](market-gaps/steam-sim-claim-2026-11-27/README.md). The open product step is [`TODO.md`](market-gaps/steam-sim-claim-2026-11-27/TODO.md). Committed `index.html` is the live page (101,378 bytes). The 27 Nov brief is `november-2026.html` in that folder and at https://sable-ravine-hc34.here.now/november-2026.html. `build_brief.py` writes `generated.html` elsewhere and will not replace those two files.

### Images (13 Dec 2026)

- Six Google Play card files were PNG bytes stored as `.jpg` and served as `image/jpeg` with `nosniff`, so they did not render. Re-encoded to JPEG.
- Card CSS moved from `object-fit:cover` at 460/215 to `object-fit:contain`.
- Six Roblox cards that had no store art now use place icons. Place ids: Steal a Brainrot 109983668079237, Grow a Garden 126884695634066, Steal An Egg 107778070777162, Pet Simulator X 6284583030, +1 Speed Keyboard Escape 95082159892680, Escape Tsunami For Brainrots 131623223084840.

### Playtime sources, then the run

- Added `#playtime`. SteamSpy `appdetails` is the public catalog median (`median_forever` and `average_forever` are minutes, from public profiles). HowLongToBeat is completion time. SteamDB and Steam Charts are concurrent players. One person's hours are a public Steam profile or `IPlayerService/GetOwnedGames` when game details are public.
- Ran SteamSpy on 14 Dec 2026 for the 22-game shortlist and six reference sims (28 apps, all returned). Claim (d) is **Not supported** for the shortlist: 7 games at a median of 10 hours or more, 9 under, 6 with no sample. The Farmer Was Replaced has the widest owner band (200,000–500,000), 97% positive, and a 3.1-hour median. The six large colony and factory games clear 10 hours. Tale of Immortal is 39.2 hours median and 57% positive. A star means median equals average (thin sample). Art is still not scored as plain. The ratings half is unchanged: 41% of sims with 100+ reviews are 85%+ positive, against 48% of all paid games.
- Full hour table and app ids are in the folder README.

### Reddit, X, and 4chan

- `#rooms` on the brief. Reddit listing feeds returned 429 (`gamedev.rss` was 404), so the notes are public threads, not a subreddit scrape. The local reddit scraper was not run. Threads: ugly-game marketing (`1f54tcb`), Cow Life Sim programmer art (`1bfl2lx`), Nybble (`1ya4ij3`, 111 copies, median 1h24m, 12.6% refunds inside the 2-hour window), Orc Problem (`1v9z4vi`, about $362k day one), Sqroma art overhaul (`yuvpos`, €1,500 and about $90), a bug clicker (`1yaz2vm`, 72 copies from about 200 wishlists).
- How to get a number from Reddit: there is no catalog. Developers paste Steamworks median time played into `r/gamedev` postmortems. Search "median playtime" and "median time played". One Dec 2026 post cites demo tiers of 7, 18, 38, and 65 minutes.
- X only has what the poster publishes. @froessell: 27 Nov claim post `2126319483279093926` (replies say balance and fun are the hard part); 29 Nov `2126967674420732211` (he is not building the three sims); 4 Dec `2128817438561317201` (Rob a Garden 700k CrazyGames plays / five weeks; Supermarket Brawl 190k+ plays, about 9 minute sessions, about $450). CrazyGames figures come from the creator.
- 4chan has no hours field. Live catalog: `https://a.4cdn.org/vg/catalog.json`. Desuarchive does not archive `/v/` or `/vg/`. The archive that does is B4K (`arch.b4k.dev`, FoolFuuka search; HTTP 200 on 14 Dec for "median playtime"). `archived.moe` returned 403. The B4K body was not parsed, so it is not evidence on the page. The page still records the Desuarchive miss. The `/vg/` amateur thread that was read (10 Dec 2026, `590625550`) pointed at already-positive games (example Timber Rush, Steam app 4298880), not at hours.

### Beyond Steam, then used on the report

- None of App Store, Google Play, PlayStation, Xbox, Nintendo eShop, Epic, GOG, or itch.io publishes a catalog median of hours. The brief now says where the hours actually are: one gamertag (Xbox / TrueAchievements sample), one PSN account (Wrap-Up 2026 until 8 Jan 2027; PSNProfiles is trophies), the signed-in Switch account, the developer console or a paid panel on mobile, the Epic launcher (store-wide 6.65 billion hours in 2025), GOG Galaxy, and the itch.io creator dashboard.
- Roblox is the public-numbers exception. `games.roblox.com/v1/games` and `/votes`, read 14 Dec 2026: Steal An Egg 518,252 playing / 13,183,349,902 visits / 91% like; Steal a Brainrot 98,345 / 74,799,007,751 / 85%; Grow a Garden 22,142 / 36,060,630,217 / 90%; +1 Speed Keyboard Escape 10,923 / 6,800,489,539 / 97%; Escape Tsunami For Brainrots 2,166 / 5,762,456,544 / 83%; Pet Simulator X 542 / 8,998,320,229 / 91%. Visits are sessions. Playing is one moment. GameAnalytics's public benchmark for a large game is about 9.8 minutes a session. Universe ids are in the folder README.
- That read was then written into the brief's bottom line, claim (d), the six Roblox cards (ratings are up-votes plus down-votes), and the AnyGame notes. The November category stats stay: 30% of 12,464 experiences, liked 85%+ more often (67% vs 39%), median visits lower (1.8M vs 5.2M).

### Recommendation

- Ship a colony, city, or factory game on Steam. Prototype one screen and measure how long people stay before spending on art or the $100 Steam fee. Judge the capsule and the first two hours. Leave idle and clicker off the Steam plan. Keep the paid game on PC. Treat Roblox as a separate free product and read concurrent players separately from lifetime visits. Filed as open checkboxes in `market-gaps/steam-sim-claim-2026-11-27/TODO.md`.
- Saved the live page into `index.html` (101,378 bytes) so a later edit cannot drop it. The 27 Nov brief stays available on the same site at https://sable-ravine-hc34.here.now/november-2026.html and in `november-2026.html`. The current page links to that archive. Password mode was unchanged. Store art is still not in git.
- `build_brief.py` no longer writes `index.html`. It writes `OUTDIR/generated.html` and exits if OUTDIR is this folder or a published filename. `brief.css` uses `object-fit:contain` so a generated page does not crop store art.

## Unreleased

- Sim-thesis product step is open in `market-gaps/steam-sim-claim-2026-11-27/TODO.md`. The HTML sync is done: `index.html` is the 14 Dec page, `november-2026.html` is the 27 Nov archive.
