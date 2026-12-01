# Religion in Europe, 2036: Spain

Homework for Sociology (Religion in Europe, 2036). Author: Скрипнки Софія

## Contents
- `religion_2036.ipynb`: executed notebook (believing, belonging, practice by cohort and wave; forecast; back-cast)
- `results/`: charts (`cohorts.png`, `backcast.png`, `forecast_2036.png`) and tables (`TABLES.md`)
- `SCENARIO.md`: one-page scenario for a general reader
- `MY_FORECAST.md`: my own forecast (last commit)
- `AI_log.md`: AI-use log

## Data
- EVS Trend File 1981-2017, ZA7503, version 3.0.0, doi:10.4232/1.14021 (GESIS)
- WVS Trend File 1981-2022, version 4.1 (WVSA), file `Trends_VS_1981_2022_Stata_v4_1.dta`

Spain has 10 surveys between 1981 and 2017 (5 EVS, 5 WVS). The data are not redistributed here.

## Measures
- **Believing:** God is important in one's life, 6-10 on a 1-10 scale (F063). The yes/no question "believe in God" (F050) was not asked in WVS 2007, so the importance measure has more waves. The alternative measure is in `results/TABLES.md`/the notebook.
- **Belonging:** belongs to any denomination (F025, F024 as fallback).
- **Practice:** attends services at least monthly (F028, codes 1-3).

## Method
Weighted logistic regression: logit(P) = a + b*birth year + c*survey year. Four scenarios (period change stops or continues; cohort trend continues or levels off), respondent bootstrap and survey-to-survey noise. The range is the 10th-90th percentile. Back-cast: each survey is predicted using only earlier surveys.

## Data quality note
In WVS 2000 (Spain) the belonging measure came out at 100% in every cohort. "No denomination" appears to be stored as a missing value there, so I dropped this survey for belonging. Without this step the belonging forecast range was 4-98%, which is meaningless.

## Limitations
- Age effects are assumed to be zero; age, period and cohort cannot be fully separated.
- EVS and WVS differ in design, which may look like real change (for example, the rise in believing in 2017).
- Without a population projection, the 2036 age structure is assumed to equal the 2017 survey.
- Ranges do not cover shocks (migration, institutional crises, wars).

## Run it
Put the two trend files in a Google Drive folder `religion`, open the notebook in Colab and run all cells.
