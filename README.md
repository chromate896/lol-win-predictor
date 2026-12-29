# League of Legends Win Predictor

Predicting professional match winners from early-game statistics,
and exploring what comeback games have in common.

## Overview
- **Data:** About 9,800 professional games from the 2026 season (Oracle's Elixir)
- **Models:** Logistic Regression, Decision Tree, Random Forest, Gradient Boosting
- **Evaluation:** Chronological 75/25 train/test split; accuracy, F1, ROC AUC

## Key findings
- All four models reached about 74% accuracy at minute 15 and 69% at minute 10
- None meaningfully outperformed simply picking the team with the gold lead
- Minute-10 models reached about 72% accuracy on 2019 ranked games
- Win rate for trailing teams fell as the gold deficit at minute 15 grew

## Files
- [Notebook](StatModeling_Final_Project.ipynb)
- [Full report](Final_Report.pdf)

## Tools
Python, scikit-learn

## Data sources
- [Oracle's Elixir](https://drive.google.com/drive/u/0/folders/1gLSw0RLjBbtaNy0dgnGQDAZOHIgCe-HH)
- [2019 ranked games (Kaggle)](https://www.kaggle.com/datasets/bobbyscience/league-of-legends-diamond-ranked-games-10-min/data)

## Acknowledgement
Course final project. Claude generated the code from my specific
prompts and helped with debugging.
