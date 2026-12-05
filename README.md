# Predicting Crime Types in Los Angeles

**CS 4347 Introduction to Machine Learning, Fall 2026, group project**

Luis Flores (laf129) · Kelley Jenkins (mnt61)

We predict which of the 10 most common crime types a crime in Los Angeles is, using only information known ahead of time:

* **Where** it happened: LAPD area, type of premise, and coordinates.
* **When** it happened: hour, day of week, and month.
* **Who** the victim was: age, sex, and descent.

The data is the LAPD crime dataset from [OpenML (dataset 46894)](https://www.openml.org/search?type=data&status=active&id=46894&sort=runs): 1,555,986 crimes from January 2010 to February 2018. All models are trained on 2010–2016 and tested on January 2017–February 2018, using time-based cross-validation.

**Best model:** XGBoost with new location and time features: **43.7% test accuracy and 75.5% top-3 accuracy**, against 15.1% and 40.1% for the majority class.

---

## Repository structure

```
IntroML-PredictCrimeLA/
├── Luis_Code.ipynb            # MAIN NOTEBOOK: final cleaned pipeline, all models, experiments, comparative analysis
├── Kelley_Code.ipynb          # Kelley's working notebook (first random forest / XGBoost runs)
├── File_Code.ipynb            # Earlier combined notebook (before crimes with no person victim were removed)
├── Project Proposal.ipynb     # Project proposal
├── Project_Progress.ipynb     # Progress report
├── ProjectReport.md           # Final project report
├── data/
│   └── dataset_.arff          # LA crime dataset (about 390 MB, stored with Git LFS)
├── images/
│   ├── cleaned_Luis/          # Figures from Luis_Code.ipynb (final results, used in the report)
│   └── original_Kelley/       # Figures from Kelley's earlier notebook
├── notebook_images.zip        # Zipped copy of the notebook figures
├── .gitattributes             # Git LFS settings for the .arff data file
└── .gitignore
```

**To reproduce the final results, run `Luis_Code.ipynb`.** The other notebooks are earlier versions, kept for reference. `File_Code.ipynb` and `images/original_Kelley/` come from runs that still included crimes with no person victim, so their accuracies are higher than the final ones and should not be compared with them.

---

## Installation

### 1. Requirements

* Python 3.10 or newer
* [Git](https://git-scm.com/) and [Git LFS](https://git-lfs.com/) (the data file is stored with Git LFS)
* About 8 GB of RAM (the dataset has 1.5 million rows)

### 2. Clone the repository and download the data

```bash
git lfs install
git clone https://github.com/LF01489/IntroML-PredictCrimeLA.git
cd IntroML-PredictCrimeLA
git lfs pull
```

**Check that the data downloaded.** `data/dataset_.arff` should be about **390 MB**. If it is only a few hundred bytes, it is a Git LFS pointer, not the data. In that case, run `git lfs pull` again.

**Without Git LFS,** download the ARFF file from [OpenML dataset 46894](https://www.openml.org/search?type=data&status=active&id=46894&sort=runs) and save it as `data/dataset_.arff`.

### 3. Create a virtual environment (recommended)

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
```

### 4. Install the packages

```bash
pip install -r requirements.txt
```

Or install them directly:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

| Package | Used for |
|---|---|
| pandas, NumPy | Loading the ARFF file and preparing the data |
| Matplotlib, seaborn | Charts, heatmaps, and confusion matrices |
| scikit-learn | Pipelines, imputation, one-hot encoding, K-Means, decision tree, random forest, grid and randomized search, metrics |
| XGBoost | XGBoost classifier |
| Jupyter | Running the notebook |

The notebook also has a `%pip install xgboost` cell, so XGBoost is installed automatically if it is missing.

---

## How to run the notebook

1. Start Jupyter from the repository folder:
   ```bash
   jupyter notebook
   ```
   You can also open the folder in VS Code and select the `.venv` Python kernel.
2. Open **`Luis_Code.ipynb`**.
3. Run all cells from top to bottom (**Kernel → Restart & Run All**). Later cells use variables from earlier ones, so run them in order.

**The notebook reads the data from `data/dataset_.arff`**, a path relative to the repository folder. Start Jupyter from the repository folder, or change `path` in the imports cell.

**Run time:** about 1–2 hours on a laptop. The slowest steps are:
* the random forest and XGBoost hyperparameter searches (5 time-based folds each);
* the feature experiments and the without-descent / without-premise experiments;
* the final comparative analysis, which cross-validates all four models with the new features.

Results are reproducible with `RANDOM_STATE = 42`. XGBoost results can differ in the fourth decimal place on different machines or thread counts.

**Do not open the data file in Excel and re-save it.** Excel cuts files at 1,048,576 rows, so about a third of the crimes would be lost.

### Notebook outline

| Section | What it does |
|---|---|
| Imports and data loading | Reads the ARFF header for column names and loads the data with pandas |
| Exploring the data | Shape, missing values, crimes per year |
| Cleaning | Drops leaking or mostly empty columns, removes crimes with no person victim, recodes invalid values |
| Target | Keeps the 10 most common crime types (chosen from 2010–2016) |
| EDA | Class balance, correlation heatmap, strongest indicators per crime type |
| Time-based split and CV | Train 2010–2016, test 2017–2018; 5 expanding-window folds |
| Baselines | Majority class and decision tree (`GridSearchCV`) |
| Improvement models | Random forest and XGBoost (`RandomizedSearchCV`), confusion matrices, feature importance |
| Final improvements | New location features (lat/lon, K-Means zones) and time features (cyclical, weekend/night, default-time flags) |
| Experiments | XGBoost without victim descent and without premise; fairness check by victim descent |
| Comparative analysis | All four models with the new features: CV, training, test, top-3, macro F1, weighted F1 |

---

## Results summary (test set, January 2017–February 2018)

| Model | Test accuracy | Top-3 accuracy | Macro F1 |
|---|---|---|---|
| Majority class | 15.1% | 40.1% | 0.026 |
| Decision tree | 40.6% | 72.2% | 0.369 |
| Random forest | 42.0% | 73.1% | 0.361 |
| **XGBoost** | **43.7%** | **75.5%** | **0.392** |

All four models use the same cleaned data and the same features (original + new location and time features). Top-3 accuracy means the true crime type is among the model's 3 most likely guesses.

* **Without victim descent:** 43.0% (−0.7 points).
* **Without premise:** 29.0% (−14.6 points).

See `ProjectReport.md` for the full methodology, results, error analysis, and ethics discussion.

---

## References

* Dataset: [OpenML dataset 46894](https://www.openml.org/search?type=data&status=active&id=46894&sort=runs), City of Los Angeles (LAPD) crime data via data.gov
* [pandas](https://pandas.pydata.org) · [NumPy](https://numpy.org) · [Matplotlib](https://matplotlib.org) · [seaborn](https://seaborn.pydata.org) · [scikit-learn](https://scikit-learn.org) · [XGBoost](https://xgboost.readthedocs.io)
