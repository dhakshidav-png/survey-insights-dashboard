# Survey Data Insights Dashboard: Mental Health in Tech

An interactive Power BI dashboard analyzing an anonymous survey of mental health attitudes and experiences among tech workers. The dashboard shows response rates for each question, answer breakdowns by gender, and a heatmap of answers across all 21 questions.

## Dashboard Preview

![Dashboard](screenshots/dashboard.png)

## Data

- **Source:** Mental Health in Tech Survey, Open Sourcing Mental Illness (OSMI), available on Kaggle
- **Raw file:** `data/raw_survey_responses.csv` (unchanged)
- **Responses:** 1,259 raw, 1,251 after cleaning

## Key Findings

- 81.9% of respondents work at tech companies.
- 50.5% of respondents have sought treatment for a mental health condition.
- Among those who answered, 68.9% of women said they had sought treatment, compared with 45.3% of men.
- 65.1% of respondents don't know whether their employer keeps mental health care anonymous.

See `report/survey_findings_report.md` for the full findings and limitations.

## Project Structure

- `data/`: raw survey data
- `dashboard/`: Power BI report file
- `screenshots/`: dashboard screenshots
- `charts/`: saved chart images
- `report/`: findings report
- `docs/`: survey questions, cleaning log, and test report

## Tools

Power BI Desktop, Power Query, DAX, Excel (for verification), Git and GitHub

## Notes

The data is anonymous and self-reported. This project describes survey responses. It is not clinical research and does not provide medical advice.
