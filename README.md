# Student Pass/Fail Predictor - AI-239 Project 2

Team Z: Zain Islam (2025-AI-388), Raja Ahmad Kamal (2025-AI-427), Zohaib Laeeq (2025-AI-414)
UET Lahore, Programming for AI (Fall 2026)

Predicts whether a student will Pass or Fail from attendance %, previous marks,
and study hours/day, with a pass probability.

Live demo: https://student-pass-fail-pipeline.vercel.app

## How it works

- `main.py` generates 200 synthetic students (seed 42): attendance 30-100,
  marks 20-100, study hours 0-10.
- Score = attendance x 0.4 + marks x 0.5 + study hours x 2 (+ noise);
  Pass if score > 55.
- Pipeline (scikit-learn): SimpleImputer -> StandardScaler -> LogisticRegression,
  tuned with GridSearchCV (5-fold CV, C in {0.01, 0.1, 1, 10}).
- `app.py` is a simple Flask web app (Flask only) using the same score rule,
  deployed on Vercel via `vercel.json`.

## Run

```bash
pip install pandas numpy scikit-learn
python main.py
pip install -r requirements.txt
python app.py
```

## Files

- `main.py` - data generation, pipeline, GridSearchCV, evaluation
- `app.py` - simple Flask web app for Vercel
- `requirements.txt` - Flask
- `vercel.json` - Vercel rewrite to `app.py`
Setup on my laptop: Python 3.14, scikit-learn, CV score 0.88125, test score 0.825
