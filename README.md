# NFL Pool Projections

A static page showing the pool's standings, each player's picking pattern, projected win rates, and the chance of finishing in the top 3. It is served by GitHub Pages straight from this repo.

## Updating the page

Everything the page shows comes from two files in `data/`. To update, replace them and push:

```
git pull
cp ~/Downloads/standings.json ~/Downloads/weekly.json data/
git add data/
git commit -m "Update through Week 13"
git push
```

Or, on github.com: open the `data` folder, choose **Add file → Upload files**, drop in the two new files, and commit. GitHub Pages republishes the site about a minute after the commit.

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

## Files

- `index.html`: the page
- `vendor/d3.min.js`: d3 v7.8.5, bundled so the page has no outside dependencies
- `data/`: the data the page reads
