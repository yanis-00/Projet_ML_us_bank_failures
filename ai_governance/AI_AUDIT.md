# AI\_AUDIT.md

Each entry documents a flaw found in AI-assisted or AI-scaffolded code, its root cause, and what was done about it.

## Flaw 1: Target leakage through the ACTIVE variable (fixed)

* Problem: `ACTIVE` (the bank's current status, known only after the fact) was one of the 45 input features. It equals 0 for all 464 failed banks, and no bank with `ACTIVE = 1` ever failed.
* Root cause: all numeric columns were included automatically (`select\_dtypes`), without checking when each variable becomes known.
* Detection: spotted during a review of the notebook with an AI assistant, then confirmed with a cross-tabulation of `ACTIVE` vs `y`.
* Fix: `ACTIVE` added to `EXCLUDE\_COLS` (now 44 raw features); the benchmark was rerun.
* Effect: baseline PR-AUC 0.5924 -> 0.5461; Brier 0.0237 -> 0.0297.
* Author: Fatima

## Flaw 2: The "Lasso" selector was actually an L2 logistic regression (fixed)

* Problem: `LogisticRegression(l1\_ratio=1)` ignores `l1\_ratio` in older scikit-learn versions, so the penalty stayed L2 and no coefficient was driven to zero.
* Root cause: reliance on a newer scikit-learn API that behaves differently across versions.
* Detection: the warning "l1\_ratio parameter is only used when penalty is 'elasticnet'. Got (penalty=l2)".
* Fix: explicit `penalty="l1"`.
* Effect: the corrected Lasso gives PR-AUC 0.5057 and mean Jaccard stability 0.817 (the unintended L2 version gave 0.4979 and 0.910, so its stability figure was not meaningful).
* Author: Yanis

## Flaw 3: Probability calibration folds are not grouped by bank (identified, not fixed)

* Problem: `CalibratedClassifierCV(cv=3)` uses random stratified folds, while the stacking model uses folds grouped by bank (`CERT`). The same bank can therefore appear in both the fitting and calibration folds, which may make the calibrated probabilities (and the Brier scores) optimistic.
* Root cause: inconsistent validation strategy between two components of the same section.
* Detection: code review; the effect was not measured.
* Planned fix: pass `StratifiedGroupKFold` splits grouped by `CERT` to `CalibratedClassifierCV`. Not applied because of the long computation time.
* Effect: unknown; reported as a limitation.
* Author: Fatima

## Flaw 4: Data files named `.parquet` that actually contain CSV text (documented)

* Problem: `pull\_data.ipynb` calls `to\_csv("financials.parquet")` and `to\_csv("failures.parquet")`, so these two files are not valid parquet files and `pd.read\_parquet` fails on them.
* Root cause: file extension not matching the writer function.
* Detection: inspecting the downloaded files (readable as text).
* Fix: not needed for the pipeline, which uses `fdic\_panel\_2005\_2023.parquet` (a genuine parquet file); recommended to rename them to `.csv` or write them with `to\_parquet`.
* Author: Yanis

