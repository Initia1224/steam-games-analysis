# Steam Games Data Analysis

**What factors affect the positive review rate of Steam games?**

An exploratory data analysis of 122,611 Steam games, looking at how price, genre, average playtime and DLC count relate to how positively players review a game. The analysis sample is 74,463 paid games with at least one review (mean positive rate 75.9%).

## Key findings

1. **Price peaks in the middle.** $5–15 games have the highest average positive rate (77.2%), slightly above $0–5 games (75.7%). Rates then decline with price: $15–30 at 73.9%, $30–50 at 70.3% and $50–100 at 60.5%. The $50–100 group is small (189 games) and sensitive to low review counts — with at least 50 reviews required it rises to 75.7%, while the $5–15 peak remains at 81.4%.
2. **Casual and Indie games rate highest among large genres** (76.7% and 76.5%), followed by Adventure and Action (about 75–76%). Simulation and Sports sit lower (about 71.5%), as does Racing (72.7%). The lowest averages are for Gore (57.0%), Violent (58.7%) and Massively Multiplayer (63.5%) labels.
3. **Average playtime has almost no correlation with positive rate (r = 0.032)** — playing a game longer does not meaningfully predict rating it better.
4. **Games with DLC rate higher than games without** (about 79–81% vs 74.8%), with exactly 1 DLC highest at 81.4%; 20+ DLC games average 79.5%. More DLC is not monotonically better, and the pattern most plausibly reflects well-liked games receiving post-launch support rather than DLC causing good reviews.

## Data source

- Kaggle — **Steam Games Dataset** (122,611 games). One row per game, including price, positive/negative review counts, genres, average playtime and DLC count.
- The data file (`games.csv`, ~large) is not stored in this repository. Download it from the dataset page on Kaggle and place it next to the notebook before running (see *How to run*).

## Method

- Built the target metric `positive_rate = Positive / (Positive + Negative)`, plus a `total_reviews` column used for robustness checks.
- Analysis sample: 74,463 paid games (`Price > 0`) with a computable positive rate.
- Price: scatter plot plus grouped averages over price ranges ($0–5, $5–15, $15–30, $30–50, $50–100).
- Genre: a game can have several genres, so genre lists were split and exploded (one row per game–genre pair); genres with ≤100 games were excluded to avoid small-sample noise.
- Playtime: scatter on a log scale plus a Pearson correlation coefficient.
- DLC count: grouped averages over DLC-count ranges.
- **Robustness check (Section 7 of the notebook):** the headline price results are recomputed with minimum review-count thresholds (0 / 10 / 50 reviews), because a game with a single positive review otherwise counts as a 100% positive rate. The $5–15 peak survives both thresholds (79.7% at ≥10 reviews, 81.4% at ≥50); the small $50–100 group rises from 60.5% to 74.1% and 75.7% respectively.

## Charts

All charts are generated inside the notebook (`steam_analysis.ipynb`):

- Price vs positive rate (scatter + average by price range)
- Average positive rate by genre — note the y-axis starts at 0.7, so differences are visually amplified
- Playtime vs positive rate (log-scale scatter)
- DLC count vs positive rate

## How to run

1. Download `games.csv` from the Kaggle dataset page and put it in this folder.
2. Install dependencies: `pip install -r requirements.txt`
3. Open `steam_analysis.ipynb` in Jupyter and run all cells from top to bottom.

## Limitations

- Everything here is correlational; no causal claims are made (see the DLC discussion above).
- The main sections do not require a minimum number of reviews; Section 7 quantifies how much that matters.
- Price grouping stops at $100, so 166 games priced above $100 are outside the grouped chart.

## Next steps

- Cross-check the headline results with a SQL (SQLite) version of the same queries.
- Add significance testing for the genre differences.

## Tools

Python · Pandas · Matplotlib · Jupyter Notebook
