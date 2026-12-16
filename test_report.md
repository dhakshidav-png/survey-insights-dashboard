# Test Report

This report records the accuracy checks for the dashboard. Each check compares the raw data in Excel with the Power BI result.

## Row counts

| Check | Excel result | Power BI result | Match |
|---|---|---|---|
| Raw rows (`=COUNTA(A:A)-1`) | 1,259 | Not applicable | Expected |
| Respondents after cleaning (Total Respondents) | 1,251 | 1,251 | Yes |
| Answer rows (Total Responses, no slicer) | 26,271 | 26,271 | Yes |

## Question checks

| Check | Excel formula | Excel result | Power BI result | Match |
|---|---|---|---|---|
| tech_company = Yes | `=COUNTIF(range,"Yes")` on cleaned rows | About 1,025 | Record from card or table | Record |
| treatment = Yes | `=COUNTIF(range,"Yes")` on cleaned rows | About 632 (50.5%) | Record from Yes Count | Record |
| work_interfere = Not answered | `=COUNTIF(range,"Not answered")` | 262 | Record from Not Answered Count | Record |
| self_employed = Not answered | `=COUNTIF(range,"Not answered")` | 18 | Record from Not Answered Count | Record |

**How to fill in the "Record" rows:** In Power BI, filter the Question slicer to the question, then read the Yes Count or Not Answered Count card. Enter the value and mark Yes if it matches the Excel result.

## Percentage checks

| Check | Expected | Result | Match |
|---|---|---|---|
| Response % for one question adds to 100% | 100% | Record from table visual | Record |
| Yes % + No % = 100% for treatment (ignoring Not answered) | 100% | Record | Record |

## Dashboard checks

| Check | Result |
|---|---|
| Question slicer updates donut and stacked bar | Pass / Fail |
| Gender slicer updates donut and stacked bar | Pass / Fail |
| Bar chart and heatmap ignore Question slicer | Pass / Fail |
| "NA" text no longer appears in Answer list | Pass / Fail |
| No "Not answered" errors in measures | Pass / Fail |

## Issues found and fixed

- **"NA" text not replaced at first.** The blanks were stored as "NA" text, so the initial blank-replacement step missed them. Fixed by replacing "NA" with "Not answered" in each question column.
- **Card showing 100%.** Response % with no question selected always totals 100%. Expected behavior; use the Question slicer for meaningful values.
- **Measure table names.** Early measures referenced `survey`, but the table was named `raw_survey_responses`. Fixed by renaming the table or updating the formulas.
