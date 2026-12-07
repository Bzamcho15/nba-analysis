# What Predicts Winning in the NBA?

Which team stats move most closely with winning? This notebook correlates every NBA team's 2025–26 regular-season stats with its win total, across all 30 teams.

<a href="https://colab.research.google.com/github/Bzamcho15/nba-analysis/blob/main/NBA_What_Predicts_Winning.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

## Results

| Stat | Correlation with wins (r) |
|---|---|
| Offensive Rating (points scored per 100 possessions) | 0.88 |
| Defensive Rating (points allowed per 100 possessions) | −0.88 |
| 2-point % | 0.64 |
| Points per game | 0.63 |
| Field goal % | 0.63 |
| Total rebounds | 0.52 |
| Turnovers | −0.50 |
| 3-point % | 0.44 |
| Assists | 0.09 |

- **Among box-score stats, 2-point percentage had the strongest link to wins (r = 0.64).**
- **Offense and defense mattered about equally.** Offensive and Defensive Rating were almost exactly as strong (r ≈ 0.88 and −0.88). Defensive Rating is negative because allowing fewer points is better.
- **Assists barely tracked wins (r = 0.09).**
- Margin of victory and Net Rating correlate almost perfectly with wins (r ≈ 0.97), but that's expected: both measure point differential, which is close to the definition of winning. So they're left out of the conclusions.

### Playoff vs. non-playoff teams (per game)

| | Playoff teams | Non-playoff teams |
|---|---|---|
| Points | 117.0 | 114.0 |
| 3-point % | 36.2% | 35.6% |
| Rebounds | 44.5 | 42.9 |
| Assists | 26.8 | 26.7 |
| Turnovers | 14.1 | 14.9 |

## Data

Two tables of 2025–26 team stats from [Basketball-Reference](https://www.basketball-reference.com/), saved as CSVs in `data/`:

- `nba_teams.csv`: per-game box-score stats (points, shooting percentages, rebounds, assists, turnovers, etc.)
- `nba_advanced.csv`: advanced stats (wins, losses, margin of victory, Offensive/Defensive/Net Rating)

The league-average row is removed, leaving 30 teams. Playoff teams are flagged by the asterisk Basketball-Reference puts next to their names.

## Method

1. Load the per-game stats, drop the league-average row, and flag playoff teams.
2. Compare average stats for playoff vs. non-playoff teams.
3. Merge in wins, losses, margin of victory, and Offensive/Defensive/Net Rating from the advanced table.
4. Compute the Pearson correlation of every stat with wins.
5. Plot Offensive Rating and Defensive Rating against wins.

## Limitations

- **One season, 30 data points.** Results could shift with more seasons.
- **Correlation isn't causation.** Good teams tend to be good at everything, so their stats rise together. A stat can track winning without causing it.

## Next steps

- Add more seasons to see whether the same stats hold up.
- Look at player-level data for a more detailed picture of what drives winning.

## Run it

Click **Open in Colab** above and run all cells. The notebook reads the data straight from this repo, so no setup is needed.

Built with Python, pandas, and matplotlib.
