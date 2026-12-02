# How the NBA Changed: Player Performance, 1996–2023

An exploratory data analysis in Python (pandas, matplotlib, seaborn) of 27 NBA seasons, from 1996-97 to 2022-23. It looks at how player performance, playing style, height and the share of international players changed over time.

**[Open the notebook](nba_performance_over_the_seasons.ipynb)** to see the full analysis, code and charts.

## Questions
1. How did basic stats (points, rebounds, assists) change, and is the change the same for the best players?
2. How did advanced stats (net rating, usage %, true shooting %) change?
3. Is the correlation between points and assists or rebounds changing?
4. Has the most productive player height changed?
5. How did the share and performance of international players change?

## Key findings
- **Top players score more.** For the top 50 scorers each season, points per game rose 25% (18.1 → 22.6) between 1996–99 and 2020–23. Across all players the rise was 15%.
- **Shooting is more efficient.** Average true shooting % rose from 51% to 57%.
- **More all-round players.** The correlation between points and assists grew in recent seasons, which points to more multi-skilled scorers.
- **Height shifted.** In the late 1990s, players of 2.0–2.1 m were the largest group among players scoring 10+ points (43%). Today it is players of 1.9–2.0 m (40%).
- **The league went global.** International players grew from 2% of the league in 1996-97 to 25% in 2022-23.

## Method
- Data cleaning: text normalization, duplicate and null checks, data-type optimization to cut memory use.
- Only player-seasons with 20+ games played, to focus on players with a real role.
- Grouping, ranking (top 50 per season), binning (height and era) and correlation over time.

## Data
`data/all_seasons.csv`: one row per player per season, with biographical details and box-score stats. Source: the public Kaggle dataset [NBA Players](https://www.kaggle.com/datasets/justinas/nba-players-data).

## Run it
Open the notebook in Google Colab or Jupyter. It downloads the data file from this repository.
