# Live Tennis extension

This extension gives you read-only tennis tools backed by the Live Tennis API,
for ATP, WTA, Challenger, ITF and juniors. They cover live and upcoming
matches, results back to 1968, rankings, player records, in-play statistics,
market prices and model analysis.

Useful conventions:

- Prefer `get_live_matches` for "what's on right now" and `get_match_score`
  for the fastest score-only read of a known match.
- Tennis scores read player-major: `games` is `[[p1 per set], [p2 per set]]`,
  `points` are strings ("40", "AD"), and `server` may be null for a moment
  between games.
- History questions split cleanly: `search_archive_matches` (1968–2022)
  answers "Borg's Wimbledon finals", `get_recent_results` answers "yesterday's
  scores", and `get_h2h` spans both eras in one record.
- Rankings come in two shapes: `get_rankings` lists a full published ranking
  table (ATP, WTA, ITF circuits) for any week; `get_player_rankings` answers
  "what was this player ranked on that date".
<!-- livetennisapi-mcp:plans begin (written by scripts/sync-tools.mjs from tools.manifest.json, do not edit) -->
- The server has 25 read-only tools. A tool above the key's plan answers with a plain-English note naming the plan. Relay it as it is. Per plan:
  - No key needed: `check_api_status`
  - Free: `get_live_matches`, `get_upcoming_matches`, `get_match`, `get_match_score`, `search_players`, `get_player`, `get_fixtures`, `search_tournaments`, `get_tournament`
  - Basic or any History plan: `get_recent_results`, `search_archive_matches`, `get_archive_match`, `search_archive_players`, `get_archive_career`, `get_h2h`
  - Ultra: `get_match_events`, `get_match_odds`, `get_rankings`, `player_stats`, `get_match_analysis`, `get_player_rankings`, `get_match_statistics`, `get_charting_player`, `get_charting_match`
<!-- livetennisapi-mcp:plans end -->
- Match events, market prices, the rankings listing and player records moved
  from Pro to Ultra on 30 December 2026. A Pro subscription that was active
  when the change took effect keeps these while it runs. On a Pro key, call
  the tool and relay its answer.
