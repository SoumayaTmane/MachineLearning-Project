## MachineLearning-Project
# Classification of Obesity Levels Based on Eating Habits and Physical Condition
Team: Cinthia Ochoa Torre, Christina Dames, Soumaya Tmane

## Data Set
The data comes from the publicly available UCI Machine Learning Repository dataset, "Estimation of Obesity Levels Based On Eating Habits and Physical Condition". We will investigate how eating habits and physical characteristics relate to obesity levels. The data contains 2,111 records and 16 features from individuals from Mexico, Peru, and Colombia. About 23% of the records are real, and the rest are synthetic. The target variable is NObeyesdad: the obesity-level label we are trying to predict, most likely derived from the Spanish Nivel de Obesidad (“obesity level”), since the data were collected in Latin America.

## Overview
Obesity is a complex, chronic disease defined by abnormal or excessive body fat accumulation that presents a health risk. It is associated with multiple lifestyle, eating, and physical factors. The goal of this project is to use machine learning techniques to develop and compare classification models that use eating habits and physical-condition variables to classify individuals into obesity-level categories. Our classification will be based on the following labels: Insufficient Weight, Normal Weight, Overweight Level I, Overweight Level II, Obesity Type I, Obesity Type II, and Obesity Type III. 

## Approach 
Preprocessing: categorical encoding, feature scaling, and a stratified train/test split
Models: Logistic Regression, Decision Tree, Random Forest, SVM, XGBoost (all tuned)
Evaluation: accuracy, precision, recall, F1-score (per class and overall), and confusion matrices

Built with Python, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, and Seaborn.

## Repository Contents
| File | Description |
|---|---|
| `Obesity_Data_Analysis.ipynb` | Main notebook: data cleaning, EDA, baseline models, tuning, Height/Weight experiment, and final test evaluation |
| `ObesityDataSet_raw_and_data_sinthetic.csv` | UCI dataset (2,111 rows, 17 columns) |
| `requirements.txt` | Python packages needed to run the notebook |
| `figures/` | Figures and result tables saved by the notebook (the notebook writes into this folder, so keep it) |

## How to Run

The notebook takes about 4 minutes to run from start to finish (most of the time is hyperparameter tuning). All random steps use `random_state=42`, so the results are reproducible.

### Option 1: Run locally
Requires Python 3.10 or newer (tested with Python 3.14, scikit-learn 1.8, and XGBoost 3.4).

1. Clone the repository and enter the folder:
   ```bash
   git clone https://github.com/SoumayaTmane/MachineLearning-Project.git
   cd MachineLearning-Project
   ```
2. (Optional) Create and activate a virtual environment:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   ```
3. Install the requirements:
   ```bash
   pip install -r requirements.txt
   ```
   On macOS, XGBoost also needs the OpenMP runtime: `brew install libomp`.
4. Start Jupyter and open the notebook:
   ```bash
   jupyter notebook Obesity_Data_Analysis.ipynb
   ```
5. Run all cells in order (**Kernel → Restart & Run All**).

### Option 2: Run in Google Colab
1. Open https://colab.research.google.com, choose **File → Open notebook → GitHub**, paste the repository URL, and open `Obesity_Data_Analysis.ipynb`.
2. Add a new cell at the very top and run it. It downloads the dataset and the `figures/` folder that the notebook needs:
   ```python
   !git clone https://github.com/SoumayaTmane/MachineLearning-Project.git
   %cd MachineLearning-Project
   !pip install -q -r requirements.txt
   ```
3. Choose **Runtime → Run all**.

### Expected Output
The notebook prints the cross-validation and test results and saves these files in `figures/`:
`project_workflow.png`, `tuning_default_vs_tuned.png`, `height_weight_experiment.png`, `final_confusion_matrices.png`, `permutation_importance_lifestyle.png`, and `final_test_results.csv`.

The final summary cell should print:
```
Best (all features): XGBoost  test acc 0.955, test F1 0.953
Best (no H/W):       Random Forest  test acc 0.844, test F1 0.841
```

### Troubleshooting
- `FileNotFoundError: figures/...`: run the notebook from the repository folder, which contains the `figures/` folder (or create it with `mkdir figures`).
- `XGBoostError: ... libomp.dylib could not be loaded` (macOS): run `brew install libomp`.
- `FileNotFoundError` for the CSV: make sure `ObesityDataSet_raw_and_data_sinthetic.csv` is in the same folder as the notebook.

## Results
All models were tuned with stratified 5-fold cross-validation on the training set (macro F1) and evaluated once on a held-out test set of 418 records.

| Setting | Best model | Test accuracy | Test macro F1 |
|---|---|---|---|
| All features | XGBoost | 0.955 | 0.953 |
| Without Height and Weight | Random Forest | 0.844 | 0.841 |
| Most-frequent-class baseline | — | 0.17 | 0.04 |

Because the obesity labels are derived from BMI, height, and weight drive most of the accuracy. Using only lifestyle and demographic features, the best model still reaches 0.84 macro F1. The most important of those features are Gender, Age, and vegetable consumption.

## Limitations
Most of the dataset is synthetic, and it covers only three countries, so results may not generalize. This project only predicts obesity categories. It does not show that any habit causes obesity.

## References
F. M. Palechor and A. de la Hoz Manotas, "Dataset for estimation of obesity levels based on eating habits and physical condition in individuals from Colombia, Peru and Mexico," Data in Brief, vol. 25, p. 104344, 2019. https://doi.org/10.1016/j.dib.2019.104344
"Estimation of Obesity Levels Based On Eating Habits and Physical Condition" [Dataset], UCI Machine Learning Repository, 2019. https://doi.org/10.24432/C5H31Z (licensed under CC BY 4.0)
F. Pedregosa et al., "Scikit-learn: Machine Learning in Python," Journal of Machine Learning Research, vol. 12, pp. 2825–2830, 2011.
World Health Organization, "Obesity and overweight," fact sheet. https://www.who.int/news-room/fact-sheets/detail/obesity-and-overweight
