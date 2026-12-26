# Mobile Game A/B Test



## Question

Should the mobile game Cookie Cats move its first gate from level 30 to level 40? This project measures how the change affects 1-day and 7-day player retention.

## Findings

**Recommendation: keep the gate at level 30.**

- **7-day retention fell** from 19.02% to 18.20% with the gate at level 40, a drop of 0.82 points (95% CI 0.31 to 1.33, p = 0.002). That is about 8 fewer players per 1,000.
- **1-day retention was also lower,** 44.82% to 44.23%, but chance can't be ruled out (p = 0.074).
- **Main caveat:** the groups split 50.4% to 49.6%, which is unusual for a true 50/50 assignment (p = 0.009).

![Change in retention after moving the gate](images/retention_difference.png)

## Data

The Cookie Cats A/B test dataset, available on [Kaggle](https://www.kaggle.com/yufengsui/datacamp-project-mobile-games-a-b-testing/notebook). The raw file is not stored in this repo.

| Column | Meaning |
| --- | --- |
| `userid` | Unique player ID |
| `version` | Test group: `gate_30` or `gate_40` |
| `sum_gamerounds` | Game rounds played |
| `retention_1` | Whether the player returned 1 day after installing |
| `retention_7` | Whether the player returned 7 days after installing |

## Method

1. Check data quality and outliers
2. Check that the group sizes are consistent with a random 50/50 split
3. Compare 1-day and 7-day retention by group
4. Test significance and calculate confidence intervals
5. Make a ship or don't-ship recommendation

## Limitations

- I can't verify how players were assigned to groups, and the split was slightly uneven.
- The data covers only the first 7 days, so longer-term effects are unknown.
- There is no revenue data, so this measures retention only.
- I removed one player with 49,854 rounds as unlikely to be normal play.

## How to run

1. Clone this repo and create a virtual environment
2. Run `pip install -r requirements.txt`
3. Create a `data` folder and save the dataset in it as `cookie_cats.csv`
4. Open the notebook in `notebooks/`
