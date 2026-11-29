# Can Machine Learning Distinguish Truth from Lies Through Typing Patterns?

## Project Overview

This project explores whether machine learning can distinguish between truthful and deceptive responses by analyzing participants' typing behavior.

A custom website was developed to collect typing-related data while participants answered questions under both truthful and deceptive conditions. The collected data was then used to train and evaluate four machine learning classification algorithms.

## Repository Structure

```text
lie-detection-ML-project/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── tracker.js
│
├── ml-model/
│   └── Lie_Detection_Model.ipynb
│
├── dataset/
│   └── typing_responses.csv
│
└── README.md
```

## Dataset

The dataset contains 1,200 responses collected from 300 participants:
- 600 truthful responses
- 600 deceptive responses
- 15 numerical typing behavior features
- One categorical feature (`question_id`)

## Machine Learning Models

Four classification algorithms were implemented and evaluated:

- Decision Tree
- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

## Model Evaluation

The models were evaluated using 5-fold GroupKFold cross-validation, ensuring that responses from the same participant remained within the same fold.

Performance was measured using accuracy, precision, recall, and F1-score.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Random Forest | 81.58% | 81.85% | 81.17% | 81.51% |
| SVM | 79.83% | 80.76% | 78.33% | 79.53% |
| Decision Tree | 74.42% | 73.52% | 76.33% | 74.90% |
| Logistic Regression | 74.17% | 76.36% | 70.00% | 73.04% |

Random Forest achieved the best overall performance, with 81.58% accuracy and an F1-score of 81.51%.

## Technologies Used

- HTML, CSS, and JavaScript
- Python
- Pandas
- Scikit-learn
- Supabase
- Google Colab

## Data Collection Website

The website used for collecting participants' typing behavior data:

https://experiment-c170.onrender.com/
