# AI-use log: Religion in Europe, 2036

**Student:** Скрипнки Софія
**Course:** Sociology, KSE (Tymofii Brik). Homework 5, «Religion in Europe, 2036»

## 1. Tool, tier, date
- **Tool:** Claude (configured model: claude-sonnet-5-5)
- **Tier:** free plan
- **Date:** 1 December 2026 (Kyiv time, 16:27–23:15), one continuous chat
- Note: the assignment says the free version of Gemini is sufficient; I used Claude.

## 2. Exact prompts (copy-pasted, in order)

**Prompt 1**
```
мені треба виконати це завдання Tomorrow’s practical (Thursday, 26 November) is dedicated to a new homework assignment. It is MANDATORY for everyone. It was introduced in the lecture on 23 November as a bonus; it is now a regular homework assignment that counts towards your grade. Also, tomorrow you can work at home or in class. It’s your own time to work on it. You don’t have to be in the classroom or on Zoom. Please take your time to work on the assignment. You can come to the room and work there if you wish.

HOMEWORK: «Religion in Europe, 2036» (individual)

Question: what will religion in Europe look like in 2036 — who will believe, who will belong, and who will practise?

Data: the joint EVS/WVS file (free after registering with GESIS or WVSA). Choose one European country other than Poland with at least three survey waves.

What you build:
1. A small system (code or notebook) that calculates believing, belonging and practice by birth cohort and by wave.
2. A forecast of each of the three dimensions to 2036, with a range (not a single number).
3. A self-test: use your system to «predict» a past wave you already have (a back-cast) and show how close it gets.
4. A one-page scenario for a general reader: what religion in your country will look like in 2036, and why.
5. YOUR OWN FORECAST — AT THE END. After you have finished the analysis, write in your own words your forecast for 2036 for the three dimensions (believing, belonging, practice): 5–7 lines, with your reasons. Save it as MY_FORECAST.md and commit it to your repository as your last step.

AI-use log (required), with four elements:
- tool, tier and date;
- your exact prompts, verbatim;
- what you did with the AI’s output, and why;
- at least one claim checked against a named source.
The free version of Gemini is sufficient.

Timing:
- Start: Thursday, 26 November, 9:00 (the practical that day is independent work on this assignment).
- Deadline: Thursday, 3 December, 12:00 (noon), Kyiv time.
- Late work: up to 3 days late with a 50% penalty, as in the syllabus.

HOW TO SUBMIT — IMPORTANT, please follow exactly:
1. Create your OWN GitHub repository (personal, not your group’s). Make it public so that I can open it without an invitation.
2. Put everything in it: the code/notebook, the results (tables and charts), the one-page scenario, MY_FORECAST.md, and the AI-use log (for example, as AI_log.md).
3. Send me a separate email (a new message, not a reply to this one) to tbrik@kse.org.uawith:
- Subject: Sociology HW Religion 2036 – First name Last name
- Body: the link to your repository.
Submissions are collected automatically from these emails. A repository I have not received by email, or an email without a link, will not be counted.

Grading: out of 20, using the same rubric as all homework (task achieved, AI-use log, presentation of results, interpretation). It counts as the fifth main homework assignment.

A change to the final grade: I listened to our discussions in class and decided to reduce the weight of the final group project. Previously the final group project was worth 60 points and homework 40. Now the final group project is worth 50 points and homework 50: the five main homework assignments give 10 points each. For every student, the higher result under the old and the new rules counts, so no one will lose points because of this change. I will send the updated syllabus separately.

The rest of the course stays as planned:
- 1, 3 and 4 December: the last lectures and practicals (gender, national identities, migration);
- 7, 11 and 14 December: group presentations of your final projects.

Tymofii
```
(The pasted email also included the sender's signature and a list of his publications; omitted here only to save space.)

**Prompt 2**
```
ти впевнений що дав правильн уінструкцію та посилання
```
**Prompt 3**
```
перечитай ще раз завдання та напиши мені точно та зрозуміло що скачати т азробити
```
**Prompt 4**
```
мені здається що щось не так. я зареєструвалась на gesis, але я не зовсім не розумію твою логіку дій та сенс у всьому цьому. переглянь ще раз завдання та подумай уважно
```
**Prompt 5**
```
* Stata: EVS_WVS_Joint_v5.0 Stata а оце може підійти?
```
**Prompt 6**
```
я завантажила (EVS Trend File 1981-2017 таWVS Trend File, що далі
```
**Prompt 7** (with a quoted excerpt of the previous answer attached)
```
напиши для укр інтерфейсу
```
**Prompt 8** (with a quoted excerpt attached)
```
а у мене такого нема. хоча я створила в гугл диск папку `religion`
```
**Prompt 9** (screenshot of an AssertionError in Colab attached)
```
щось не так
```
**Prompt 10**
```
а оце не воно `[ZA7503_EVS_WVS_Merge_Syntax_stata.zip (Dataset) 68.72 KB](https://search.gesis.org/research_data/ZA7503#)?
```
**Prompt 11**
```
так тут https://search.gesis.org/research_data/ZA7503 не маєEVS Trend File 1981-2017 щоб скачати
```
**Prompt 12**
```
ну
```
**Prompt 13** (screenshot of the GESIS «Download datasets» window attached; no text)

**Prompt 14**
```
скачала
```
**Prompt 15**
```
всьо получилось
```
**Prompt 16**
```
а завантажити як в .py чи  .ipynb
```
**Prompt 17**
```
https://colab.research.google.com/drive/1Juo9ddYEIJjxr3o9l63hjxHmg_gesePj?usp=sharing ось
```
**Prompt 18** (executed notebook `religion_2036-2.ipynb` attached; no text)

**Prompt 19** (with a quoted excerpt attached)
```
я завантажила цей файл в `religion` проте не розумію що робити далі
```
**Prompt 20** (executed notebook `religion_2036-3.ipynb` attached; no text)

**Prompt 21** (executed notebook `religion_2036_v2-2.ipynb` attached; no text)

**Prompt 22**
```
зроби це все
```
**Prompt 23** (the course slides «AI-Log-Student-Guide.pptx» attached)
```
встав куди треба мої ініциали "Скрипнки Софія". та мзроби лог по цим вимогам з перзентації. та мені треба на гітхаб опублікувати оцей файл "Religion2036finalrepo"?
```

## 3. What I did with the AI's output, and why

| AI output | What I did | Why |
|---|---|---|
| Analysis notebook (variable coding, cohort tables, logistic cohort + period model, back-cast, forecast ranges) | **Used, after running it myself** in Google Colab on the real data and sending the printed results back for checking | It covers the three required parts. I did not change the model; I checked its output against the data (see the next rows) |
| First download advice: the «Joint EVS/WVS» file and later the merge syntax | **Rejected** | I read the file descriptions on GESIS: the Joint file has only one wave per programme (EVS 2017, WVS7), and the merge syntax contains no survey answers. The assignment needs three or more waves, so I downloaded the EVS Trend File (ZA7503, `.dta`) and the WVS Trend File instead |
| Results for Spain | **Edited the method after finding an error.** In WVS 2000 «belonging» was 100% in every cohort and the 2036 range was 4–98% | An implausible value made the forecast meaningless. The AI added a check that drops such a survey for this one dimension; I kept it because the rest of the data is intact, and explained the decision in the README |
| Choice of belief measure (God important, 6–10) | **Kept** | The yes/no «believe in God» question was not asked in WVS 2007, so the importance measure has more waves. The alternative measure is reported next to it |
| Draft of the one-page scenario and the README | **Edited** and checked every number against the notebook output and `results/TABLES.md` | Numbers in the text must match what the code produced |
| `MY_FORECAST.md` | **Written by me without AI**, as the last commit | The assignment requires my own forecast |

## 4. One claim checked against a named source

- **Claim by the AI:** in the EVS Trend File, variable F028 («How often do you attend religious services») uses codes 1 = more than once a week, 2 = once a week, 3 = once a month, so «at least monthly» means codes 1–3.
- **Source:** GESIS, *EVS Trend File 1981-2017 – Variable Report* (ZA7503, v3.0.0), variable F028: https://access.gesis.org/dbk/71022
- **Result:** the codebook lists 1 = «More than once a week», 2 = «Once a week», 3 = «Once a month», 4 = only on special holy days, up to 8 = never. The AI's claim is **correct**, and my coding of «practice» (codes 1–3) is right.

**Second claim checked:** the AI said the *Joint EVS/WVS 2017-2022* file contains only one wave from each programme. Source: GESIS, «Joint EVS/WVS 2017-2022 dataset» page (https://www.gesis.org/en/european-values-study/data-and-documentation/joint-evs/wvs-2017-2022-dataset): it combines EVS 2017 and WVS7 only. **Correct**, so the file could not be used.

## 5. Connection to the course
The task applies the week's topic (religion and secularization in Europe). It uses the idea of cohort replacement, the distinction between believing, belonging and practising (the «believing without belonging» debate), and the limits of survey data across programmes (EVS vs WVS).
