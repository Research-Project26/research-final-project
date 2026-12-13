# Data folder

| File | Description |
|---|---|
| `raw_survey_responses.csv` | Authorised raw export of the survey (140 responses). Input to notebook 01 only. Contains no names; timestamps are removed in the cleaned file. |
| `cleaned_anonymized_data.csv` | Cleaned analysis dataset (n = 140): sequential IDs, demographics, coded items (P01-P12 practice, K01-K12 knowledge), original answer text, knowledge and practice scores, topic scores. |
| `data_dictionary.xlsx` | Sheets: Variables, Items (wording, topic, coding), Cleaning rules. |

## Key coding rules
* Practice items (P01-P12): Never 1, Rarely 2, Sometimes 3, Often 4, Always 5. "Not Applicable" is stored as blank and left out of the practice score.
* Knowledge items (K01-K12): Strongly disagree 1, Disagree 2, Agree 3, Strongly agree 4. These are **self-rated** statements.
* Knowledge score = (mean of K01-K12 - 1) / 3 x 100. Practice score = (mean of applicable P01-P12 - 1) / 4 x 100. Both range 0-100.
* Topics (two items each): Passwords 1-2, Updates 3-4, Phishing and links 5-6, Public Wi-Fi 7-8, Antivirus 9-10, Sign-in security 11-12.
* Field group: Computing = Computer Science or Information Systems.

## Run order
Run notebooks in `analysis/` from 01 to 05. Each notebook reads `data/` and writes to `analysis/results/tables` and `analysis/results/charts`.

## Data collection
Responses were collected from 8 to 11 December 2026 (see the submission timestamps in the raw file). Timestamps are used only to check the collection period; they are not used in the analysis and are removed from the cleaned file.
