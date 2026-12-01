# End-to-End Machine Learning Project (AIN3101)

Badr University in Assiut – School of Artificial Intelligence & Data Management
Machine Learning – Course AIN3101 • Fall 2026

## Team members

- Milad Adel Ayed
- Mina Samy
- Mina Vector

## Project

Comparison of three machine-learning models (Logistic Regression, Random Forest, k-NN) on two classification problems:

1. **Diabetes Health Indicators (BRFSS 2015)** – binary classification (0 = no diabetes, 1 = prediabetes or diabetes).
2. **Dry Beans** – multiclass classification (7 bean varieties).

All models use the same stratified 80/20 train/test split (`random_state = 0`), the same scaling and the same metrics (accuracy, precision, recall, F1, confusion matrix).

## Files

- `Report_AIN3101_Final.pdf` – the scientific report.
- The Jupyter notebook (`.ipynb`) – the full code; it reproduces all results, tables and figures of the report.
- The two dataset files (see below).

## Datasets (source and licence)

| Dataset | File | Source | Licence |
|---|---|---|---|
| Diabetes Health Indicators (CDC BRFSS 2015, cleaned by A. Teboul) | `diabetes_binary_health_indicators_BRFSS2015.csv` | https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset | CC0 1.0 (public domain), as listed on Kaggle |
| Dry Bean Dataset | `Dry_Bean_Dataset.xlsx` | https://archive.ics.uci.edu/dataset/602/dry+bean+dataset (DOI: https://doi.org/10.24432/C50S4B) | CC BY 4.0 |

Original research for the Dry Beans data: Koklu, M. and Ozkan, I. A. (2020), *Computers and Electronics in Agriculture*, 174, 105507, https://doi.org/10.1016/j.compag.2020.105507

## How to run the code

1. Install Python 3 and the required libraries:

   ```
   pip install numpy pandas matplotlib scikit-learn openpyxl jupyter
   ```

2. Put the notebook and the two dataset files in the **same folder**. The file names inside the notebook (in the cells that call `pd.read_csv` and `pd.read_excel`) must be exactly the same as the names of the files in the folder.

3. Open the notebook:

   ```
   jupyter notebook
   ```

4. Run all cells from top to bottom (**Kernel → Restart & Run All**). The notebook prints the tuning results, the test-set tables and the figures for both datasets.

The random seed is fixed (`random_state = 0`), so the results are reproducible.
