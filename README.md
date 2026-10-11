# Customer Churn Prediction Using Machine Learning and MLOps

## 1. Project Overview

Customer churn prediction is a machine learning project that identifies customers who are likely to leave a service. This project uses the Telco Customer Churn dataset to train and evaluate a machine learning model.

The project implements an MLOps pipeline that includes data validation, preprocessing, model training, evaluation, model registration, quality checks, inference, and failure testing.

## 2. Objectives

- Predict customer churn using machine learning.
- Validate and preprocess the input dataset.
- Train and evaluate a Random Forest classifier.
- Track experiments and manage model versions using MLflow.
- Automate model quality checks and lifecycle management.
- Generate predictions and test pipeline reliability.

## 3. Technologies Used

- **Programming Language:** Python
- **Machine Learning:** Scikit-learn
- **Data Processing:** Pandas, NumPy
- **Experiment Tracking:** MLflow
- **Model Serialization:** Joblib
- **Configuration:** YAML
- **Version Control:** Git and GitHub
- **Automation:** GitHub Actions

## 4. Project Structure

```text
churn-prediction/
├── .github/
│   └── workflows/
├── data/
│   └── raw/
│       └── churn.csv
├── models/
│   └── churn_model.joblib
├── notebooks/
│   └── project_implementation.ipynb
├── pipelines/
│   ├── run_lab3_baseline.py
│   ├── run_lab4_tracking.py
│   ├── run_lab5_pipeline.py
│   └── run_lab6_registry.py
├── src/
│   └── mlops_pipeline/
│       ├── 01_load_data.py
│       ├── 02_validate_data.py
│       ├── 03_preprocessing.py
│       ├── 04_validate_outputs.py
│       ├── 05_train_registry.py
│       ├── 06_model_evaluation.py
│       ├── 07_quality_gate.py
│       ├── 08_automate_lifecycle.py
│       ├── 09_inference.py
│       ├── 10_failure_injection.py
│       └── churn_prediction_pipeline.py
├── config.yaml
├── requirements.txt
└── .gitignore
```

## 5. MLOps Pipeline

The project consists of the following stages:

1. **Data Loading:** Loads the customer churn dataset.
2. **Data Validation:** Checks the dataset schema and data quality.
3. **Preprocessing:** Prepares the data for model training.
4. **Output Validation:** Verifies the preprocessing outputs.
5. **Model Training:** Trains a Random Forest classifier and registers the model.
6. **Model Evaluation:** Calculates accuracy, precision, recall, F1-score, and ROC-AUC.
7. **Quality Gate:** Checks whether the model meets the required performance threshold.
8. **Lifecycle Management:** Compares model versions and manages their stages.
9. **Inference:** Generates predictions for customer records.
10. **Failure Testing:** Injects controlled failures to verify error detection and recovery.

## 6. Model Evaluation Results

The trained Random Forest model achieved the following results:

| Metric | Score |
|---|---:|
| Accuracy | 0.7559 |
| Precision | 0.5276 |
| Recall | 0.7674 |
| F1-Score | 0.6253 |
| ROC-AUC | 0.8433 |

The quality gate uses a minimum F1-score threshold of 0.50. The model passed this check.

## 7. Installation and Execution

### Prerequisites

- Python installed
- Git installed
- Required project files available locally

### Step 1: Clone the repository

```bash
git clone https://github.com/bhavyasreepasam24/churn-prediction.git
cd churn-prediction
```

### Step 2: Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the complete MLOps pipeline

```bash
python src/mlops_pipeline/churn_prediction_pipeline.py
```

The pipeline generates evaluation reports, inference predictions, and failure-testing reports in the configured output locations.

## 8. Outputs

The pipeline generates several outputs, including:

- Trained model: `models/churn_model.joblib`
- Preprocessor: `artifacts/preprocessor.joblib`
- Evaluation report: `artifacts/model_evaluation_report.json`
- Quality gate report: `artifacts/quality_gate_report.json`
- Inference predictions: `outputs/inference_predictions.csv`
- Failure-testing report: `artifacts/failure_injection_report.json`
- Pipeline execution log: `logs/churn_prediction_pipeline_run_log.json`

Some output files are generated when the pipeline runs and may not be included in the GitHub repository.

## 9. Applications

- Customer retention analysis
- Telecom customer churn prediction
- Identification of customers at risk of leaving a service
- Data-driven customer retention strategies
- Automated machine learning model monitoring and testing workflows

## 10. Conclusion

This project demonstrates how machine learning and MLOps practices can be combined to build a customer churn prediction system. It automates important stages of the machine learning lifecycle, evaluates model performance, manages model versions, generates predictions, and tests pipeline reliability.

## Author

**Pasam Bhavya Sree**

GitHub: [bhavyasreepasam24](https://github.com/bhavyasreepasam24)
