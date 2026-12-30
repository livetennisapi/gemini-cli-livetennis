<div align="center">

<img src="https://raw.githubusercontent.com/livetennisapi/.github/main/profile/banner.jpg" alt="Live Tennis API" width="640">

# Live Tennis — Gemini CLI extension

**Gemini CLI extension for the [Live Tennis API](https://livetennisapi.com).**

Real-time and historical tennis in Gemini CLI: live scores, upcoming matches,
results back to 1968, rankings, in-play statistics, player profiles and
fixtures for ATP, WTA, Challenger, ITF and juniors, via the
[Live Tennis API](https://livetennisapi.com) MCP server.

[![ci](https://github.com/livetennisapi/gemini-cli-livetennis/actions/workflows/ci.yml/badge.svg)](https://github.com/livetennisapi/gemini-cli-livetennis/actions/workflows/ci.yml)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[**Documentation**](https://docs.livetennisapi.com) · [**Pricing**](https://livetennisapi.com/pricing) · [**Get a free API key**](https://livetennisapi.com/subscribe/free)

</div>

---

## Install

```bash
gemini extensions install https://github.com/livetennisapi/gemini-cli-livetennis
```

## API key

The server reads `LIVETENNISAPI_KEY` from your environment:

```bash
export LIVETENNISAPI_KEY=twjp_your_key_here
```

A free key needs no card (100 requests/day):
<https://livetennisapi.com/subscribe/free>

## Tools and plans

Live scores, players, fixtures and tournaments are on the free plan. Recent
results, the 1968 to 2022 archive and head-to-heads need BASIC, or any History
plan. Odds, match timelines, ranking tables, player records, in-play
statistics, charting, rankings as of a date and model analysis need ULTRA.
Odds, match timelines, ranking tables and player records were on PRO until
30 December 2026. A Pro subscription that was active when the change took
effect keeps these while it runs.

<!-- livetennisapi-mcp:table begin (written by scripts/sync-tools.mjs from tools.manifest.json, do not edit) -->
All 25 tools are read-only. A tool above your plan is not an error. It answers with a plain-English note naming the plan it needs.

| Tool | Title | Plan |
|------|-------|------|
| `get_live_matches` | Live matches | Free |
| `get_upcoming_matches` | Upcoming matches | Free |
| `get_match` | Match detail | Free |
| `get_match_score` | Match score | Free |
| `search_players` | Search players | Free |
| `get_player` | Player profile | Free |
| `get_fixtures` | Fixture schedule | Free |
| `search_tournaments` | Tournament catalogue | Free |
| `get_tournament` | Tournament detail | Free |
| `get_recent_results` | Recent results | Basic or any History plan |
| `search_archive_matches` | Results archive (1968–2022) | Basic or any History plan |
| `get_archive_match` | Archive result detail | Basic or any History plan |
| `search_archive_players` | Archive player bios | Basic or any History plan |
| `get_archive_career` | Archive career aggregates | Basic or any History plan |
| `get_h2h` | Head-to-head | Basic or any History plan |
| `get_match_events` | Match timeline | Ultra |
| `get_match_odds` | Match market prices | Ultra |
| `get_rankings` | Rankings listing | Ultra |
| `player_stats` | Player record and splits | Ultra |
| `get_match_analysis` | Model analysis | Ultra |
| `get_player_rankings` | Player rankings as of a date | Ultra |
| `get_match_statistics` | Match statistics | Ultra |
| `get_charting_player` | Charting: player career profile | Ultra |
| `get_charting_match` | Charting: one match, every stat family | Ultra |
| `check_api_status` | API status and plan | No key needed |

Generated from the tool list of `livetennisapi-mcp` 1.7.4.
<!-- livetennisapi-mcp:table end -->

## Quotas

| Plan | Per minute | Per day | Price |
|------|-----------:|--------:|-------|
| FREE | 30 | 100 | $0 |
| BASIC | 60 | 1,000 | $9.99/mo |
| PRO | 300 | 10,000 | $29.99/mo |
| ULTRA | 600 | 500,000 | $99.99/mo |

On a free key (100 requests/day), poll no faster than every 15 minutes.

## Try it

> What tennis matches are live right now?
> Who's winning the Alcaraz match?
> Who was ATP #1 the week Alcaraz first entered the top 10?
> What's the all-time head-to-head between Borg and McEnroe?

## Links

- Docs: <https://docs.livetennisapi.com>
- Free key: <https://livetennisapi.com/subscribe/free>
- Discord: <https://discord.gg/f8WUZHgDm6>
- GitHub org: <https://github.com/livetennisapi>
- Server source: [livetennisapi/livetennisapi-mcp](https://github.com/livetennisapi/livetennisapi-mcp)

MIT — see [LICENSE](LICENSE).

## Affiliate program

Know developers who need tennis data? The [affiliate program](https://affiliates.livetennisapi.com/program) pays 51% recurring commission for the life of every referred subscription — 30-day cookie, and the people you refer get 10% off.
