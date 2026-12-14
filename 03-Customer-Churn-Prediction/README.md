<div align="center">

# 📞 Predictive Customer Churn Classifier

**Datheon Machine Learning & Data Science Internship · Project**

![Project](https://img.shields.io/badge/Project-Binary%20classification-2563eb?style=for-the-badge) ![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

## 🎯 Project overview

Data cleaning, feature engineering, OneHotEncoder, SMOTE vs class weights, Random Forest, XGBoost, stratified cross-validation, GridSearchCV, ROC-AUC, threshold tuning and feature importance.

## 🧰 Tools & libraries

`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Scikit-learn` · `imbalanced-learn` · `XGBoost`

## 📁 Folder contents

| Path | Description |
|---|---|
| `notebooks/` | Complete, step-by-step Jupyter notebook |
| `data/` | Dataset placement notes (do not commit private or licensed data) |
| `images/` | Space for exported charts and project screenshots |

## 📥 Dataset

Telecom churn CSV. Notebook looks for the Kaggle telecom-churn-prediction dataset and a local CSV.

See [`data/README.md`](data/README.md) for setup notes. The notebook includes its own data-loading logic; check its dataset-loading section and adjust the path if needed.

## ▶️ Run the notebook

From this project folder, install the repository dependencies and launch Jupyter:

```bash
pip install -r ../requirements.txt
jupyter notebook notebooks/
```

Run the notebook cells from top to bottom. Some projects require their CSV dataset before all cells can run.

## 📌 Results & interpretation

Use the final evaluation and conclusion sections in the notebook for the model comparison and findings. Re-run the notebook in your own environment before reporting results in a submission.

---

[⬅ Back to internship repository](../README.md)
