# Job Market Analysis and Experience Level Prediction

Analyses job postings and predicts whether a job is for freshers
(0-1 years) or experienced candidates.

## Dataset
Kaggle: https://www.kaggle.com/datasets/prabinraj/data-analyst-jobs
This is old data, not live job openings.

## Features
- Skill demand chart
- Top locations and companies (if available in the data)
- Fresher / experienced prediction

## Method
- Text cleaning and duplicate removal
- TF-IDF and Logistic Regression
- Removed words like "Senior" and "Junior" to avoid data leakage

## Results
- Test accuracy: 70.68%
- Baseline: about 66%

## Tools
Python, Pandas, Scikit-learn, Streamlit, Google Colab

## How to run
pip install -r requirements.txt
streamlit run app.py

## Limitations
Job title and skills alone cannot predict the experience level well.
