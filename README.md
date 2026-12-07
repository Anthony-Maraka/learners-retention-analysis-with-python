# Learner Retention Analysis: Where Should We Focus to Keep Learners?

An end-to-end data analytics project in Python and pandas that explores, cleans and analyses 652 learner enrolment records to answer one business question:

> **Too many learners leave our courses before they finish. Where should we focus effort to keep them: particular courses, particular cohorts, or the kind of device learners have?**

The project covers the full workflow: data exploration, data cleaning, analysis, and an executive presentation for decision makers.

---

## Key Findings

Rates below use the **412 learners who have an outcome** (304 completed + 108 dropped). The 240 learners still active are excluded because their outcome is not yet known.

| Measure | Result |
|---|---|
| Enrolments analysed | 652 |
| Completed / Dropped / Active | 304 / 108 / 240 |
| **Overall dropout rate** | **26.2%** (108 of 412) |
| Overall completion rate | 73.8% |

**1. Course is the clearest lever.** Dropout ranges from 15.5% to 31.6% across courses.

| Course | Dropout rate |
|---|---|
| Power BI | 31.6% |
| Statistics | 31.6% |
| SQL | 31.5% |
| Python | 25.8% |
| Data Storytelling | 20.3% |
| Excel | 15.5% |

**2. Cohort differences are modest.** Cohorts 1 to 5 sit between 26% and 28%. Cohort 6 is lowest at 21.2%.

**3. Device alone does not explain dropout.** Own-laptop learners drop out most (28.9%), shared-laptop learners 25.7%, and phone-only learners least (22.9%).

**4. A few course and device pairings stand out, but on small numbers.**

| Course and device | Dropout rate | Learners with an outcome |
|---|---|---|
| Python, phone only | 55.6% | 9 |
| Power BI, own laptop | 50.0% | 16 |
| SQL, shared laptop | 42.1% | 19 |
| Statistics, own laptop | 39.4% | 33 |

These pairings rest on 9 to 33 learners each, so they are leads to investigate rather than firm conclusions.

---

## Business Implications and Recommendations

1. **Review Power BI, Statistics and SQL first.** These three courses lose about 31.5% of learners who reach an outcome, against 26.2% overall.
2. **Investigate the highest-risk pairings.** Find out why Python on phone only, Power BI on own laptop and SQL on shared laptop lose 42% to 56% of learners.
3. **Learn from what works.** Identify what Excel (15.5% dropout) and Cohort 6 (21.2%) do differently, then test it in the weaker courses.
4. **Re-run when active learners finish.** 240 learners are still active. Refresh the figures once their outcomes are known, before making larger changes.

---

## Dataset

**Source file:** `Datasets/enrolment_records.csv` (raw) and `Datasets/enrolment_records_clean.csv` (cleaned)
**Size:** 652 rows and 9 columns, with registrations from 26 March 2025 to 30 March 2026 across six cohorts.

| Column | Description |
|---|---|
| `learner_id` | Learner identifier. The same ID can appear more than once, because a learner can enrol in more than one cohort or course |
| `registration_date` | Date the learner registered |
| `cohort` | Intake cohort (Cohort 1 to Cohort 6) |
| `course` | Course taken: Excel, SQL, Power BI, Python, Statistics or Data Storytelling |
| `age` | Learner age in years |
| `attendance_percent` | Attendance as a percentage |
| `assessment_score` | Assessment score |
| `status` | Enrolment status: Active, Completed or Dropped |
| `device_access` | Device the learner has: Own laptop, Shared laptop or Phone only |

---

## Project Workflow

### 1. Explore the data
**Notebook:** `exploring_enrolment_records_with_pandas_Anthony.ipynb`

A first look at structure, data types, missing values, duplicates, ranges and category labels. Issues found:

- 12 duplicate rows
- Missing values: 5 in `course`, 2 in `age`, 2 in `attendance_percent`, 10 in `assessment_score`, 44 in `device_access`
- Inconsistent cohort labels (18 variants for 6 cohorts, such as `C5` and `cohort 3`)
- Inconsistent status labels (12 variants for 3 statuses, such as `Ongoing`, `Drop out`, `COMPLETED`)
- Impossible values: an age of 150 and -1, attendance of -5 and 120, and an assessment score of 999

### 2. Clean the data
**Notebook:** `enrolment_cleaning.ipynb`

| Issue | Treatment |
|---|---|
| Cohort labels | Trimmed, standardised case, and mapped variants (`C1`, `cohort 1`) to `Cohort 1` to `Cohort 6` |
| Status labels | Mapped to three values. `Ongoing` is treated as `Active`, and `Drop out` as `Dropped` |
| Registration dates | Converted to datetime. No invalid dates were found |
| Assessment score of 999 | Treated as an outlier and replaced with the median, because the mean (85.6) was pulled far above the median (64.75) |
| Missing `age` (2) | Filled with the mean, because the mean (31.5) and median (31.0) were almost identical |
| Missing `attendance_percent` (2) | Filled with the median |
| Missing `assessment_score` (10) | Filled with the mean |
| Missing `course` (5) and `device_access` (44) | Labelled `unknown` rather than guessing |
| Repeated `learner_id` values | Not treated as duplicates, since one learner can take several courses |

The cleaned dataset is saved as `Datasets/enrolment_records_clean.csv`, leaving the raw file untouched.

### 3. Analyse and compare
**Notebook:** `Analysing_enrolment_records_with_pandas.ipynb`

- Counts learners by status and calculates completion and dropout rates among learners with an outcome
- Compares dropout rates by **course**, **cohort**, **device access**, and **course and device together** using pandas `crosstab`

### 4. Present the results
**Deliverable:** an 8-slide executive deck (`Learner_Retention_Executive_Deck.pptx` and `.pdf`) covering the business objective, KPIs, trends, implications and recommendations.

---

## Repository Structure

```
.
├── Datasets/
│   ├── enrolment_records.csv                 # raw data
│   └── enrolment_records_clean.csv           # cleaned data
├── exploring_enrolment_records_with_pandas_Anthony.ipynb
├── enrolment_cleaning.ipynb
├── Analysing_enrolment_records_with_pandas.ipynb
├── Learner_Retention_Executive_Deck.pptx
├── Learner_Retention_Executive_Deck.pdf
└── README.md
```

---

## How to Run

1. Clone the repository and open the folder.
2. Install the requirements:
   ```bash
   pip install pandas jupyter
   ```
3. Start Jupyter and run the notebooks in this order:
   ```bash
   jupyter notebook
   ```
   1. `exploring_enrolment_records_with_pandas_Anthony.ipynb`
   2. `enrolment_cleaning.ipynb` (writes `Datasets/enrolment_records_clean.csv`)
   3. `Analysing_enrolment_records_with_pandas.ipynb`

The notebooks read from the `Datasets/` folder using relative paths, so run them from the project root.

---

## Tools

- **Python** and **pandas** for exploration, cleaning and analysis
- **Jupyter Notebook** for documented, reproducible analysis
- **PowerPoint** for the executive presentation

---

## Limitations and Next Steps

- **Dropout is measured only among learners with an outcome.** The 240 active learners are excluded, so rates will change as they finish.
- **Small groups.** Course and device pairings rest on 9 to 33 learners, so treat them as leads to investigate.
- **The analysis shows where dropout is concentrated, not why.** Exit reasons or the week a learner stopped attending would help explain it.
- **Data quality items to revisit in the cleaning notebook:**
  - The 12 duplicate rows are identified, but the result of `drop_duplicates()` is not assigned back, so they remain in the cleaned file.
  - The correction of the age of 150 is run after the cleaned file is exported, so the export should be re-run. Ages of -1 and 0 and attendance values below 0 or above 100 also remain.
  - `learner_id` values repeat with different details, so rows are treated as enrolments rather than unique learners.

---

## Author

**Anthony Maraka**, Data Analyst
