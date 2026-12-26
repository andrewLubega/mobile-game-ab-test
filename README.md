# Mobile Game A/B Test

**Status:** In progress

## Question

Should the mobile game Cookie Cats move its first gate from level 30 to level 40? This project measures how the change affects 1-day and 7-day player retention.

## Findings

_To be added when the analysis is complete._

- Recommendation:
- Effect on 7-day retention:
- Main caveat:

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

_To be added._

## How to run

1. Clone this repo and create a virtual environment
2. Run `pip install -r requirements.txt`
3. Create a `data` folder and save the dataset in it as `cookie_cats.csv`
4. Open the notebook in `notebooks/`
