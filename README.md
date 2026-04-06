# Human Activity Recognition (HAR)

Classifying human activities (Walking, Walking Upstairs, Walking Downstairs, Sitting, Standing, Laying) using smartphone sensor data.

## Dataset

- **Source**: UCI Human Activity Recognition Dataset
- **Training set**: `data/train.csv` — 7,352 samples
- **Test set**: `data/test.csv` — 2,947 samples
- **Features**: 561 time- and frequency-domain features from accelerometer and gyroscope

## Models

- Logistic Regression
- Random Forest
- SVM
- KNN
- Decision Tree

## Metrics

Accuracy, Precision, Recall, F1-score

## Project Structure

```
├── data/              # CSV datasets
├── notebooks/         # Jupyter notebooks
│   ├── 1_EDA.ipynb
│   └── 2_Model_Training_and_Evaluation.ipynb
├── outputs/           # Saved graphs and metrics
│   ├── graphs/
│   └── metrics/
├── README.md
└── requirements.txt
```

## Getting Started

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Open Jupyter Notebook
jupyter notebook

# 3. Run notebooks in order:
#    - notebooks/1_EDA.ipynb        → Dataset overview, class distribution, missing values
#    - notebooks/2_Model_Training_and_Evaluation.ipynb  → Preprocessing, train 5 models, metrics, graphs

# 4. Check results:
#    - outputs/graphs/  → Saved charts for PPT/report
#    - outputs/metrics/ → Model comparison CSV table
```

## Outputs

| File | Description |
|------|-------------|
| `outputs/graphs/model_comparison_bar_chart.png` | Accuracy, Precision, Recall, F1 for all 5 models |
| `outputs/graphs/confusion_matrix_logistic_regression.png` | Confusion matrix of the best model |
| `outputs/graphs/class_distribution.png` | Class distribution bar plots (train & test) |
| `outputs/metrics/model_metrics_summary.csv` | Numerical results table |
