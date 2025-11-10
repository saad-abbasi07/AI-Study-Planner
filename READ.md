# AI Study Planner

A smart study planner that predicts study hours based on your target scores and generates a daily study schedule. Helps you focus on weak subjects and manage your time efficiently.

---

## Features

* Predict study hours needed for each subject
* Generate a **daily study plan** with breaks and revision
* Highlight the subject that needs the most focus
* Optional visual charts for better insight

---

## Dataset

CSV file with two columns:

```
Hours,Scores
1,42
2,50
3,60
...
```

Save as `Student Study Hour V2.csv` and upload to Colab.

---

## Usage

1. Open `AI_Study_Planner.ipynb` in Google Colab
2. Upload `study.csv`
3. Enter your subjects and target scores
4. Enter available study hours per day
5. Get a daily plan like:

```
Daily Plan
--------------------------
Math       → 2.0 hours
DSA        → 1.5 hours
AI         → 1.0 hours
Break      → 20 min
Revision   → 30 min
--------------------------
Tip: Focus on DSA weak topics first
```

---

## Tech

* Python 3
* Pandas & scikit-learn
* Matplotlib for charts
* Google Colab

---

## Author

Saad Abbasi
