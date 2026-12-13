# Cybersecurity Awareness Among AAU Undergraduates

This is our group research project at Addis Ababa University. We surveyed undergraduate students about how much they think they know about cybersecurity and how safely they actually behave online. We also looked at whether the two are related, and whether scores differ by year of study, gender and field of study.

We used an online questionnaire (Google Forms). The pilot ran from 5 to 7 December 2026 with 17 students, and the main survey ran from 8 to 11 December 2026. We got 140 valid responses and removed none. Students were recruited through quota sampling and convenience recruitment, so the results describe our sample only and not all AAU students.

## Folder structure

```
research-final-project/
├── proposal/        approved research design
├── instruments/     final questionnaire and where its questions came from
├── pilot-study/     pilot report and the changes we made
├── data/            raw export, cleaned dataset, data dictionary
├── analysis/        notebooks 01 to 05, with saved tables and charts
├── report/          final report, results section, contribution statement, AI usage declaration
├── presentation/    final slides
├── meeting-notes/   group meeting notes
├── references/      reference list (APA 7th)
└── README.md
```

## Software and data

We used Python with Jupyter Notebook (pandas, numpy, scipy, statsmodels, matplotlib) and Google Forms.

The data is our own survey data. No outside dataset was used.

- `data/raw_survey_responses.csv`: the raw export (140 responses, no names or emails)
- `data/cleaned_anonymized_data.csv`: the cleaned dataset used for analysis
- `data/data_dictionary.xlsx`: what each variable means and how answers were coded

## Group members and roles

- Noel Anteneh: research design and coordination. Finalized the proposal and methodology, defined the research questions, objectives, population and sampling, and handled meeting notes and coordination.
- Kaleab Abebe: questionnaire and pilot study. Developed and finalized the questionnaire, ran the pilot study and documented the feedback.
- Kaleb Jemberu: data collection and management. Shared the Google Form, monitored and collected responses, and organized and transferred the dataset.
- Yeamlack Sisay: data analysis and results. Cleaned the data, ran the statistical analysis, made the charts and tables, and wrote the Results section.
- Samuel Ashenafi: discussion, report and presentation. Wrote the discussion, conclusions and recommendations, compiled the final report and prepared the slides.

Everyone helped review the final report, references, contribution statement and AI usage declaration.

## How to reproduce the analysis

1. Install Python and Jupyter, then run `pip install pandas numpy scipy statsmodels matplotlib jupyter`.
2. Open the notebooks in `analysis/` and run them in order, from `01_data_cleaning.ipynb` to `05_relationship_and_comparison.ipynb`.
3. Each notebook reads from `data/` and saves its tables and charts in `analysis/results/`.

The scoring and coding rules are explained in `data/README.md`.

## Contribution statement and AI usage

The one-page contribution statement and the AI usage declaration are both in `report/`.

## Ethics

Taking part was voluntary and students gave consent first. We did not collect names, emails or passwords, and we did not send any real phishing messages. Responses are used only for this academic project.
