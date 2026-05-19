# Cybersecurity Intrusion Detection

This project is a machine learning based intrusion detection system using the UNSW-NB15 dataset. It is organized for a complete cybersecurity analytics workflow: data understanding, exploratory analysis, model training, testing, unseen-data prediction, reporting, and dashboarding.

## Project Structure

```text
cybersecurity-intrusion-detection/
├── data/
│   ├── UNSW_NB15_training-set.csv
│   └── UNSW_NB15_testing-set.csv
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_model_testing.ipynb
│   └── 05_predict_unseen.ipynb
├── src/
│   ├── preprocess.py
│   ├── train_model.py
│   ├── predict_unseen.py
│   └── evaluate.py
├── models/
│   ├── intrusion_detection_model.joblib
│   ├── scaler.joblib
│   └── feature_columns.json
├── dashboard/
│   ├── dashboard_predictions.csv
│   └── powerbi_dashboard.pbix
├── reports/
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   ├── roc_curve.png
│   └── eda_summary.png
└── README.md
```

## Objective

The goal is to classify network traffic as normal or malicious and support the results with clear evaluation metrics, visual reports, and a dashboard for presentation.

## Dataset

The project uses the UNSW-NB15 dataset:

- `UNSW_NB15_training-set.csv`
- `UNSW_NB15_testing-set.csv`

These files are stored in the `data/` folder.

## Workflow

1. Understand the dataset and feature columns.
2. Perform exploratory data analysis.
3. Preprocess the data for machine learning.
4. Train the intrusion detection model.
5. Test the model on the testing dataset.
6. Predict unseen network traffic.
7. Generate evaluation plots and dashboard outputs.

## Expected Outputs

- Trained model: `models/intrusion_detection_model.joblib`
- Saved scaler: `models/scaler.joblib`
- Feature list: `models/feature_columns.json`
- Predictions for dashboard: `dashboard/dashboard_predictions.csv`
- Power BI dashboard: `dashboard/powerbi_dashboard.pbix`
- Evaluation reports:
  - `reports/confusion_matrix.png`
  - `reports/feature_importance.png`
  - `reports/roc_curve.png`
  - `reports/eda_summary.png`

## Evaluation

The model should be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- ROC-AUC curve

## Notes

The `05_predict_unseen.ipynb` notebook and `src/predict_unseen.py` script are intended for live testing with new network traffic records.

# hackethon
