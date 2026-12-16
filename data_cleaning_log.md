# Data Cleaning Log

**Source file:** `data/raw_survey_responses.csv` (unchanged)
**Tool:** Power BI Power Query

## Summary

| Step | Rows or columns affected |
|---|---|
| Raw rows | 1,259 |
| Rows removed (invalid age) | 8 |
| Rows after cleaning | 1,251 |

## Steps

1. **Age outliers removed.** Kept ages 18 to 80. Removed 8 rows with invalid values: -29, -1726, -1, 5, 8, 11, 329, and 99999999999.

2. **Gender standardized.** The Gender column had 49 different spellings. A custom column, `Gender_Clean`, groups them into:
   - Female: "f", "female", "woman", "femail", "femake", and variants containing "fem" or "woman"
   - Male: "m", "male", "man", and variants containing "male" or "man", such as "cis male" and "male-ish"
   - Other: all remaining responses, such as "Agender," "Enby," "non-binary," "queer," and "All"

   Final counts: Male 986, Female 251, Other 14.

3. **Blank answers labeled.** Blank answers in the raw file are stored as "NA" text.
   - `work_interfere`: 264 blanks in the raw file (262 after age cleaning), replaced with "Not answered."
   - `self_employed`: 18 blanks, replaced with "Not answered."
   - "NA" replaced with "Not answered" in all other survey question columns.

   These blanks are expected: `work_interfere` only applies to respondents with a mental health condition, and the survey didn't require answers.

4. **State left blank.** 513 blank values in `state` (after age cleaning) were kept. Non-US respondents have no state. A small number of US respondents also left it blank. Not filled.

5. **Comments removed.** The `comments` column had 1,095 blank values out of 1,259 rows and isn't used in the dashboard. The raw file still contains it.

6. **Duplicates checked.** No fully duplicate rows were found. Some respondents share the same timestamp to the second, but their answers differ, so these rows were kept.

7. **Dates converted.** `Timestamp` converted to Date/Time and a `Year` column added. Year counts after cleaning: 2014 (1,182), 2015 (68), 2016 (1).

8. **Unpivoted survey questions.** 21 question columns were unpivoted into `Question` and `Answer`, with `ResponseID` kept to count unique respondents. This produces 26,271 answer rows (1,251 × 21).

9. **Response ID added.** An index column, `Respond_id`, was used to count unique respondents.
