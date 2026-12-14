# Why Software Work Gets Stuck

### What 727,282 Jira tickets reveal about slow, wasted and stuck work

![Python](https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Gradient%20Boosting-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![PowerPoint](https://img.shields.io/badge/PowerPoint-27%20slides-D24726?logo=microsoftpowerpoint&logoColor=white)

---

## Overview

This project analyzes a large Jira issue-tracking dataset (**727,282 tickets from 204 software projects**, 108 columns) to understand why some work takes so long, where effort ends with no result, and whether stuck tasks can be spotted early.

The analysis is done in Python (pandas, matplotlib) in a Jupyter notebook, with a gradient boosting model (scikit-learn) to test how much of the slowness can be explained by ticket signals. The findings are presented in a 27-slide deck that pairs each problem with a proposed fix.

## Dataset

The analysis uses the **Itemlet dataset**, a public, feature-engineered collection of Jira issues from 204 open-source projects across 19 domains (727,282 tickets, 108 variables per ticket), published by researchers at Wrocław University of Science and Technology.

- **Download:** [https://zenodo.org/records/19411554](https://zenodo.org/records/19411554) (`itemlet_dataset.csv`)
- **License:** CC BY 4.0
- **Citation:** *Itemlet Dataset: A Multi-project, Multi-domain, and Feature-engineered Dataset for Empirical Software Engineering*, Zenodo, 2026, v1.0.0.

The file is about 438 MB, so it is not stored in this repository.

## Business Questions

1. **Why does some work take so long, and why is it so unpredictable?**
2. **Where does effort end with no result?** (duplicates, won't fix, old open tasks)
3. **Which tasks are likely to get stuck, and can we spot them early?**

## Key Findings

### 1. Slow, unpredictable work

- The typical finished task takes **21 days** (median), but the average is **199 days**. A long tail of very slow tasks pulls the average up, and the slowest 10% take more than **537 days**.
- **43%** of finished tasks took longer than 30 days.
- Six warning signs all point the same way. Median time to finish compared with tasks without the sign:

| Warning sign | Median days | Comparison | Slower by |
|---|---|---|---|
| 8+ comments | 55 | 14 (no comments) | **3.9x** |
| Blocked by another issue | 58.1 | 20.7 | **2.8x** |
| Reopened | 53.7 | 20.7 | **2.6x** |
| No owner (29% of finished tasks) | 42.1 | 17.9 | **2.4x** |
| 4+ hand-offs | 36 | 17 (no hand-offs) | **2.1x** |
| Not in a sprint | 26.8 | 18.1 | **1.5x** |

- Story point estimates are only weakly linked to real time (correlation **0.30**), so they are a rough guide to effort, not a schedule.

### 2. Effort with no result

- **97,379 tickets (13.4%)** are still open, with a median age of **835 days**. **43%** of the open backlog is more than a year old.
- Old open work is concentrated in certain projects, for example **Bahmni (39%)** and **Accumulate (32%)**.
- **16%** of resolved tickets ended with no real result, and **duplicates** are the largest single group at **4.9%**.

### 3. Tasks that get stuck

- The priority label does **not** reliably rank tasks by speed: Low priority tasks (19.9 days) finish faster than Medium ones (23.3 days).
- The dataset's own **effort risk category** works well: Very High Risk tasks take **73 days** vs **16 days** for Low Risk.
- A gradient boosting model explains about **42%** of the variation in time to finish, with a typical error of **16 days**. That makes it useful for flagging slow tickets, not for promising exact dates.
- The most important signals are how many people updated a ticket and which project it belongs to, ahead of the priority label.

### Proposed fixes (from the deck)

| Problem | Proposal |
|---|---|
| Slow work | Require an owner before work starts, review blocked tasks weekly, define "done" clearly |
| Wasted effort | Search for duplicates before creating tickets, review the backlog monthly, ask for a clear goal and steps to reproduce |
| Stuck tasks | Flag blocked, ownerless, 8+ comment and Very High Risk tasks, review them weekly, retrain the model quarterly |

These are proposals. The data shows links, not causes, so each fix should be tested and re-measured.

## Method

1. **Load:** read only the needed columns, since the dataset file is about 438 MB.
2. **Convert:** cycle time is stored in hours and is divided by 24 to get days.
3. **Filter:** keep finished tickets with a valid, non-negative time to finish (**600,256 tickets, 83%**).
4. **Compare:** group by each warning sign and compare **median** days. Medians are used because averages are distorted by the long tail.
5. **Model:** train a `HistGradientBoostingRegressor` on 75% of finished tickets using 19 ticket signals, and test on the unseen 25%. The model predicts on a log scale because task times are very skewed. Feature importance is measured with permutation importance on a 20,000-ticket sample.

## Repository Structure

```
Portfolio_Project_2/
├── Code/
│   ├── jira_insights.ipynb      # Full analysis with saved outputs and charts
│   ├── requirements.txt         # Python libraries
│   └── itemlet_dataset.csv      # Dataset (not included in the repo, see below)
├── Presentation/
│   └── jira_class_presentation.pptx   # 27-slide presentation
└── README.md
```

## How to Run

1. Clone the repository, download `itemlet_dataset.csv` from [Zenodo](https://zenodo.org/records/19411554) and place it in the `Code/` folder next to the notebook.
2. Install the libraries:

```bash
pip install -r Code/requirements.txt
```

3. Open `Code/jira_insights.ipynb` and run the cells from top to bottom. Each section has a **Check:** note with the expected result so you can verify your output.

The notebook already contains the outputs from a full run, so the results can be read on GitHub without re-running anything.

**Requirements:** `pandas`, `numpy`, `matplotlib`, `scikit-learn`, `jupyter`

## Limitations

- **Finished tickets only:** speed numbers describe finished work, so recent years can look faster than they really are.
- **Patterns, not causes:** for example, some projects may never assign owners, which can explain part of the gap.
- **No cost data:** very few tickets record hours worked, so the data cannot say anything about cost.
- **Early warning, not day-one prediction:** comments, reopens and hand-offs build up while work happens, so the model works during the work, not at ticket creation.

## Next Steps

- Test each proposed fix in one project and re-measure against the baselines.
- Find out why some projects never assign owners.
- Retrain the model each quarter on new data.
- Add hours-worked data so waste can be measured in cost.

## Tools

Python (pandas, NumPy, matplotlib) · scikit-learn · Jupyter Notebook · PowerPoint

## Author

**Ateeb Aslam** - Software Engineering student, COMSATS University Islamabad, Lahore Campus
Data Analytics Course, Cohort 33 · Portfolio Project 2

[Portfolio](https://ateebaslam.netlify.app) · [GitHub](https://github.com/Ateeblj)
