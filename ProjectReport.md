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
- Project Title
- Team Member Names, NetIDs, and assigned roles

## 2. Abstract
- Expanded abstract reflecting instructor feedback
- Motivation for project choice

- Police departments send patrols to areas with a high overall crime rate, but if the goal is to reduce one specific type of crime, like assault, the areas with a generally high crime rate may not be where the assaults are actually occurring. This wastes resources and unnecessarily over-polices residents. We want to predict what type of crime in Los Angeles is likely to occur, using what is known ahead of time: the location of the crime, the time of day, the day of week, the month and the attributes of the victim. Additionally, we would like to see if there can even be a strong prediction for guessing locations where certain types of crimes occur. To achieve this we will use the LA crime dataset from OpenML (1.5+ million reported crimes from 2010 to 2018, 25 attributes, about 14.6 million numeric values). The data is very noisy so we will clean the noise, build baselines using majority class and decision tree models and then improve the model using random forest and extreme gradient boosting (XGBoost). The majority class in the modeling data is Battery - simple assault at roughly 15.7% of the crimes. We will compare simple baselines with stronger models using accuracy, top-3 accuracy, f-score, and actual police reports of crime types in the given areas. We will then run a experiment using XGBoost without Victim Descent to check if removing sensitive demographic features hurts performance or improves fairness and without Premise Code to verify how much the model relies on premise leakage versus genuine spatio-temporal patterns. If crime type can be predicted, police departments could target patrols to specific crimes instead of the general crime areas.

## 3. Problem Statement
- Clarify problem scope, importance, and how understanding of the dataset/task evolved since your proposal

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

![alt text](image.png)

- Top ten crimes (excluding data with "Unkown Attributes):

![alt text](image-13.png)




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

(Without Unknown Variables):

![alt text](image-14.png)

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

### Improved Methods
- Feature engineering, selection, high-dimensionality handling
- New or tuned models, implementation details with rationale
- Comparative analysis of baseline vs. improved methods

## 6. Experimental Results and Comparative Analysis
- Tabular and visual summaries of model performance
- Comparative charts showing before/after improvements

## 7. Team Contributions
| Name            | Contribution                          | Section(s) Authored / Tasks Completed |
|-----------------|---------------------------------------|---------------------------------------|
| Luis Flores | Baseline lead and data cleaning. Loaded and standardized the data, cleaned placeholder values, removed crimes with no person victim, built the time-based split and cross-validation, and ran the majority-class and decision tree baselines with their evaluation. | Data cleaning, EDA, baseline models and evaluation |
| Kelley Jenkins | Model improvement lead. Built the Random Forest and XGBoost models with randomized hyperparameter search, the model comparison table, and the feature-importance analysis. | Improvement models, model comparison, feature importance |
## 8. Next Steps & Mitigation Plan
- Planned remaining tasks for final week, responsibilities, and checkpoints
- Plan if data/tasks/models require change or team dynamics shift

## 9. References & Links
- Cite all data sources, packages, and relevant literature

## 10. Submission Checklist
- [ ] Expanded project proposal with feedback integrated
- [ ] EDA with visual and statistical findings
- [ ] Baseline and improved methods/results
- [ ] Team contributions table
- [ ] Future/mitigation plans
- [ ] Slides, code (.ipynb or .md/.py), and pdf ready for upload
