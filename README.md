# Zillow Property Valuations — ML Case Study

Machine learning case study analyzing the **Zillow Home Value Index (ZHVI)** for **Aberdeen, Moore County, North Carolina, USA** (March 2008 – May 2016).

Prepared as a B.Tech Technical Seminar & ML Case Study in the **Department of Computer Science & Engineering (Data Science)**, **Rajeev Gandhi Memorial College of Engineering & Technology (Autonomous)**, Nandyal (Academic Year 2026–2027), under the guidance of **Dr. P. Penchala Prasad** (Associate Professor, Dept. of CSE (DS)) and **Dr. G. Vikram Chandra** (Associate Professor & HOD, Dept. of CSE (DS)).

---

## Colab Notebooks

| Stage | Notebook | Google Colab |
| :--- | :--- | :--- |
| 1. Data Preprocessing | [`notebooks/01_data_preprocessing.ipynb`](notebooks/01_data_preprocessing.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1je1SVcMg-eFi0gML44WZIWWVxeXvsQ4g?usp=sharing) |
| 2. Exploratory Data Analysis (EDA) | [`notebooks/02_exploratory_data_analysis.ipynb`](notebooks/02_exploratory_data_analysis.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/19wHsdGidw9eVgYayMg2F2sZfZrcDF4ix?usp=sharing) |
| 3. Regression Models | [`notebooks/03_regression_models.ipynb`](notebooks/03_regression_models.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Zky2sLt_uJ85eQnm7nKSwe0rIUPSPjkz?usp=sharing) |
| 4. Classification Models | [`notebooks/04_classification_models.ipynb`](notebooks/04_classification_models.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1CwDHL0oNRF21959ITlp4WN07KmRJ5x3C?usp=sharing) |

---

## Dataset Overview

- **Geography:** Aberdeen, Moore County, North Carolina (`RegionID: 3301`, `SizeRank: 4639`, `Metro: Pinehurst-Southern Pines, NC`)
- **Date Range:** `2008-03-31` to `2016-05-31` (monthly ZHVI observations in USD)
- **Clean EDA Dataset (`City_zhvi_preprocessed (1) (1).csv`):**
  - 99 rows × 12 columns, 0 missing values, 0 duplicate rows
  - Mean ZHVI: `$95,236.81` | Median: `$94,474.36` | Min: `$88,739.32` | Max: `$106,309.74` | Std Dev: `$4,513.51`
  - First-to-last change: `-7.92%` (`$105,784.63` → `$97,411.56`)
- **Modelling Dataset (`City_zhvi_preprocessed.csv` / `City_zhvi_preprocessed (1).csv`):**
  - 100 rows × 12 columns (used by the regression and classification notebooks; note that `29-02-2016` appears twice in this version).

---

## Experiments & Results

All supervised models use an **80% / 20% chronological split** (`shuffle=False`).

### 1. Regression (`TimeIndex` → `ZHVI`, 80 train / 20 test)

| Model | MAE (USD) | RMSE (USD) | R² Score |
| :--- | :---: | :---: | :---: |
| Linear Regression | `$9,680.73` | `$9,924.57` | `-70.8069` |
| Decision Tree (`max_depth=3`, `random_state=42`) | `$4,769.09` | `$4,910.80` | `-16.5811` |
| **Random Forest** (`n_estimators=100`, `max_depth=3`, `random_state=42`) | **`$2,824.20`** | **`$3,057.42`** | **`-5.8148`** |

> **Note:** Random Forest achieves the lowest MAE and RMSE among the three tested configurations, though all R² scores remain negative because `TimeIndex` alone does not capture the U-shaped recovery during the holdout period.

### 2. Classification (Next-Month Trend Direction: `1` if `next ZHVI > current ZHVI`, else `0`)

Features: `ZHVI`, `Previous_ZHVI`, `Month`, `Year`.

| Model | Accuracy | Precision | Recall | F1-score |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** (`max_iter=1000`) | **0.75** | **0.80** | 0.86 | **0.83** |
| Decision Tree (`max_depth=3`, `random_state=42`) | 0.70 | 0.70 | **1.00** | 0.82 |

Logistic Regression confusion matrix on the 20-row test split: `TP = 12`, `TN = 3`, `FP = 3`, `FN = 2`.

---

## Repository Structure

```text
.
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_regression_models.ipynb
│   └── 04_classification_models.ipynb
├── City_zhvi_preprocessed (1) (1).csv                    # Clean 99-row EDA dataset
├── City_zhvi_preprocessed (1).csv                        # 100-row dataset used in EDA/classification notebooks
├── City_zhvi_preprocessed.csv                            # 100-row dataset used in regression notebook
├── Final Report.docx                                     # Technical seminar / final report
├── House_Price_EDA_Report (1).docx                       # EDA report
├── Metric Model 1.docx                                   # Metric model report
├── Zillow_ML_Model_Implementation_Report_UPDATED (1) (1).docx
├── Zillow_Case_Study_Presentation_RGMCET_CSE_DS.pptx     # Team presentation
├── requirements.txt
└── README.md
```

---

## Local Setup

```bash
pip install -r requirements.txt
jupyter notebook
```

---

## Project Team

| Member | Roll No. | Role |
| :--- | :--- | :--- |
| **K. Abhinav** | `24091A3202` | Team Leader & Project Coordinator |
| **C. Madhu Kiran** | `23091A3272` | Data Collection & Source Documentation |
| **S. Abhinay** | `24091A3203` | Data Preprocessing & Quality Review |
| **S. Charitha** | `24091A32J7` | Exploratory Data Analysis (EDA) |
| **K. Vaishnavi** | `24091A32H7` | Classification Model Implementation |
| **M. Susmitha** | `24091A32H6` | Evaluation, Documentation & Reporting |

---

## Known Limitations

- Single-city historical time series (99/100 monthly observations, ending May 2016) representing an aggregate market index rather than individual property valuations.
- Discrepancy between the 99-row clean EDA dataset and the 100-row modeling dataset (duplicate `29-02-2016` row).
- Regression baseline uses only `TimeIndex`; incorporating lagged values, rolling statistics, and macroeconomic features is recommended for future work.
