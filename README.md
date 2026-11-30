<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/studio-still.png">
  <img src="assets/studio.gif" width="100%" alt="Aykan Orscelik, mathematics in Toronto. The laptop replays QuantBet’s 162 settled paper picks in the order they were logged. The model expected 80.6 wins and recorded 44.">
</picture>

I study mathematics and statistics at the University of Toronto Scarborough. I build soccer forecasting models and the data systems I use to test them. I’m looking for a **summer 2027 internship** in quantitative research, machine learning, or data engineering.

<p>
  <a href="#quantbet"><img src="assets/open-quantbet.png" width="246" alt="QuantBet · Forecasting"></a>
  <a href="#quantdata"><img src="assets/open-quantdata.png" width="246" alt="QuantData · Odds archive"></a>
  <a href="#robotics"><img src="assets/open-robotics.png" width="246" alt="Robotics · Team 10634"></a>
</p>

## QuantBet

I built a PyTorch model to forecast home wins, draws, and away wins. Across 162 settled paper bets, the first model expected about **81 wins**. It recorded **44**.

[▶ Watch how QuantBet evolved from v1 to v2 (2:02)](https://github.com/aykan2004/quantbet#project-video)

![QuantBet calibration chart. The observed win rate was lower than the first model’s average predicted probability in all six bands shown.](assets/quantbet-calibration.png)

One bug surfaced when I compared training with live prediction. The live code was setting goal-difference inputs to zero. I rebuilt both paths around the same feature code and added a regression test. On **849 held-out matches**, the rebuilt model and a Poisson baseline were close enough in log loss that their ranking remained uncertain.

[Source code](https://github.com/aykan2004/quantbet) · [Research note](https://github.com/aykan2004/quantbet/blob/main/docs/RESEARCH_NOTE.md) · [Reproduce the analysis](https://github.com/aykan2004/quantbet/blob/main/analysis/make_research_note.py) · [Paper-trading ledger](https://github.com/aykan2004/quantbet/blob/main/data/bet_history.json)

## QuantData

I built an Azure service that discovers fixtures across five competitions and records timestamped pre-match odds in SQLite. It exports odds snapshots to Parquet for historical analysis and backtesting.

## 2026–27 progress and goals

**Verified in November 2026.** For Premier League matchweek 10, I used DuckDB to check 60 prices against 12 original API responses. All 10 fixtures had home, draw, and away odds in both the early snapshot and the five-minute pre-kickoff benchmark.

**Next milestone.** Refresh QuantBet’s training and calibration for 2026–27, then trace one new paper decision from forecast to result. For that fixture, I want to be able to look up the model version, the exact QuantData price used, the five-minute benchmark, and the final score in one record.

**Research goal.** Repeat the test across successive matchweeks. Track how often the price at decision time beats the five-minute benchmark, and compare forecast log loss against a Poisson model and market-implied probabilities.

## Robotics

I founded the [FIRST Robotics Mentors Club at UofT St. George](https://sop.utoronto.ca/group/first-robotics-mentors-club/) and The Last Gambit, FRC Team 10634. In its rookie season, the team won the Rookie All Star Award at the Humber Polytechnic district event. [2025 competition results](https://www.thebluealliance.com/team/10634/2025)
