# Beginner EDA Practice Exercises

A short, focused workbook on the standard "data problems" checklist in EDA, practiced against a small, deliberately messy synthetic customer dataset.

## Tasks

1. **Initial Data Inspection** — shape, dtypes, first look
2. **Missing Values** — detection and counting
3. **Duplicate Rows** — detection and removal
4. **Wrong Data Type** — e.g. a numeric column containing the string `"unknown"`
5. **Invalid Values** — e.g. negative ages, impossible values like age 135
6. **Inconsistent Categories** — inconsistent city name spellings/casing
7. **Outliers** — detection, with an optional visualization
8. **Class Imbalance** — checking churn class counts and percentages

**Final Challenge:** clean the complete dataset by applying every fix above in sequence, followed by reflection questions on why each problem matters for downstream modeling.

## Contents

```
notebooks/Omar_Beginner_EDA_Practice_Exercises_Student.ipynb
```

No external dataset — the practice dataset (10 rows with intentional data-quality issues) is defined inline.

## Tech stack

`pandas`, `numpy`

## Running it

```bash
pip install pandas numpy
jupyter notebook "notebooks/Omar_Beginner_EDA_Practice_Exercises_Student.ipynb"
```
