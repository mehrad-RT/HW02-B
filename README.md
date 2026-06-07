# HW02-B: MLflow Experiment Tracking

This project focuses on training, evaluating, and tracking multiple machine learning models using **MLflow** for the Airbnb high-demand prediction task. 

## 📌 Project Highlights
- **Experiment Tracking:** Logged parameters, metrics, tags, and artifacts for multiple model runs (including intentionally leaky, baseline, and clean models).
- **Models Trained:** Dummy Baseline, Logistic Regression, Balanced Logistic Regression, Random Forest, and Threshold Tuning experiments.
- **Best Model Selection:** Selected the best clean model (Random Forest) based on ROC-AUC and F1-score, ensuring zero data leakage.
- **Reproducibility:** Full `scikit-learn` pipelines are logged and versioned for future deployment.
