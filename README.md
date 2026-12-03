# NFL Pool Projections

A static page showing the pool's standings, each player's picking pattern, projected win rates, and the chance of finishing in the top 3. It is served by GitHub Pages straight from this repo.

## Updating the page

Everything the page shows comes from four files in `data/`. To update, replace them and push:

```
git pull
cp ~/Downloads/standings.json ~/Downloads/weekly.json ~/Downloads/weeks.json ~/Downloads/extras.json data/
git add data/
git commit -m "Update through Week 13"
git push
```

Or, on github.com: open the `data` folder, choose **Add file → Upload files**, drop in the new files, and commit. GitHub Pages republishes the site about a minute after the commit.

## Data files

`data/standings.json`: one row per player, plus a `meta` block.

| Field | Meaning |
|---|---|
| `meta.updated` | Date of the update (shown in the footer) |
| `meta.through_week`, `meta.games_played`, `meta.games_remaining`, `meta.simulations` | Shown under the title |
| `name` | Player's screen name. Rows are listed in standings order; the first row is the leader |
| `points`, `picks`, `win_pct`, `games_back` | Season results so far |
| `pattern`, `pattern_match` | How the player picks, and how often that pattern matches their actual picks |
| `underdog_picks`, `underdog_wins` | Picks of the team the betting line had as less likely to win |
| `agree_with_ben` | Share of games where the player picked the same team as Ben |
| `proj_rest_win_pct`, `proj_final_points`, `final_low`, `final_high` | Projected win rate for the remaining games, average final points, and the middle-80% range |
| `top3_chance`, `first_chance` | Share of simulated finishes in the top 3 / in first (ties share the rank) |

`data/weekly.json`: one row per player per week: `name`, `week`, `points`, `cumulative`.

`data/weeks.json`: the three weekly grids, shown in order: `previous`, `current`, `next`.

| Field | Meaning |
|---|---|
| `week`, `kind` | Week number; `results` (actual picks) or `forecast` (estimated picks) |
| `games[]` | In kickoff order: `away`, `home`, `kickoff`, `fav` (favored team), `fav_pct` (its win chance), and `winner` for results |
| `players[]` | `name` and `picks` (one per game, same order as `games`); `correct` for results; `accuracy` (how often estimates have matched that player's real picks) for forecasts |
| `basis`, `overall_accuracy` | Forecasts only: what the estimate is based on, and its overall match rate |

`data/extras.json`: data for the awards, race, odds-over-time, finish-chance, heatmap and pick-twins sections. Swing games are worked out on the page from `weeks.json`.

| Field | Meaning |
|---|---|
| `through_week` | Last completed week |
| `race[]` | `name`, `week`, `points` (total so far), `rank` (ties share the rank) |
| `heat[]` | `name`, `week`, `points` (correct that week), `games` (games that week) |
| `odds[]` | `name`, `week`, `top3`, `first`: chances after that week's games |
| `finish[]` | `name`, `rank`, `share`: how often the player finishes in that spot |
| `awards[]` | `icon`, `title`, `winners` (list of names), `stat` (text shown under the names), and `kind: "bad"` for booby prizes |
| `players[]` | Per-player numbers behind the awards: streaks, best week, underdog picks and wins, share of favorites picked |
| `twins[]` | `a`, `b`, `agree`: share of games where the two players picked the same team |

## Files

- `index.html`: the page
- `vendor/d3.min.js`: d3 v7.8.5, bundled so the page has no outside dependencies
- `fonts/`: Orbitron and Barlow (SIL Open Font License), bundled for the same reason
- `data/`: the data the page reads
