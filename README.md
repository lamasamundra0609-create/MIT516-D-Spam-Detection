# MIT516 Assessment D — Spam & Phishing Email Detection

Detecting and classifying spam/phishing email using **Random Forest** and
**Isolation Forest** on the **UCI Spambase** dataset.

**Student:** Samundra Tuladhar (S2501196)
**Unit:** MIT516 Data Analytics for Cyber Security

## Files
| File | Description |
|------|-------------|
| `MIT516_D_Notebook_S2501196.ipynb` | Full Python pipeline (loading, preprocessing, EDA, anomaly detection, classification, evaluation) |
| `spambase.data` | UCI Spambase dataset (4,601 emails, 57 features) |
| `spambase.names` | Feature names / metadata |
| `spambase.DOCUMENTATION` | Original dataset documentation |

## How to run
1. Keep all files in the **same folder**.
2. Open the notebook and run **Kernel → Restart & Run All**.

The notebook loads the data with a relative path (`spambase.data`), so it runs
on any machine as long as the data file is beside the notebook.

## Dataset source
UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/94

## Requirements
pandas, numpy, scikit-learn, imbalanced-learn, matplotlib, seaborn
