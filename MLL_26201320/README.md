# Machine Learning Assignment: Logistic Regression, Naive Bayes, KNN and Gradient Descent

Folder: `<your-roll-number>/`

| File | Question | Dataset | Task |
|---|---|---|---|
| `easy.ipynb` | Q1 (Easy, 20) | DS09 Red Wine Quality | Logistic regression on alcohol, sulphates, volatile acidity; target `quality >= 6`; F1 |
| `moderate.ipynb` | Q2 (Moderate, 35) | DS02 Students Performance in Exams | Gaussian NB vs KNN on reading, writing, reading - writing; target `math score >= 60`; recall and F1 |
| `hard.ipynb` | Q3 (Hard, 45) | DS05 Pima Indians Diabetes | Logistic regression with batch gradient descent (NumPy) on scaled Glucose, BMI, Age; 3 learning rates; sklearn benchmark |

## Dataset sources (not included in this repository)
* Red Wine Quality: https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009 (`winequality-red.csv`)
* Students Performance in Exams: https://www.kaggle.com/datasets/spscientist/students-performance-in-exams (`StudentsPerformance.csv`)
* Pima Indians Diabetes Database: https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database (`diabetes.csv`)

### How to get the data
Option A (automatic): each notebook calls `kagglehub.dataset_download(...)` if the CSV is not found locally. This needs a Kaggle account and API credentials (`~/.kaggle/kaggle.json` or the `KAGGLE_USERNAME` / `KAGGLE_KEY` environment variables).

Option B (manual): download the three CSV files from the links above and place them next to the notebooks (or in a `data/` subfolder).

## How to run
```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook          # open each notebook, then Kernel -> Restart & Run All
```

## Common protocol (all notebooks)
* 80:20 split, `random_state=42`, stratified on the (fixed-threshold) target.
* Exact duplicate rows removed **before** splitting (decision documented in each notebook).
* Imputation, scaling and model selection use the **training** partition only; scaling is inside pipelines for CV.
* The test set is used once, for the final comparison. Positive class is stated in every notebook.
* Each notebook contains: dataset overview, duplicate and missing-value checks with a missingness chart, target analysis, 3+ univariate plots, a bivariate plot, correlation heatmap with multicollinearity discussion, preprocessing justification, model comparison by CV, final test metrics, and an interpretation.

## Results summary (fill in after running)
| Question | Model | Key test metrics |
|---|---|---|
| Q1 | Logistic regression (C = __) | F1 = __, precision = __, recall = __, ROC-AUC = __ |
| Q2 | Gaussian NB | recall = __, F1 = __ |
| Q2 | KNN (k = __) | recall = __, F1 = __ |
| Q3 | GD from scratch (lr = __) | F1 = __, ROC-AUC = __ |
| Q3 | sklearn, no penalty | F1 = __, ROC-AUC = __ |

## Notes and limitations
See the interpretation section at the end of each notebook.
