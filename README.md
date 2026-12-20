## About Me
Aspiring SOC Analyst | BSCS | CHFI Certified | Currently working as an IT Officer, combining cybersecurity fundamentals with applied machine learning.

# Phishing-Email-Detector
ML-based phishing email classifier — 98% accuracy on 82K real emails
# Phishing Email Detector

A machine learning model that classifies emails as **phishing** or **legitimate** using natural language processing (TF-IDF) and Logistic Regression. Trained on a combined dataset of ~82,500 real emails from multiple public sources (Enron, Ling, CEAS, Nazario, Nigerian Fraud, SpamAssassin).

## Problem
Phishing remains one of the most common initial attack vectors in cybersecurity incidents. This project explores whether a simple, interpretable ML model can reliably distinguish phishing emails from legitimate ones based purely on email text content.

## Dataset
- **Source:** Phishing Email Dataset (Kaggle) — "Phish No More" combined dataset
- **Size:** 82,486 emails (42,891 phishing / 39,595 legitimate)
- **Note:** Full dataset not included in this repo due to size; a 200-row sample (`sample_dataset.csv`) is included for reference.

## Approach
1. **Text Vectorization:** TF-IDF (Term Frequency–Inverse Document Frequency) with top 5,000 features, English stop words removed
2. **Model:** Logistic Regression (chosen for speed and interpretability over more complex models)
3. **Split:** 80% training / 20% testing
4. **Evaluation:** Accuracy, precision, recall, F1-score, confusion matrix

## Results
| Metric | Score |
|---|---|
| Accuracy | 97.99% |
| Precision (phishing) | 0.98 |
| Recall (phishing) | 0.99 |
| F1-score | 0.98 |

**Confusion Matrix:**
|  | Predicted Legitimate | Predicted Phishing |
|---|---|---|
| **Actual Legitimate** | 7732 | 203 |
| **Actual Phishing** | 127 | 8436 |

Only 127 out of 8,563 phishing emails (1.5%) were missed (false negatives) — an important metric in a security context, since failing to catch phishing is more costly than a false alarm.

## Sample Predictions
Email: "Congratulations! You won a lottery of $5000. Click here..."
Prediction: PHISHING (confidence: 91.5%)

Email: "Hi John, please review the attached quarterly report..."
Prediction: LEGITIMATE (confidence: 98.0%)

## Files
- `train_real_model.py` — trains the model on the full dataset
- `test_model.py` — loads the saved model and tests it on new email samples
- `sample_dataset.csv` — small sample of the dataset structure (200 rows)

## Tech Stack
Python, pandas, scikit-learn (TF-IDF, Logistic Regression), joblib

## Key Takeaway
A relatively simple, interpretable model (Logistic Regression + TF-IDF) achieved 98% accuracy on a large, real-world phishing dataset — demonstrating that effective phishing detection doesn't always require complex deep learning approaches, and that combining a security background with basic ML skills can produce practical detection tools.
