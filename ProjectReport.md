# Project Report & Presentation Submission Guide

## Required Submission Elements:
- Each team member must upload all files to Canvas.
- Your submission must include: 
    - Expanded project proposal sections (with integrated instructor comments).
    - Exploratory Data Analysis (EDA) results and visualizations.
    - Baseline model implementation and results analysis.
    - Model improvement strategies, implementation, and results.
    - Individual contributions, milestones, next-week plan, and mitigation steps.
    - Finalized presentation slides and support files.

## 1. Title & Team Information
- Project Title: Predicting Crime Types in Los Angeles

| Name | NetID | Role |
|---|---|---|
| Luis Flores | laf129 | Baseline Lead and Data Cleaning |
| Kelley Jenkins | mnt61 | Model Improvement Lead |

## 2. Abstract
- Expanded abstract reflecting instructor feedback
- Motivation for project choice

- Police departments send patrols to areas with a high overall crime rate, but if the goal is to reduce one specific type of crime, like assault, the areas with a generally high crime rate may not be where the assaults are actually occurring. This wastes resources and unnecessarily over-polices residents. We attempt to predict what type of crime in Los Angeles is likely to occur, using where and when the crime happened, the premise of the occured crime, and victim attributes. The LA crime dataset from OpenML (1.5+ million reported crimes from 2010 to 2018, 25 attributes, about 14.6 million numeric values) was utililized for this task. The data was very noisy so we cleaned placeholder values, removed reports with no personal victim (i.e.e no victim sex or victim descent features.), after finding this feature leaked the label of Stolen Vehicle, and predicted the 10 most common crime types. Models were trained using on the years 2010-2016 and tested from the time period January 2017 - Feburary 2018. Time-based cross-validation was used for tuning. A majority class baseline (guessed only Battery - simple assault) identified roughly 15.7% (test accuracy) of the crimes and a tuned decision tree baseline reached 39.5%. Random forest and XGBoost, with added experiments such as time features, improved on both baseline models. XGBoost was the best model, with the highest metrics across the board: 43.7% accuracy, 75.5% top 3 accuracy, and macro-F1 of 0.392. Premise type drives the predictions as removing this feature lowered accuracy by 14.6 percentage points. To check bias, victim descent was removed. Accuracy for Black victims decreased by 10.2%. This indicates bias may be a consideration in this model. We conclude that this model can be effective as a supportive tool alongside human judgement but should never be used as the sole determinant. 

## 3. Problem Statement

- **Problem:** Given a crime's location, time and victim attributes, our models classify the type of a reported incident from its location, time, premise, and victim attributes. The models can show how much of  a crime type can be inferred from the characteristics of an incident. This is a 10 class classification problem. Models are always trained on past crimes and tested on future ones.

- **Why it matters:** A crime-specific predicition would let a department match patrols to a crime it wants to reduce rather than a general crime, could use resources better and reduce over-policing. Top-3 accuracy is very relevant since a dispatcher can prepare a short list of likely crimes rather than just do one.

- **How our understanding changed since the proposal**
1. **Time-based validation:**
    * Cross-validation uses 5 expanding window folds
    * Final test set (Jan 2017- Feb 2018) is used once, at the end.
    * Crime is used for training only if it was also **reported** before the cutoff.
2. **Leak in the victim fields:**
    * 99.8% of stolen vehicle reports have no victim sex or descent, most likely due the victim being a car not a person.
    * Once imputed as "Unknown", this identifies stolen vehicles almost perfectly.
    * We removed crimes with no person victim before choosing the 10 classes, robbery replaced stolen vehicles in the top-10 most common crime types.
3. **Hidden noise:** Dataset description warns about (0, 0) locations and rounded addresses but we also found
   * placeholder victim ages;
   * default times: 32.1% of identity thefts are recorded at exactly 12:00;
   * mostly-empty columns
4. **Premise is a strong feature.** Type of place is the strongest indicator for most crime types, but some nearly reveal the answer. We therefore test the best model without it as comparison.

## 4. Dataset Exploration
- Description of the dataset: source, key features, unique challenges (imbalance, missing values)
- EDA: statistical summaries, visualizations, and key observations
- Insights from EDA guiding model choices

- 25 attributes, about 14.6 million numeric values
- Link to Dataset on OpenML:
https://www.openml.org/search?type=data&status=active&id=46894&sort=runs

- The original source is the City of Los Angeles (LAPD) via data.gov. OpenML distributes it as an ARFF file. It suits the project because it is large, real, and noisy, it also doesn’t have a predefined task and its many crime and premise codes make it high-dimensional and sparse. Additionally, location, date, time, and victim attributes are included.

- Number of instances: 1,555,986
- Number of features: 25

| Attribute | Role | Range or values | Description |
|---|---|---|---|
| DR Number | Excluded | — | — |
| Date Reported | Excluded | — | — |
| Date Occurred | Input | 2010-01-01 to 2018-02-24 | Date of the crime, converted to month and day of week |
| Time Occurred | Input | 1 to 2359 (HHMM) | Time of day, converted to hour (0 to 23) |
| Area Name | Input | 21 LAPD areas | Police area where the crime occurred (e.g., 77th Street, Wilshire) |
| Reporting District | Excluded | — | — |
| Crime Code | Excluded | — | — |
| Crime Code Description | Target | 130 types; top 10 used (about 66% of crimes) | Type of crime |
| MO Codes | Excluded | — | — |
| Victim_Age | Input | 10 to 99 | Age of the victim in years |
| Victim Sex | Input | M, F, X, H (8.7% missing) | Sex of the victim |
| Victim Descent | Input | Letter codes (8.7% missing) | Descent of the victim (sensitive; also tested without) |
| Premise Code | Optional | 101 to 971 | Type of place (street, residence, etc.); partly leaks the crime type |
| Premise Description | Excluded | — | — |
| Weapon Used Code | Excluded | — | — |
| Weapon Description | Excluded | — | — |
| Status Code | Excluded | — | — |
| Status Description | Excluded | — | — |
| Crime Code 1 | Excluded | — | — |
| Crime Code 2 | Excluded | — | — |
| Crime Code 3 | Excluded | — | — |
| Crime Code 4 | Excluded | — | — |
| Address | Excluded | — | — |
| Cross Street | Excluded | — | — |
| Location | Excluded | — | — |


### Data description and visualization

* **Missing Data:** 

| Column                 | missing_count | missing_percent | dtype   |
|------------------------|--------------:|----------------:|---------|
| Crime Code 4           |     1,555,916 |       99.995501 | float64 |
| Crime Code 3           |     1,553,891 |       99.865359 | float64 |
| Crime Code 2           |     1,465,619 |       94.192300 | float64 |
| Cross Street           |     1,293,321 |       83.119064 | str     |
| Weapon Description     |     1,025,305 |       65.894230 | str     |
| Weapon Used Code       |     1,025,304 |       65.894166 | float64 |
| MO Codes               |       159,751 |       10.266866 | str     |
| Victim Descent         |       135,873 |        8.732277 | str     |
| Victim Sex             |       135,845 |        8.730477 | str     |
| Premise Description    |         2,828 |        0.181750 | str     |
| Crime Code Description |           347 |        0.022301 | str     |
| Premise Code           |            38 |        0.002442 | float64 |
| Location               |             9 |        0.000578 | str     |
| Crime Code 1           |             7 |        0.000450 | float64 |
| Status Code            |             1 |        0.000064 | str     |

* **Target:** Crime Code Description: the type of crime. We predict the 10 most common out of the orignal 130 crime types.
* **Inputs used in the baseline:** area, premise type, victim age, victim sex, victim descent, hour, day of week, and month.
* **Used only to build the time-based split:** The date the crime was reported. It is never used as a model input.

**Modeling Data:**

| Step | Crimes |
|---|---|
| Raw dataset | 1,555,986 |
| Remove crimes with no person victim (i.e. contained "Unknown" description for personal attributes) | 1,420,141 |
| Keep the 10 most common crime types | 972,832 |
| Train: occurred **and** reported before 2017 | 826,810 |
| Test: occurred January 2017–February 2018 | 141,887 |
| Excluded: occurred before 2017 but reported in 2017 or later | 4,135 |

**Target classes:**

| Crime type | Crimes | Share |
|---|---|---|
| Battery – simple assault | 152,411 | 15.7% |
| Burglary from vehicle | 128,250 | 13.2% |
| Burglary | 110,358 | 11.3% |
| Theft plain – petty ($950 & under) | 108,403 | 11.1% |
| Theft of identity | 104,452 | 10.7% |
| Intimate partner – simple assault | 91,189 | 9.4% |
| Vandalism – felony ($400 & over) | 75,425 | 7.8% |
| Assault with deadly weapon, aggravated assault | 70,521 | 7.2% |
| Vandalism – misdemeanor ($399 or under) | 69,197 | 7.1% |
| Robbery | 62,626 | 6.4% |

**Crimes per year (all data):** 170,769 (2010), 188,053 (2011), 188,323 (2012), 179,522 (2013), 181,797 (2014), 199,967 (2015), 207,642 (2016), 212,513 (2017), and 27,400 in 2018, which only covers January 1 to February 24.

*Figures:* 

- Crime per year:

![Screenshot](/images/cleaned_Luis/01_exploring-the-data.png)


- Top ten crimes (excluding data with "Unknown" Attributes):

![Screenshot](/images/cleaned_Luis/02_target-keep-the-10-most-common-crime-typ.png)




### Observations: distributions, correlations, outliers, and data cleaning

**Distributions.**
* **The classes are moderately balanced.** The largest class (simple assault, 15.7%) is about 2.4 times the smallest (robbery, 6.4%) and no class dominates.
* **Victim age** ranges from 10 to 99.
* **Victim sex** 50.9% male and 48.7% female.
* **Crime volume rose over time.** Reported crimes grew from about 171,000 in 2010 to about 213,000 in 2017.

**Missing values (raw data).**

| Column | Missing | Why | Decision |
|---|---|---|---|
| Crime Code 2, 3, 4 | 94.2–100% | Most crimes have only one offense | Excluded |
| Cross Street | 83.1% | Only filled in for intersections | Excluded |
| Weapon | 65.9% | Blank when no weapon was used | Excluded |
| MO Codes | 10.3% | How the crime was done; sometimes left out | Excluded |
| Victim Sex, Victim Descent | 8.7% | Crimes with no person victim | Those crimes removed in one model and kept in another for comparison |

**Correlations.**
* The four numeric features (victim age, hour, month, day of week) show no strong correlation with each other.

![Screenshot](/images/cleaned_Luis/03_correlation-heatmap-is-is-created-we-are.png)

| Row | Crime Type                                     | Feature                                         | Correlation | Absolute Correlation |
|----:|------------------------------------------------|-------------------------------------------------|------------:|---------------------:|
|  50 | ASSAULT WITH DEADLY WEAPON, AGGRAVATED ASSAULT | Premise Description_SIDEWALK                    |    0.183862 |             0.183862 |
|  51 | ASSAULT WITH DEADLY WEAPON, AGGRAVATED ASSAULT | Victim Sex_M                                    |    0.152914 |             0.152914 |
|  52 | ASSAULT WITH DEADLY WEAPON, AGGRAVATED ASSAULT | Victim Descent_B                                |    0.098027 |             0.098027 |
|  53 | ASSAULT WITH DEADLY WEAPON, AGGRAVATED ASSAULT | Victim Sex_F                                    |   -0.094745 |             0.094745 |
|  54 | ASSAULT WITH DEADLY WEAPON, AGGRAVATED ASSAULT | Victim Sex_Unknown                              |   -0.092826 |             0.092826 |
| ... | ...                                            | ...                                             |         ... |                  ... |
|  15 | VEHICLE - STOLEN                               | Victim Descent_H                                |   -0.250240 |             0.250240 |
|  16 | VEHICLE - STOLEN                               | Victim Descent_W                                |   -0.196478 |             0.196478 |
|  17 | VEHICLE - STOLEN                               | Premise Description_SINGLE FAMILY DWELLING      |   -0.188636 |             0.188636 |
|  18 | VEHICLE - STOLEN                               | Victim Descent_B                                |   -0.159014 |             0.159014 |
|  19 | VEHICLE - STOLEN                               | Premise Description_MULTI-UNIT DWELLING (APART... |  -0.139513 |             0.139513 |

**Outliers and placeholder values.**
* Crimes with no person victim (mostly stolen vehicles) have blank victim sex/descent and placeholder ages. We removed them in one model because those placeholders would give away the answer and kept the values in another model for comparison purposes.
* Victim ages of 0 or below were set to missing. Sex values X, H, and "-" and descent values "-" and X were set to missing. Missing values are filled in the pipeline with median for numbers and an "Unknown" category for text.

- Insights gained from EDA that inform next steps.

**Insights that shape the next steps.**
- Place and victim attributes carry most of the significance. Time features show very little correlation with crime type on their own.
- Placeholder or blank victim fields can leak the label.
- Location is only 21 areas. We can group together other location features to make more areas.


## 5. Methodology

### Baseline Approach
- Description and implementation of initial models
- Results: quantitative metrics and brief interpretation

**Models.**
* **Majority class (`DummyClassifier`):** always predicts the most common crime in the training years, battery – simple assault. It is the floor any useful model must beat.
* **Decision tree (`DecisionTreeClassifier`):**
  * **Inputs:** 8 features. Numeric: hour, day of week, month, victim age. Categorical: area, victim sex, victim descent, premise.
  * **Preprocessing:** numeric features use `SimpleImputer(strategy='median')`. Categorical features use `SimpleImputer(strategy='constant', fill_value='Unknown')` followed by `OneHotEncoder(handle_unknown='ignore')`.
  * **Tuning:** `GridSearchCV` over the 5 time-based folds, with `max_depth` in [6, 10, 14, 18] and `min_samples_leaf` in [100, 1000], scored by accuracy.

**Cross-validation folds:**
 
| Validate on | Train on | Training crimes | Validation crimes |
|---|---|---|---|
| 2012 | 2010–2011 | 232,921 | 119,644 |
| 2013 | 2010–2012 | 352,219 | 113,823 |
| 2014 | 2010–2013 | 466,422 | 113,054 |
| 2015 | 2010–2014 | 580,100 | 121,049 |
| 2016 | 2010–2015 | 701,997 | 120,547 |
 
**Results.** Best tree: `max_depth` 18, `min_samples_leaf` 100.

| Model | CV accuracy | Training accuracy | Test accuracy | Top-3 accuracy | Test macro F1 | Test weighted F1 |
|---|---|---|---|---|---|---|
| Majority class | 0.1550 | 0.1582 | 0.1513 | 0.4005 | 0.0263 | 0.0398 |
| Decision tree | 0.4129 | 0.4377 | 0.3950 | 0.7145 | 0.3482 | 0.3654 |


- Baseline Decision Tree CV Accuracy Heatmap
![Screenshot](/images/cleaned_Luis/04_baseline-decision-tree-classifier.png)

- Decision Tree Max Depth Train vs Validation
![Screenshot](/images/cleaned_Luis/05_baseline-decision-tree-classifier.png)

- Decision Tree Training Confusion Matrix
![Screenshot](/images/cleaned_Luis/06_decision-tree-train-set-metrics-confusio.png)

- Decision Tree Test Confusion Matrix
![Screenshot](/images/cleaned_Luis/07_decision-tree-test-set-metrics-confusion.png)

- Majority Class Training Confusion Matrix
![Screenshot](/images/cleaned_Luis/08.1_Majority_Class_Train_Confusion_Matrix.png)

- Majority Class Testing Confusion Matrix
![Screenshot](/images/cleaned_Luis/08_majority-class-test-set-metrics-confusio.png)

*Figures: decision tree tuning heatmap, train-vs-validation accuracy by depth, and confusion matrixes (from the notebook).*

**Interpretation.**
* Decision tree is more than 2.5 times as accurate as the majority class (39.5% vs 15.1%), and the true crime is among its top 3 guesses 71.5% of the time.
* **Crimes tied to a distinctive place are easy:** burglary from vehicle (streets, parking lots) and theft of identity (residences, default report times).
* **Crimes that can happen anywhere are hard:** violent crimes look alike in place, time, and victim, and the two vandalism classes differ only by dollar amount.

### Improved Methods
- Feature engineering, selection, high-dimensionality handling
- New or tuned models, implementation details with rationale
- Comparative analysis of baseline vs. improved methods

- The baseline results and error analysis pointed to the follwing weaknesses:
    - The 21 LAPD areas lump together very different neighborhoods. Crime types are drastically different in neighborhoods. Having neighborhoods lumped together provides a blury picture to actual crime for neighborhoods.
    - Time features were weak in the raw format. Humans know that the time 23:59 and 00:00 are right beside each other, but a model cannot differentiate this difference. 
    - A singular tree overfits ans is not very stable. The decisions tree had a relativly larger training accuracy compared to its validation accuracy. Additionally, a singular tree can not combine many weak signals very well.

- **Feature Engineering:**
    - **Location Features:** Latitude and longitude were parsed from the location field. (0,0) coordinates are used as a missing-value placeholder and were set to missing.
    - **K-Means Zones:** Coordinates were grouped into 50 neighborhood-sized zones using K-Means. The cluster was fit on the training years only and then applied to the test years. Crimes with missing coordinates get the category "Unknown"
    - **Cyclical encoding:** Hour, day of the week, and month were converted to a sone and cosine pair so that the end of a cycle is close to its beginning. For example, 11:00 PM is close to 1:00 AM. 
    - **Weekend and Nightlife Indicators:** Saturday and Sunday were explicitly identified with a variable. Additionally, nighttime was identified.
    - **Default-Time Flags:** Some records use placeholder times. We add noon and on-the-hour indicators. A placeholder time is useful for us as some crimes get a default time if they are reported over the phone.

- **Feature Set:** We tested each group of new features with XGBoost on the most recent validation fold. 

| Feature set | 2016 accuracy | 2016 top-3 |
|---|---|---|
| Original features | 0.4204 | 0.7453 |
| Original features + Location (lat/lon, K-Means zones) | 0.4239 | 0.7462 |
| Original features + Time: cyclical and weekend/night only | 0.4206 | 0.7459 |
| Original features + Time (cyclical, weekend/night, default times) | 0.4350 | 0.7548 |
| **+ Location + Time** | **0.4378** | **0.7562** |

- **High Dimensionality Handling:** Premise description has many categories. One-hot encoding turns these categories into a matrix. We relied on a tree-based model because they split on one indicator at a time and can handel high dimensional inputs. Additioanlly, K-Means itself is a dimensionality reduction tool for location, as two coordinates become a single category.

- **Models and Tuning:** Random forest was chosen as this model averages many decorrelated trees, which reduces the variance and overfitting of a single tree. Additionally, XGBoost was used. XGBoost builds trees one after another with each increment correcting the previous errors. We used multi:softprob in order to produce class probabilities as outputs. 

| Model | Tuning | Best settings |
|---|---|---|
| **Random forest** | `RandomizedSearchCV`, `n_iter=2`, 5 time-based folds. Grid: `n_estimators` [50, 100], `max_depth` [12, 20], `min_samples_leaf` [20], `max_features` ['sqrt'] | `n_estimators` 100, `max_depth` 20, `min_samples_leaf` 20, `max_features` sqrt |
| **XGBoost** | `RandomizedSearchCV`, `n_iter=4`, 5 time-based folds. Grid: `n_estimators` [100, 200], `max_depth` [4, 6], `learning_rate` [0.05, 0.1], `subsample` 0.8, `colsample_bytree` 0.8, `min_child_weight` 5 | `n_estimators` 200, `max_depth` 6, `learning_rate` 0.1, `subsample` 0.8, `colsample_bytree` 0.8, `min_child_weight` 5 |

**Feature selection.**
* We kept only inputs that are known before a crime happens (Area, Premise, Victim Sex, Victim Descent, Victim Age, Hour, Day of week, Month) and dropped columns that are mostly empty or describe the crime itself
* We tested removing victim descent (a sensitive feature) and premise (a near-leak) from the best model.


## 6. Experimental Results and Comparative Analysis
- Tabular and visual summaries of model performance
- Comparative charts showing before/after improvements

### All models with the original features

| Model | CV accuracy | Training accuracy | Test accuracy | Top-3 accuracy | Test macro F1 | Test weighted F1 |
|---|---|---|---|---|---|---|
| Majority class | 0.1550 | 0.1582 | 0.1513 | 0.4005 | 0.0263 | 0.0398 |
| Decision tree | 0.4129 | 0.4377 | 0.3950 | 0.7145 | 0.3482 | 0.3654 |
| Random forest | 0.4089 | 0.4252 | 0.3981 | 0.7232 | 0.3309 | 0.3567 |
| XGBoost | 0.4382 | 0.4546 | 0.4199 | 0.7450 | 0.3724 | 0.3915 |
 
### All models with the new location and time features (final comparison)
 
All four models use the same features. The tree and forest keep their tuned settings, and XGBoost uses its best settings.
 
| Model | CV accuracy | Training accuracy | Test accuracy | Top-3 accuracy | Test macro F1 | Test weighted F1 |
|---|---|---|---|---|---|---|
| Majority class | 0.1550 | 0.1582 | 0.1513 | 0.4005 | 0.0263 | 0.0398 |
| Decision tree | 0.4260 | 0.4586 | 0.4061 | 0.7218 | 0.3691 | 0.3861 |
| Random forest | 0.4335 | 0.4616 | 0.4200 | 0.7307 | 0.3614 | 0.3853 |
| **XGBoost** | **0.4571** | **0.4761** | **0.4366** | **0.7548** | **0.3924** | **0.4115** |

*Figure: Comparative Analysis bar chart (CV, training, test, and top-3 accuracy) from the notebook.*

![Screenshot](/images/cleaned_Luis/14_Comparative_Analysis_All_Models.png)

### Before vs after the new features (test set)
 
| Model | Test accuracy (before → after) | Top-3 (before → after) | Macro F1 (before → after) |
|---|---|---|---|
| Decision tree | 39.5% → 40.6% (+1.1) | 71.5% → 72.2% | 0.348 → 0.369 |
| Random forest | 39.8% → 42.0% (+2.2) | 72.3% → 73.1% | 0.331 → 0.361 |
| XGBoost | 42.0% → 43.7% (+1.7) | 74.5% → 75.5% | 0.372 → 0.392 |

**Findings:**
* **XGBoost with the new features is the best model:** 43.7% test accuracy, 75.5% top-3 accuracy, and macro F1 0.392.
* **Top-3 accuracy is much higher accuracy than accuracy for every model.** For a dispatch tool, the XGBoosts short list contains the right crime about 3 times out of 4 (75.5% top-3).

### Experiments with the best model (XGBoost + new features)
 
| Model | Test accuracy | Top-3 accuracy | Macro F1 | Weighted F1 |
|---|---|---|---|---|
| XGBoost + new features | 0.4366 | 0.7548 | 0.3924 | 0.4115 |
| Without victim descent | 0.4296 | 0.7489 | 0.3833 | 0.4028 |
| Without premise | 0.2902 | 0.5913 | 0.2445 | 0.2617 |
 
* **Without victim descent:** accuracy drops only 0.7 points and top-3 by 0.6. The model barely depends on this sensitive feature, so it can be removed at a small accuracy cost.
* **Without premise:** accuracy falls 14.6 points, to 29.0%. Premise drives much of the model.

**Fairness check: test accuracy by victim descent.**
 
| Victim descent | Crimes | With descent | Without descent | Change |
|---|---|---|---|---|
| H (Hispanic) | 56,487 | 0.4257 | 0.4189 | −0.0067 |
| W (White) | 35,575 | 0.4770 | 0.4735 | −0.0035 |
| B (Black) | 26,411 | 0.3790 | 0.3718 | −0.0072 |
| O (Other) | 15,190 | 0.4804 | 0.4724 | −0.0080 |
| A (Other Asian) | 4,426 | 0.5219 | 0.4966 | −0.0253 |
| Other codes | 3,798 | 0.3478 | 0.3302 | −0.0176 |

### Error analysis
 
* **Misdemeanor vs felony vandalism.**
  * The two classes are defined by the dollar amount of damage, which no feature captures. They happen at the same premises, at the same times, to similar victims.
* **Assault types overlap.** Simple assault, intimate partner assault, and assault with a deadly weapon differ by the victim–offender relationship and whether a weapon was used, and both are excluded because they describe the crime itself.
* **Street crimes default to burglary from vehicle.** It is the most common crime at streets and parking lots, so uncertain street crimes (robbery, assault with a deadly weapon) are often predicted as it.

### Ethics: bias risks in predictive policing

* **Feedback loop.**
  * The data covers *reported* crimes not crimes overall.
  * A model trained on it can send more patrols to the same places, which then produces more reports there. Could result in over-policing
  * **Victim descent is sensitive.** Using race or ethnicity to direct policing can result in tagerting particular communities. Removing it only costs 0.7 points so a real tool should leave it out.
  * **Errors have consequences.** At 44% accuracy, the model should support human judgement with top-3 suggestions, not replace it.

## 7. Team Contributions
| Name            | Contribution                          | Section(s) Authored / Tasks Completed |
|-----------------|---------------------------------------|---------------------------------------|
| Luis Flores | Baseline lead and data cleaning. Loaded and standardized the data, cleaned placeholder values, removed crimes with no person victim, built the time-based split and cross-validation, and ran the majority-class and decision tree baselines with their evaluation. | Data cleaning, EDA, baseline models and evaluation |
| Kelley Jenkins | Model improvement lead. Built the Random Forest and XGBoost models with randomized hyperparameter search, the model comparison table, and the feature-importance analysis. | Improvement models, model comparison, feature importance |
## 8. Next Steps & Mitigation Plan
- Planned remaining tasks for final week, responsibilities, and checkpoints
- Plan if data/tasks/models require change or team dynamics shift

**Potential Future Contributions:** 
- Widen the hyperparameter search and class weighting for the weaker crime types.
- Group similar crime types together to see if a we can get a broad idea of crime types for a specific area.
- Train a model that only considers location and time in order to see if we can accurately predict crimes in real-time. 
## 9. References & Links
- Cite all data sources, packages, and relevant literature

* **Dataset:** OpenML Dataset, Los Angeles crime data 2010-2018:
<https://www.openml.org/search?type=data&status=active&id=46894&sort=runs>

* **Packages:**
* pandas: <https://pandas.pydata.org>
* NumPy: <https://numpy.org>
* Matplotlib: <https://matplotlib.org>
* seaborn: <https://seaborn.pydata.org>
* scikit-learn: <https://scikit-learn.org>
* XGBoost: <https://xgboost.readthedocs.io>

* **Code Repository:**
<https://github.com/LF01489/IntroML-PredictCrimeLA>


## 10. Submission Checklist
- [ ] Expanded project proposal with feedback integrated
- [ ] EDA with visual and statistical findings
- [ ] Baseline and improved methods/results
- [ ] Team contributions table
- [ ] Future/mitigation plans
- [ ] Slides, code (.ipynb or .md/.py), and pdf ready for upload
