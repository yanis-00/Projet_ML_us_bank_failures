# PROMPT\_LOG.md

Prompts were written in French and are translated here. Lesson from this log: most prompts were short and unconstrained; later prompts should state the data schema, the leakage rules (no test information in preprocessing, no post-event variables) and the checks to run.

## Prompt 1: Audit of the week-2 notebook

* Goal: understand what remained to be done for week 3 and check the teammate's notebook.
* Prompt (translated): "Is there an error in his week 2 submission, is it serious, can we fix it during week 3?"
* AI output: reviewed `notebook.ipynb` and pointed out that `ACTIVE` leaks the target.
* Human check: cross-tabulation of `ACTIVE` vs `y` (464/464 failures have `ACTIVE = 0`).
* Author: Fatima

## Prompt 2: Debugging the feature-selection cell

* Goal: understand an error in part 4 (feature selection).
* Prompt (translated): "Here are the outputs of the parts; there is an error in part 4." (with the warning pasted).
* AI output: identified that `l1\_ratio=1` is ignored on older scikit-learn, so the "Lasso" was an L2 model; fix `penalty="l1"`.
* Human check: the corrected cell was rerun; Lasso PR-AUC 0.5057, Jaccard 0.817.
* Author: Yanis

## Prompt 3: Speeding up the long section 6 cell

* Goal: the benchmark cell ran for hours.
* Prompt (translated): "It has been running for 3 hours, help me, how can I modify the code to make it fast?"
* AI output: compute the preprocessing and the mutual-information selection once per year and share it between the four models, instead of repeating it four times.
* Human check: the cell was edited and rerun. 
* Author: Fatima

## Prompt 4: Checking and translating the notebook

* Goal: make the notebook consistent and fully in English before submission.
* Prompt (translated): "Can you just check that it is correct and translate it, because the explanations under the titles are also in French?"
* AI output: found a syntax error and a resolution typo in the EDA plotting cell (`plt.show()0`, `dpi=20`), an outdated label (`Baseline\_LogReg\_45feat`), and translated the markdown, comments and printed messages.
* Human check: all code cells were compiled; the EDA cell has to be re-executed.
* Author: Yanis

