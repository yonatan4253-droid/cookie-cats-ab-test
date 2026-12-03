# Cookie Cats A/B Test: Gate Position and Player Retention

## Project overview
Cookie Cats is a mobile puzzle game where players hit time gates as they progress through levels, forcing them to wait or make an in-app purchase to continue. In this A/B test, I checked what happens to player retention after 1 day and 7 days when the first gate is moved from level 30 to level 40. The analysis is based on a dataset of 90,189 players (90,188 after removing one outlier) split between both versions.

## Key findings
- 7-day retention dropped from 19.02% in gate_30 to 18.20% in gate_40, a statistically significant gap of 0.82 percentage points (p = 0.0016).

- 1-day retention showed no statistically significant difference between the two groups (44.82% vs. 44.23%, p = 0.075).

- Recommendation: Keep the first gate at level 30, as moving it to level 40 appears to hurt 7-day player retention (roughly 8,200 fewer retained players per million installs after a week).

## Tools
- SQL: Explored the dataset, checked the split between versions, inspected players with zero game rounds, and compared retention by version, including a check without zero-round players.

- Python (Pandas, SciPy): Cleaned the extreme outlier, calculated 1-day and 7-day retention rates, and ran Chi-Square hypothesis tests.

- Tableau Public: Built a summary dashboard to present the retention comparison and final recommendation.

## Dashboard
[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/yonatan.tzur/viz/CookieCats_17962264159520/Dashboard1)

## Files
- cookie_cats_ab_test.ipynb: The main notebook containing the SQL data checks, Python data cleaning, statistical hypothesis tests, and final business recommendations.

## How to run
1. Download the dataset ([Mobile Games A/B Testing - Cookie Cats](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing)) from Kaggle and save `cookie_cats.csv`.
2. Open `cookie_cats_ab_test.ipynb` in Google Colab.
3. Run the cells from top to bottom and upload the CSV file when prompted.
