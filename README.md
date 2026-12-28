# Cookie Cats A/B test | Should the first gate move to level 40?

**Recommendation: Keep the first gate at level 30.** Among 90,189 players, the group assigned to Gate 40 had lower Day 7 retention. The gap amounts to about **820 fewer players returning on Day 7 per 100,000 new players** if the observed rates hold. The Day 1 result was inconclusive.

The groups differed in size more than expected under a 50:50 split. Verify the intended allocation and assignment process before attributing the decline to gate placement.

## Retention results

Cookie Cats uses gates that pause progress through the game. This case study asks whether letting players reach level 40 before the first pause encourages them to return. It treats Day 7 retention as the primary outcome and Day 1 retention as a secondary measure of early interest.

| Return day | Gate 30 · control | Gate 40 · treatment | Difference | Relative change |
| --- | ---: | ---: | ---: | ---: |
| Day 1 | 20,034 / 44,700 (44.82%) | 20,119 / 45,489 (44.23%) | −0.59 pp | −1.32% |
| Day 7 | 8,502 / 44,700 (19.02%) | 8,279 / 45,489 (18.20%) | −0.82 pp | −4.31% |

Differences are Gate 40 minus Gate 30 in percentage points (pp). Relative changes use Gate 30 as the baseline. Each rate uses everyone assigned to that version. A player can return on Day 7 even if they skipped Day 1.

![Gate 30 and Gate 40 retention rates and the difference in percentage points on each return day](retention_comparison.png)

## How much uncertainty is there?

The analysis uses a two-sided two-proportion Z-test for each day and Newcombe confidence intervals for the difference in retention rates. The two retention comparisons form one family for the Bonferroni correction.

| Outcome | 95% interval (pp) | Raw p-value | Adjusted p-value | Adjusted 97.5% interval (pp) |
| --- | ---: | ---: | ---: | ---: |
| Day 1 | [−1.239, +0.058] | 0.074410 | 0.148819 | [−1.332, +0.151] |
| Day 7 | [−1.328, −0.312] | 0.001554 | 0.003108 | [−1.401, −0.239] |

- **Day 1** — The interval includes zero. The data are compatible with a decline or a small improvement, so the test cannot establish that the versions perform equally.
- **Day 7** — The entire adjusted interval lies below zero. At the scale of 100,000 players, that interval corresponds to roughly 239 to 1,401 fewer returning players.

The notebook reports the unadjusted tests and 95% intervals. The adjusted columns above supplement those results. To reproduce them, multiply each unrounded p-value by two, cap it at one, and rerun the interval calculation with `alpha=0.025`. This controls the family-wise error rate at 5% across the two tests even when the outcomes are correlated.

## Experiment checks and limitations

**Data quality.** The [Cookie Cats dataset on Kaggle](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing) contains one row per player. Validation found no missing values, duplicate player IDs, cross-group assignments or negative game-round counts. Players with zero rounds remain in the analysis.

**Allocation.** A 50:50 split would give 45,094.5 expected players per group. The observed counts were 44,700 and 45,489. A chi-square goodness-of-fit test flagged a sample ratio mismatch under that assumption (χ² = 6.9024, df = 1, p = 0.008608). The CSV alone cannot confirm the planned split or explain the imbalance. Check assignment logs and exclusions, then repeat the experiment if the discrepancy remains unexplained.

**Sensitivity.** Using the observed control rates, 80% power and a two-sided 5% significance level per test, the estimated minimum detectable improvements were 0.93 pp on Day 1 and 0.74 pp on Day 7. These retrospective estimates precede the multiple-testing adjustment.

**Scope.** The exploratory analysis compares return patterns and game rounds played over 14 days. Those totals include play after both retention checkpoints. They cannot establish why players returned. The dataset contains no revenue measure, so the recommendation addresses retention only.

## Run the analysis

From the project root, install the dependencies and launch JupyterLab.

```bash
python -m pip install jupyterlab kagglehub pandas numpy matplotlib seaborn scipy statsmodels
python -m jupyter lab
```

Select the Python kernel with those packages installed. Run each notebook from top to bottom in this order.

| Notebook | What it covers |
| --- | --- |
| [1. Data ingestion](data_ingestion.ipynb) | Downloads the CSV to `Data/cookie_cats.csv` and validates player IDs, group assignments, counts and retention flags. |
| [2. Exploratory analysis](eda.ipynb) | Compares retention rates, return patterns and engagement across groups. |
| [3. A/B testing](ab_testing_analysis.ipynb) | Checks allocation, estimates minimum detectable effects, runs Z-tests and calculates confidence intervals. |

If the CSV is already present, skip the KaggleHub download cell and run the remaining validation cells.
