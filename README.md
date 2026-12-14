# anygame-data

Public data plumbing for [anygame.dev](https://anygame.dev) — the published data layer behind the Steam Engine-Share Index and Minigame Distribution Terms Table.

**This repo does NOT deploy.** It holds pipelines, snapshots, and methodology. The anygame.dev SPA (`collectivewinca/anygamedev-ai-hub`) fetches JSON from this repo’s raw GitHub URLs at Vercel build time.

Panel ops (PocketBase schemas, recruitment, reminder emails, named contacts) live in the **private** sibling repo: [`collectivewinca/anygame-panel`](https://github.com/collectivewinca/anygame-panel). Anonymized panel aggregates may be published here under `panel-results/` when ready.

## Structure

```
anygame-data/
  engine-index/
    snapshot-YYYY-MM/           Monthly snapshot folder
      raw/                      Raw SteamDB tech page export (CSV)
      boxleiter.ods             LibreOffice spreadsheet with Boxleiter calcs (optional)
      engine-index-YYYY-MM.json Dated published snapshot
    engine-index-latest.json    Stable pointer for SPA build fetch
    fetch-snapshot.md           Manual runbook for the monthly snapshot

  minigame-terms/
    minigame-terms.json          Published terms table (WeChat, TikTok, Discord, …)
    snapshots/YYYY-MM/          Monthly diff-checker HTML captures
    changelog.md                Appended after monthly diff review

  panel-results/                Optional anonymized panel aggregates (public)
    panel-results-YYYY-MM.json

  platforms/
    app-store.md                Apple App Store inventory, runs, merge + tag notes
    google-play.md              Google Play runs, merge, tags, gaps (draft)
    google-play-gaps-2026-10-28.md  Ranked Google Play gap triples
    playstation.md              PlayStation Store runs, merge, tags, gaps (draft)
    playstation-gaps-2026-10-28.md  Ranked PlayStation gap triples
    xbox.md                     Xbox / Microsoft Store runs, merge, tags, gaps (draft)
    xbox-gaps-2026-10-28.md     Ranked Xbox gap triples
    nintendo.md                 Nintendo eShop runs, merge, tags, gaps (draft)
    nintendo-gaps-2026-10-28.md Ranked Nintendo gap triples
    epic.md                     Epic Games Store runs, merge, tags, gaps (draft)
    epic-gaps-2026-10-28.md     Ranked Epic gap triples
    gog.md                      GOG runs, merge, tags, gaps (draft)
    gog-gaps-2026-10-28.md      Ranked GOG gap triples
    itch.md                     itch.io runs, tags, gaps (draft)
    itch-gaps-2026-10-28.md     Ranked itch.io gap triples
    roblox.md                   Roblox experiences runs, tags, gaps (draft; partial catalog)
    roblox-gaps-2026-10-28.md   Ranked Roblox gap triples

  tools/
    app-store/                  merge.py (batch merge) + derive_tags.py (offline tags v0)
    google-play/                merge.py + derive_tags.py (playChips first) + find_gaps.py
    playstation/                merge.py + derive_tags.py (Sony genres + keywords) + find_gaps.py
    xbox/                       merge.py + fix_free.py + derive_tags.py (Xbox categories + keywords) + find_gaps.py
    nintendo/                   merge.py (nsuid + title) + derive_tags.py (genres/features + keywords) + find_gaps.py
    epic/                       merge.py + fix_free.py + derive_tags.py + find_gaps.py
    gog/                        merge.py + derive_tags.py + find_gaps.py
    itch/                       derive_tags.py + find_gaps.py
    roblox/                     derive_tags.py + find_gaps.py

  methodology/
    engine-index-methodology.md
    minigame-terms-methodology.md
    platform-scrape-pipeline.md Scrape → normalize → gap-engine → brief
```

## Platform catalogs

Storefront scrape → normalize → gap-engine → brief, method (tag triples + `nnSim` / `bge-small`; **empty ≠ sellable**), and the top-10 roster: [`methodology/platform-scrape-pipeline.md`](methodology/platform-scrape-pipeline.md). Reports and gap-engine tooling belong in this repo.

App Store inventory, 7-country charts-only runs, and the merge + offline tag step (`tools/app-store/`): [`platforms/app-store.md`](platforms/app-store.md). Brief: https://mineral-salmon-ytt2.here.now/.

Google Play 7-country category runs, merge, playChips tags and gaps (`tools/google-play/`): [`platforms/google-play.md`](platforms/google-play.md). Brief: https://dusky-sierra-jz6b.here.now/.

PlayStation Store 7-storefront GraphQL runs, merge, tags and gaps (`tools/playstation/`): [`platforms/playstation.md`](platforms/playstation.md). Brief: https://stormy-willow-g6jc.here.now/.

Xbox / Microsoft Store 7-storefront browse-API runs, merge, tags and gaps (`tools/xbox/`): [`platforms/xbox.md`](platforms/xbox.md). Brief: https://jolly-yarrow-t2xf.here.now/.

Nintendo eShop 6-storefront runs (US/CA Algolia, GB/DE/FR NoE, JP), merge, tags and gaps (`tools/nintendo/`): [`platforms/nintendo.md`](platforms/nintendo.md). Brief: https://yearly-warden-5688.here.now/.

GOG 7-storefront catalog API runs, merge, tags and gaps (`tools/gog/`): [`platforms/gog.md`](platforms/gog.md). Brief: https://cosmic-vision-3ac3.here.now/.

Epic Games Store 5-run catalog, merge, `fix_free.py` pre-release $0 guard, tags and gaps (`tools/epic/`): [`platforms/epic.md`](platforms/epic.md). Brief: https://dusky-wisdom-zc6g.here.now/.

itch.io top-rated tag-feed sample (30,287 games), tags and gaps (`tools/itch/`): [`platforms/itch.md`](platforms/itch.md). Brief: https://mystic-aurora-q32t.here.now/.

Roblox experiences (charts + search sample, 11,050 experiences; partial), tags and gaps (`tools/roblox/`): [`platforms/roblox.md`](platforms/roblox.md). Brief: https://quiet-falcon-9yw7.here.now/.

Sim-thesis check (Nov 27, 2026) and the 13–14 Dec 2026 follow-up: [`market-gaps/steam-sim-claim-2026-11-27/`](market-gaps/steam-sim-claim-2026-11-27/README.md). Open product step: [`TODO.md`](market-gaps/steam-sim-claim-2026-11-27/TODO.md). Locked brief: https://sable-ravine-hc34.here.now/.

The November scrape re-ran all 10 stores and tested the froessell / Gemini "plain sims" post. Claims: (a) median paid Steam earnings — Supported; (b) sims have the highest median revenue — Partly (colony, city, and factory are high; idle and clicker are last of 206 tags); (c) 300–2,000 reviews ≈ $150k–$800k — Partly; (d) players forgive plain art if median playtime is 10 hours and reviews are 85%+ — Not supported as of 14 Dec 2026. Art was never scored. Among Steam games with 100+ reviews, 41% of sims are 85%+ positive, against 48% of all paid games.

The December follow-up is on the live brief, in committed `index.html`, and in that folder README. The 27 Nov page is archived at https://sable-ravine-hc34.here.now/november-2026.html and in `november-2026.html`. Do not regenerate `index.html` with `build_brief.py`; that rebuilds the November page and drops the December sections.

- **Images (13 Dec).** Six Google Play cards were PNG bytes labeled JPEG, so `nosniff` blocked them. They were re-encoded. Card art uses `object-fit:contain`. Six Roblox cards that had no store art now use place icons.
- **Playtime sources.** SteamSpy `appdetails` is the public catalog median (`median_forever` / `average_forever` are minutes, from public profiles). HowLongToBeat is completion time. SteamDB and Steam Charts are concurrent players. One account's hours are a public Steam profile.
- **SteamSpy run (14 Dec, `#ran`).** Of 22 shortlist games, 7 have a median of 10 hours or more, 9 are under, and 6 have no sample. The Farmer Was Replaced is the widest owner band (200,000–500,000) at 3.1 hours median and 97% positive. The six large colony and factory games clear 10 hours. Tale of Immortal is 39.2 hours median and 57% positive. A star means median equals average (thin sample).
- **Social (`#rooms`).** Reddit listing feeds returned 429, so the notes are public threads (ugly-game marketing, Cow Life Sim, Nybble at 1h24m median and 12.6% refunds, Orc Problem, Sqroma's art overhaul, a quiet bug clicker). Developers paste Steamworks medians into `r/gamedev` postmortems; search "median playtime". X only has what @froessell posted (27 Nov claim, 29 Nov "not building these", 4 Dec CrazyGames plays). 4chan has no hours field. Desuarchive does not archive `/vg/`; the archive that does is `arch.b4k.dev`. The page still records the Desuarchive miss. The `/vg/` amateur thread that was read pointed at already-positive games, not at hours.
- **Other nine stores.** None publishes a catalog median of hours. Xbox hours are one gamertag (TrueAchievements is a linked-profile sample). PlayStation hours are one account (PSNProfiles is trophies; Wrap-Up 2026 runs until 8 Jan 2027). Nintendo hours are the signed-in Switch account. Mobile hours are App Store Connect, Play Console, or a paid panel. Epic, GOG, and itch.io have no public per-game median. Epic's 6.65 billion hours is store-wide for 2025.
- **Roblox is the public-numbers exception.** `games.roblox.com/v1/games` and `/votes` return who is playing, lifetime visits, and the like ratio. Visits are sessions. On 14 Dec 2026 the six experiences on the page were Steal An Egg 518,252 playing / 13.2B visits / 91%, Steal a Brainrot 98,345 / 74.8B / 85%, Grow a Garden 22,142 / 36.1B / 90%, +1 Speed Keyboard Escape 10,923 / 6.8B / 97%, Escape Tsunami For Brainrots 2,166 / 5.8B / 83%, Pet Simulator X 542 / 9.0B / 91%. A public large-game benchmark is about 9.8 minutes a session. The November category finding still stands: 30% of 12,464 experiences, liked more often, lower median visits (1.8M vs 5.2M).
- **Recommendation.** Ship a colony, city, or factory game on Steam. Prototype one screen and measure how long people stay before spending on art or the $100 fee. Judge the capsule and the first two hours. Keep the paid game on PC. Treat Roblox as a separate free product. Checklist: [`TODO.md`](market-gaps/steam-sim-claim-2026-11-27/TODO.md). Full tables, app ids, universe ids, and the social method: the folder README.

Steam 82k gap artifacts live in [PR #2](https://github.com/collectivewinca/anygame-data/pull/2) (`market-gaps/steam-2026-10-25/`) — do not duplicate them here. Live Steam brief: [https://lemon-paddle-m6n3.here.now/](https://lemon-paddle-m6n3.here.now/).

## Stable fetch URLs (SPA contract)

The SPA build should curl these paths on `main` (anonymous; this repo is public):

- `https://raw.githubusercontent.com/collectivewinca/anygame-data/main/engine-index/engine-index-latest.json`
- `https://raw.githubusercontent.com/collectivewinca/anygame-data/main/minigame-terms/minigame-terms.json`

Monthly publish steps:

1. Write the dated artifact under `engine-index/snapshot-YYYY-MM/`.
2. Copy/overwrite `engine-index/engine-index-latest.json` with the same payload.
3. Update `minigame-terms/minigame-terms.json` in place (keep history via git + `changelog.md`).

If the SPA fetch fails, it falls back to last-committed JSON in `anygamedev-ai-hub`’s `client/public/data/`.

## Sync mechanism

`anygamedev-ai-hub` Vercel build runs `scripts/fetch-snapshots.sh` before `vite build`. That script pulls the stable URLs above into `client/public/data/`.

## Related

| Repo | Visibility | Role |
|---|---|---|
| `collectivewinca/anygame-data` (this) | **Public** | Engine index + minigame terms + platform catalogs + public methodology |
| `collectivewinca/anygame-panel` | **Private** | PB schemas, migrations, panel runbooks, recruitment |
| `collectivewinca/anygamedev-ai-hub` | Private | anygame.dev SPA + Vercel APIs |

## License

Public data and methodology for the anygame.dev / VE Lab project. Attribution appreciated; no warranty.
