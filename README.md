# Airbnb MLflow Experiment Tracking

This project focuses on training, evaluating, and tracking multiple machine learning models using **MLflow** for the Airbnb high-demand prediction task. It builds upon the clean, privacy-aware dataset generated in HW01 to ensure reproducible machine learning experiments.

## Requirements

- Python 3.8+
- Access to the shared MLflow Tracking Server
- Required Python packages: 
  ```bash
  pip install pandas numpy scikit-learn matplotlib mlflow pyarrow jupyter
 
## How to Run
Set up your MLflow environment variables in the terminal:
```
export MLFLOW_TRACKING_USERNAME="your_username"
export MLFLOW_TRACKING_PASSWORD="your_password"
```
## Start Jupyter Notebook:
```
jupyter notebook
```

## Project Highlights
- **Experiment Tracking:** Logged parameters, metrics, tags, and artifacts for multiple model runs (including intentionally leaky, baseline, and clean models).
- **Models Trained:** Dummy Baseline, Logistic Regression, Balanced Logistic Regression, Random Forest, and Threshold Tuning experiments.
- **Best Model Selection:** Selected the best clean model (Random Forest) based on ROC-AUC and F1-score, ensuring zero data leakage.
- **Reproducibility:** Full `scikit-learn` pipelines are logged and versioned for future deployment.
