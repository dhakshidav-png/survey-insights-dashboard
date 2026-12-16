# Survey Questions

The survey has 27 columns in the raw file. Of these, 21 are survey questions that were unpivoted into `Question` and `Answer` in Power BI. The rest are respondent details or the timestamp.

Question wording below is a short summary. Check it against the original OSMI survey before submitting.

## Respondent details (not unpivoted)

| Column | Description | Answer type |
|---|---|---|
| Timestamp | Date and time of response | Date |
| Age | Respondent's age | Number (cleaned to 18 to 80) |
| Gender | Gender, as typed by respondent | Free text (grouped into Male, Female, Other) |
| Country | Country of residence | Text |
| state | US state, if applicable | Text (blank for non-US) |
| comments | Optional open-text comments | Text (removed from dashboard) |

## Survey questions (unpivoted into Question and Answer)

| Column | Description | Answer options |
|---|---|---|
| self_employed | Are you self-employed? | Yes, No, Not answered |
| family_history | Do you have a family history of mental illness? | Yes, No |
| treatment | Have you sought treatment for a mental health condition? | Yes, No |
| work_interfere | If you have a mental health condition, does it interfere with work? | Never, Rarely, Sometimes, Often, Not answered |
| no_employees | How many employees does your company have? | 1-5, 6-25, 26-100, 100-500, 500-1000, More than 1000 |
| remote_work | Do you work remotely at least 50% of the time? | Yes, No |
| tech_company | Is your employer primarily a tech company? | Yes, No |
| benefits | Does your employer provide mental health benefits? | Yes, No, Don't know |
| care_options | Do you know your employer's mental health care options? | Yes, No, Not sure |
| wellness_program | Has your employer discussed mental health as part of a wellness program? | Yes, No, Don't know |
| seek_help | Does your employer provide resources to seek help? | Yes, No, Don't know |
| anonymity | Is anonymity protected if you use mental health resources? | Yes, No, Don't know |
| leave | How easy is it to take leave for a mental health condition? | Very easy, Somewhat easy, Somewhat difficult, Very difficult, Don't know |
| mental_health_consequence | Would discussing a mental health issue with your employer have negative consequences? | Yes, No, Maybe |
| phys_health_consequence | Would discussing a physical health issue with your employer have negative consequences? | Yes, No, Maybe |
| coworkers | Would you be willing to discuss a mental health issue with coworkers? | Yes, No, Some of them |
| supervisor | Would you be willing to discuss a mental health issue with your supervisor? | Yes, No, Some of them |
| mental_health_interview | Would you bring up a mental health issue in a job interview? | Yes, No, Maybe |
| phys_health_interview | Would you bring up a physical health issue in a job interview? | Yes, No, Maybe |
| mental_vs_physical | Does your employer treat mental health as seriously as physical health? | Yes, No, Don't know |
| obs_consequence | Have you heard of or observed negative consequences for coworkers with mental health conditions? | Yes, No |

## Notes

- Blank answers in the raw file are stored as "NA" text. They were replaced with "Not answered" during cleaning.
- The Answer column in Power BI mixes answers from all questions, such as "1-5" from `no_employees`. Always filter by Question before reading an Answer value.
