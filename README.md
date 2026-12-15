# Student Burnout Risk — AI Early-Warning Platform

A machine-learning web application that estimates a student's **burnout risk** (Low / Medium / High) from academic, lifestyle and AI-usage factors, and tells student-support staff what kind of follow-up to consider.

> **Showcase repository.** This repo presents the finished result (screenshots, features, method and results). The source code is not published.
> **Not a diagnostic tool.** The model is trained on a **synthetic** public dataset. It demonstrates a method; it must not be used to assess real people.

![Risk assessment](screenshots/risk-assessment.png)

## What it does

- **Student file** — search a student by name or ID and see their academic profile, follow-up history and key factors.
- **Live risk assessment** — answer a handful of questions about stress, motivation, study time, career clarity and AI usage. The risk estimate updates instantly as answers change.
- **Plain-language result** — risk level, estimated probability, a suggested action and the three factors that weigh the most on the result, so non-specialists can understand *why*.

![Student file](screenshots/student-file.png)

## Suggested support levels

The probability of the *High* class is mapped to a support level:

| Probability of High risk | Suggested level |
|---|---|
| ≥ 85 % | Urgent consultation |
| ≥ 75 % | Consultation recommended |
| ≥ 50 % | Keep an eye on |
| < 50 % | No concerning sign |

These thresholds are team hypotheses meant to be validated with domain experts.

## How it works

- **Two models**, trained with scikit-learn on a public synthetic Kaggle dataset of 15,000 students:
  - *Part 1* — burnout level (3 classes) from 26 features.
  - *Part 2* — likelihood that the student will seek counselling, from 27 features.
- Models are serialized in **MLflow** format and served through a **REST API** (Flask, Pydantic validation, Gunicorn).
- The whole application ships as a **Docker** image: one command to run it anywhere.
- Single-page web interface with live recomputation of the prediction.

## Results (held-out test set)

| Metric | Target | Result |
|---|---|---|
| Part 1 — macro F1 | ≥ 0.65 | 0.641 |
| Part 1 — recall, High class | ≥ 0.70 | 0.667 |
| Part 1 — false alerts, High class | ≤ 35 % | 30.1 % ✓ |
| Part 1 — accuracy | baseline 36 % | 63.5 % |
| Part 2 — F1, "yes" class | ≥ 0.62 | 0.599 |
| Part 2 — recall / precision | — | 0.731 / 0.508 |
| Part 2 — accuracy | baseline 71 % | 72.1 % |

Not every target was reached, and that is reported as is. Part 2 mostly catches the students who would seek help, at the cost of many false alerts.

## Limitations

- The data is synthetic, so the results demonstrate a method, not real-world performance.
- The model estimates burnout; it does not predict dropout or replace professional judgement.
- Some details in the student file (advisor, faculty, history entries) are fictitious placeholders, flagged as such in the interface.

## Tech stack

Python · scikit-learn · MLflow · Flask · Pydantic · Gunicorn · Docker · HTML/CSS/vanilla JavaScript

## Context

Team project (Team 6) for the deployment milestone of an applied machine-learning course at Collège La Cité, Ottawa.

## Contact

Oeudire Doli — [GitHub](https://github.com/oeudiredoli-dev) · [LinkedIn](https://www.linkedin.com/in/oeudire-doli-ab697825a)
