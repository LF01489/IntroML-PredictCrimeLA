# Project Progress Report Title: 

*Predicting Where Crimes Type are in Los Angeles by Crime Location, Time, and Victim Attributes*

** Every team member **NEEDS** to submit the files on CANVAS.**

## Team

- Name (NetID): Expanded roles and current contributions.
- Luis Flores, laf129, [Baseline Lead, Data Cleaning]
- Kelley Jenkins, mnt61, [Model Improvement Lead]

## Project Abstract
- Refined abstract, incorporating instructor comments.
- Police departments send patrols to areas with a high overall crime rate, but if the goal is to reduce one specific type of crime, like assault, the areas with a generally high crime rate may not be where the assaults are actually occurring. This wastes resources and unnecessarily over-polices residents. We want to predict what type of crime in Los Angeles is likely to occur, using what is known ahead of time: the location of the crime, the time of day, the day of week, the month and the attributes of the victim. Additionally, we would like to see if there can even be a strong prediction for guessing locations where certain types of crimes occur.

- To achieve this we will use the LA crime dataset from OpenML (1.5+ million reported crimes from 2010 to 2018, 25 attributes, about 14.6 million numeric values). The data is very noisy so we will clean the noise, build baselines using majority class and decision tree models and then improve the model using random forest and extreme gradient boosting (XGBoost). The majority class in the modeling data is Battery - simple assault at roughly 15.7% of the crimes. We will compare simple baselines with stronger models using accuracy, top-3 accuracy, f-score, and actual police reports of crime types in the given areas. If crime type can be predicted, police departments could target patrols to specific crimes instead of the general crime areas.


## Problem Statement

One of the most common ways police attempt to reduce crime is predictive policing. This practice is where police use data to find hot spots for crime and then send officers to patrol those areas. One of the problems associated with predictive policing is that certain regions are over-policed. A cause of over-policing is the lack of a defined goal. A defined goal, in this case, refers to the particular type of crime that police officers are trying to bring down. For example, if a police department is trying to reduce assault, it could just send patrols to the area with the highest crime rate. However, just because an area has a high crime rate does not mean that the assault rate is high. It could be the case that the assault rate in this high-crime area is extremely low. Police would be wasting resources in this area, and residents would be subject to an increased police presence. We want to predict what type of crime is likely to occur in Los Angeles given where it happens (area and type of premise), when it happens (hour, day of week, and month), and who the victim is (age, sex, and descent). This is important because it would let police target the specific types of crime they want to stop, use their resources more efficiently, and prevent over-policing of residents.

### How the task changed since the proposal
* 1. **Time based validation:** We train on past years and validate on the next year.
* 2. **Decision tree instead of logistic regression:** Our inputs are mostly categories
* 3. **A leak in the victim fields. 99.8% of stolen vehicle reports have no victim sex or descent:** Next step could be removing crimes with no person victims in order to stop data leakage moving forward
* 4. **Hidden noise:** missing victim ages were filled with placeholders, some locations are recorded as (0, 0)

### Benchmark
* **Majority class:** always predicts battery – simple assault. 14.0% test accuracy.
* **Decision tree:** 48.3% test accuracy (depth 18, at least 100 crimes per leaf), partly inflated by the stolen-vehicle leak.

### Success measures
* **Accuracy:** how often the model guesses the right crime.
* **Top-3 accuracy:** how often the right crime is in the model's top 3 guesses.
* **F1 score for each crime type:** checks that the model does well on every crime, not just the common ones.
* **Test on 2017–2018:** The model is scored on real LAPD reports from years it never saw. This replaces the outside police reports we planned to use in the proposal.

### What we hope to achieve
We want to see how well we can guess the type of crime from where it happened, when it happened, and who the victim was, and which crimes are easiest to guess. This could help police focus on specific crimes and avoid over-policing neighborhoods.

## Dataset
- Data description and visualization (figures/tables as relevant).

### Data description and visualization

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

- Top ten crimes (including data with "Unkown Attributes):

![alt text](image-1.png)

- Top ten crimes (excluding data with "Unkown Attributes):

![alt text](image-13.png)



- Observations of distributions, correlations, outlier detection, and data cleaning.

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

(With "Unknown Variables):

![alt text](image-2.png)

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
4. Location is only 21 areas. We can group together other location features to make more areas.

## Methodology

### Baseline method implementation
- Description of baseline model(s) attempted.

1. **Majority-class baseline.** Always predicts the most common training class (Battery – simple assault).
2. **Decision tree.** Used a grid search over `max_depth` (6, 10, 14, 18) and `min_samples_leaf` (100, 1000). Five yearly time-based folds. The best setting was depth 18 with `min_samples_leaf` 100.

- Results: quantitative metrics and qualitative observations.
**Note: These results are  for the model that includes "Unknown" variables and that excludes the "Unknown" variable.

| Model | CV accuracy | Train accuracy | Test accuracy | Test macro F1 | Test weighted F1 |
|---|---:|---:|---:|---:|---:|
| Majority class | 15.5% | 15.8% | 15.1% | 3% | 4% |
| Decision tree (depth 18, leaf 100) | 41.3% | 43.8% | 39.5% | 35% | 37% |

Decision tree accuracy by validation year: 2012: 42.6%, 2013: 42.8%, 2014: 40.9%, 2015: 40.1%, 2016: 40.0%.

**Decision tree, per-class results on the test set (2017 – Feb 2018):**

| Crime category | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Assault with deadly weapon | 34% | 11% | 17% |
| Battery – simple assault | 29% | 21% | 24% |
| Burglary | 37% | 48% | 42% |
| Burglary from vehicle | 47% | 86% | 61% |
| Intimate partner assault | 42% | 35% | 38% |
| Robbery | 35% | 19% | 24% |
| Theft of identity | 44% | 48% | 46% |
| Theft plain | 31% | 52% | 39% |
| Felony vandalism | 59% | 32% | 41% |
| Misdemeanor vandalism | 34% | 10% | 16% |

**Qualitative observations.**
* The decision tree is about 2.6 times as accurate as the majority-class baseline: 39.5% to 15.1%.
* The strongest class is **Burglary from vehicle** with an F1 of 0.61 and recall of 86%.
* The weakest classes are **Misdemeanor vandalism** with an F1 of 0.16 and  recall of 10% and **Assault with deadly weapon** woth an F1 of 0.17 and a recall of 11%. The tree rarely predicts these, and they are usually labeled as something else.
* The tree overfits a little as the training accuracy (43.8%) is higher than CV (41.3%) and test (39.5%).

- Discussion of results: What do baseline results reveal about the problem/data?

* **There is a signal but it is weak.** 
* **Macro F1 (35%) is lower than weighted F1 (37%).** The model does better on larger or specific classes and struggles with classes that look alike.
* **Accuracy slowly declines in later years** This suggests crime patterns drift over time and that a model trained on the past gets a little worse the further ahead it predicts.

- Visual or tabular summaries as appropriate.
**Majority-Class Model**
Report(Train):
**Majority class training accuracy: 0.1511**

| Crime category                                          | Precision | Recall | F1-score |  Support |
|---------------------------------------------------------|----------:|-------:|---------:|---------:|
| Assault with deadly weapon, aggravated assault          |      0.00 |   0.00 |     0.00 |   58,468 |
| Battery – simple assault                                |      0.15 |   1.00 |     0.26 |  130,825 |
| Burglary                                                |      0.00 |   0.00 |     0.00 |   95,185 |
| Burglary from vehicle                                   |      0.00 |   0.00 |     0.00 |  107,597 |
| Intimate partner – simple assault                       |      0.00 |   0.00 |     0.00 |   76,893 |
| Theft of identity                                       |      0.00 |   0.00 |     0.00 |   89,756 |
| Theft plain – petty ($950 & under)                      |      0.00 |   0.00 |     0.00 |   93,023 |
| Vandalism – felony ($400 & over, all church vandalisms) |      0.00 |   0.00 |     0.00 |   62,410 |
| Vandalism – misdemeanor ($399 or under)                 |      0.00 |   0.00 |     0.00 |   59,977 |
| Vehicle – stolen                                        |      0.00 |   0.00 |     0.00 |   91,716 |
| **Accuracy**                                            |           |        |     0.15 |  865,850 |
| **Macro avg**                                           |      0.02 |   0.10 |     0.03 |  865,850 |
| **Weighted avg**                                        |      0.02 |   0.15 |     0.04 |  865,850 |

![alt text](image-3.png)

Report(Test):
**Majority class test accuracy: 0.14**

| Crime category                                          | Precision | Recall | F1-score |  Support |
|---------------------------------------------------------|----------:|-------:|---------:|---------:|
| Assault with deadly weapon, aggravated assault          |      0.00 |   0.00 |     0.00 |   11,996 |
| Battery – simple assault                                |      0.14 |   1.00 |     0.25 |   21,464 |
| Burglary                                                |      0.00 |   0.00 |     0.00 |   14,882 |
| Burglary from vehicle                                   |      0.00 |   0.00 |     0.00 |   20,482 |
| Intimate partner – simple assault                       |      0.00 |   0.00 |     0.00 |   14,153 |
| Theft of identity                                       |      0.00 |   0.00 |     0.00 |   12,017 |
| Theft plain – petty ($950 & under)                      |      0.00 |   0.00 |     0.00 |   15,047 |
| Vandalism – felony ($400 & over, all church vandalisms) |      0.00 |   0.00 |     0.00 |   12,864 |
| Vandalism – misdemeanor ($399 or under)                 |      0.00 |   0.00 |     0.00 |    9,135 |
| Vehicle – stolen                                        |      0.00 |   0.00 |     0.00 |   21,319 |
| **Accuracy**                                            |           |        |     0.14 |  153,359 |
| **Macro avg**                                           |      0.01 |   0.10 |     0.02 |  153,359 |
| **Weighted avg**                                        |      0.02 |   0.14 |     0.03 |  153,359 |

**Majority-Class("Unknown Data Removed)**
Results(train):
**Majority class training accuracy: 0.1582**

| Crime category                                          | Precision | Recall | F1-score |  Support |
|---------------------------------------------------------|----------:|-------:|---------:|---------:|
| Assault with deadly weapon, aggravated assault          |      0.00 |   0.00 |     0.00 |   58,464 |
| Battery – simple assault                                |      0.16 |   1.00 |     0.27 |  130,825 |
| Burglary                                                |      0.00 |   0.00 |     0.00 |   95,177 |
| Burglary from vehicle                                   |      0.00 |   0.00 |     0.00 |  107,594 |
| Intimate partner – simple assault                       |      0.00 |   0.00 |     0.00 |   76,890 |
| Robbery                                                 |      0.00 |   0.00 |     0.00 |   52,743 |
| Theft of identity                                       |      0.00 |   0.00 |     0.00 |   89,745 |
| Theft plain – petty ($950 & under)                      |      0.00 |   0.00 |     0.00 |   92,998 |
| Vandalism – felony ($400 & over, all church vandalisms) |      0.00 |   0.00 |     0.00 |   62,403 |
| Vandalism – misdemeanor ($399 or under)                 |      0.00 |   0.00 |     0.00 |   59,971 |
| **Accuracy**                                            |           |        |     0.16 |  826,810 |
| **Macro avg**                                           |      0.02 |   0.10 |     0.03 |  826,810 |
| **Weighted avg**                                        |      0.03 |   0.16 |     0.04 |  826,810 |

Results(test):

**Majority class test accuracy: 0.1513**

| Crime category                                          | Precision | Recall | F1-score |  Support |
|---------------------------------------------------------|----------:|-------:|---------:|---------:|
| Assault with deadly weapon, aggravated assault          |      0.00 |   0.00 |     0.00 |   11,995 |
| Battery – simple assault                                |      0.15 |   1.00 |     0.26 |   21,464 |
| Burglary                                                |      0.00 |   0.00 |     0.00 |   14,880 |
| Burglary from vehicle                                   |      0.00 |   0.00 |     0.00 |   20,481 |
| Intimate partner – simple assault                       |      0.00 |   0.00 |     0.00 |   14,153 |
| Robbery                                                 |      0.00 |   0.00 |     0.00 |    9,858 |
| Theft of identity                                       |      0.00 |   0.00 |     0.00 |   12,016 |
| Theft plain – petty ($950 & under)                      |      0.00 |   0.00 |     0.00 |   15,041 |
| Vandalism – felony ($400 & over, all church vandalisms) |      0.00 |   0.00 |     0.00 |   12,864 |
| Vandalism – misdemeanor ($399 or under)                 |      0.00 |   0.00 |     0.00 |    9,135 |
| **Accuracy**                                            |           |        |     0.15 |  141,887 |
| **Macro avg**                                           |      0.02 |   0.10 |     0.03 |  141,887 |
| **Weighted avg**                                        |      0.02 |   0.15 |     0.04 |  141,887 |

![alt text](image-4.png)

**Decision Tree Model("Unknown Data Kept)**

![alt text](image-5.png)

![alt text](image-6.png)

* Decision Tree Model Confusion Matrix
- Train
Report:

**Decision tree training accuracy: 0.5159**

| Crime category                                          | Precision | Recall | F1-score |  Support |
|---------------------------------------------------------|----------:|-------:|---------:|---------:|
| Assault with deadly weapon, aggravated assault          |      0.47 |   0.22 |     0.30 |   58,468 |
| Battery – simple assault                                |      0.39 |   0.27 |     0.32 |  130,825 |
| Burglary                                                |      0.41 |   0.48 |     0.44 |   95,185 |
| Burglary from vehicle                                   |      0.53 |   0.88 |     0.66 |  107,597 |
| Intimate partner – simple assault                       |      0.41 |   0.44 |     0.42 |   76,893 |
| Theft of identity                                       |      0.53 |   0.58 |     0.55 |   89,756 |
| Theft plain – petty ($950 & under)                      |      0.40 |   0.55 |     0.46 |   93,023 |
| Vandalism – felony ($400 & over, all church vandalisms) |      0.57 |   0.36 |     0.44 |   62,410 |
| Vandalism – misdemeanor ($399 or under)                 |      0.51 |   0.12 |     0.20 |   59,977 |
| Vehicle – stolen                                        |      0.99 |   1.00 |     0.99 |   91,716 |
| **Accuracy**                                            |           |        |     0.52 |  865,850 |
| **Macro avg**                                           |      0.52 |   0.49 |     0.48 |  865,850 |
| **Weighted avg**                                        |      0.52 |   0.52 |     0.49 |  865,850 |

![alt text](image-7.png)

- Test 
Report:
**Test accuracy: 0.4828**

| Crime category                                          | Precision | Recall | F1-score | Support |
|---------------------------------------------------------|----------:|-------:|---------:|--------:|
| Assault with deadly weapon, aggravated assault          |      0.28 |   0.17 |     0.21 |  11,996 |
| Battery – simple assault                                |      0.32 |   0.23 |     0.27 |  21,464 |
| Burglary                                                |      0.38 |   0.47 |     0.42 |  14,882 |
| Burglary from vehicle                                   |      0.51 |   0.87 |     0.64 |  20,482 |
| Intimate partner – simple assault                       |      0.43 |   0.35 |     0.38 |  14,153 |
| Theft plain – petty ($950 & under)                      |      0.34 |   0.51 |     0.41 |  15,047 |
| Vandalism – felony ($400 & over, all church vandalisms) |      0.55 |   0.33 |     0.42 |  12,864 |
| Vandalism – misdemeanor ($399 or under)                 |      0.35 |   0.10 |     0.16 |   9,135 |
| Vehicle – stolen                                        |      0.98 |   0.87 |     0.92 |  21,319 |
| **Accuracy**                                            |           |        |     0.48 | 153,359 |
| **Macro avg**                                           |      0.46 |   0.44 |     0.43 | 153,359 |
| **Weighted avg**                                        |      0.48 |   0.48 |     0.46 | 153,359 |

![alt text](image-8.png)

**Decision Tree Model("Unknown Data Removed)**

![alt text](image-9.png)

![alt text](image-10.png)
Results(train):
**Decision tree training accuracy: 0.4377**

| Crime category                                          | Precision | Recall | F1-score |  Support |
|---------------------------------------------------------|----------:|-------:|---------:|---------:|
| Assault with deadly weapon, aggravated assault          |      0.39 |   0.16 |     0.22 |   58,464 |
| Battery – simple assault                                |      0.36 |   0.27 |     0.30 |  130,825 |
| Burglary                                                |      0.40 |   0.49 |     0.44 |   95,177 |
| Burglary from vehicle                                   |      0.49 |   0.87 |     0.63 |  107,594 |
| Intimate partner – simple assault                       |      0.41 |   0.43 |     0.42 |   76,890 |
| Robbery                                                 |      0.43 |   0.23 |     0.30 |   52,743 |
| Theft of identity                                       |      0.53 |   0.58 |     0.55 |   89,745 |
| Theft plain – petty ($950 & under)                      |      0.38 |   0.54 |     0.44 |   92,998 |
| Vandalism – felony ($400 & over, all church vandalisms) |      0.57 |   0.35 |     0.44 |   62,403 |
| Vandalism – misdemeanor ($399 or under)                 |      0.50 |   0.12 |     0.20 |   59,971 |
| **Accuracy**                                            |           |        |     0.44 |  826,810 |
| **Macro avg**                                           |      0.44 |   0.41 |     0.39 |  826,810 |
| **Weighted avg**                                        |      0.44 |   0.44 |     0.41 |  826,810 |

![alt text](image-11.png)

Results (test):
**Decision tree test accuracy: 0.3950**

| Crime category                                          | Precision | Recall | F1-score |  Support |
|---------------------------------------------------------|----------:|-------:|---------:|---------:|
| Assault with deadly weapon, aggravated assault          |      0.34 |   0.11 |     0.17 |   11,995 |
| Battery – simple assault                                |      0.29 |   0.21 |     0.24 |   21,464 |
| Burglary                                                |      0.37 |   0.48 |     0.42 |   14,880 |
| Burglary from vehicle                                   |      0.47 |   0.86 |     0.61 |   20,481 |
| Intimate partner – simple assault                       |      0.42 |   0.35 |     0.38 |   14,153 |
| Robbery                                                 |      0.35 |   0.19 |     0.24 |    9,858 |
| Theft of identity                                       |      0.44 |   0.48 |     0.46 |   12,016 |
| Theft plain – petty ($950 & under)                      |      0.31 |   0.52 |     0.39 |   15,041 |
| Vandalism – felony ($400 & over, all church vandalisms) |      0.59 |   0.32 |     0.41 |   12,864 |
| Vandalism – misdemeanor ($399 or under)                 |      0.34 |   0.10 |     0.16 |    9,135 |
| **Accuracy**                                            |           |        |     0.40 |  141,887 |
| **Macro avg**                                           |      0.39 |   0.36 |     0.35 |  141,887 |
| **Weighted avg**                                        |      0.39 |   0.40 |     0.37 |  141,887 |

![alt text](image-12.png)


### Improvements and other methods implementation
- Feature engineering, feature selection, high dimensionality mitigation. 

* **Feature engineering already done:** hour (from HHMM time), day of week, and month from the occurrence date. Year is left out so that test years are not unseen values.
* **Feature selection:** we dropped columns that are mostly empty (Crime Code 2–4, Cross Street, Weapon, MO Codes), identifiers (DR Number, reporting district), and columns that are only known after the fact (status). We also removed the reported date from the inputs.
* **Feature importance (XGBoost, preliminary):** summed over each original feature, premise type carried the most importance, then victim sex and descent, with area far behind and the time features each below 0.3%.
* **High dimensionality:** premise type creates about 300 one-hot columns. We have not yet reduced this. The planned fix is to group rare premise types into an "Other" category.

- Potentially better fit model proposed here. Explain why is it a better fit. 

We propose **XGBoost** as the main model, with Random Forest as a comparison.
* Our inputs are mostly categorical with many levels and interactions.
* Random Forest reduces the variance of a single deep tree by averaging many trees.
* XGBoost builds trees one after another, each correcting the previous errors, so it can fit weaker patterns.
- Show implementation, hypertuning.  

Both models use the same preprocessing pipeline and the same five yearly time-based folds as the baseline. Because the data is large (about 800,000 training rows), we used `RandomizedSearchCV` on small grids to keep computation low.

| Model | Search | Best parameters |
|---|---|---|
| Random Forest | 2 of 4 combinations: `n_estimators` (50, 100), `max_depth` (12, 20), `min_samples_leaf` 20, `max_features` sqrt | 100 trees, depth 20 |
| XGBoost | 4 of 8 combinations: `n_estimators` (100, 200), `max_depth` (4, 6), `learning_rate` (0.05, 0.1), `subsample` 0.8, `colsample_bytree` 0.8, `min_child_weight` 5 | 200 trees, depth 6, learning rate 0.1 |

**Results (run on the earlier data version that still included Vehicle – Stolen and not Robbery):**

| Model | CV accuracy | Train accuracy | Test accuracy | Test macro F1 | Test weighted F1 |
|---|---:|---:|---:|---:|---:|
| Decision tree | 50.3% | 51.6% | 48.3% | 42.9% | 46.4% |
| Random Forest | 49.9% | 50.7% | 50.0% | 42.0% | 46.5% |
| XGBoost | 52.6% | 53.3% | 52.0% | 45.8% | 49.7% |

On this earlier data, XGBoost was the best model on every metric: about 1.98 points of test accuracy above Random Forest and 3.7 points above the decision tree, and the highest macro F1. Random Forest was not clearly better than the tree on macro F1. Misdemeanor vandalism remained the weakest class for all three models with an XGBoost F1 of about 0.14.

> **Note.** The numbers in this last table come from the version of the pipeline that kept crimes with no person victim. Vehicle – Stolen was one of the classes and was predicted at F1 of 0.92–0.98, which increases accuracy and macro F1. 

- Propose what you will do in the remaining week. 

1. **Rerun Random Forest and XGBoost on the cleaned dataset** (no person-less crimes, Robbery included) using the shared pipeline, and report them next to the baselines in one table.
2. **Add finer location features** (latitude and longitude from the Location column, or reporting district), since location is important and currently we only use 21 areas.
3. **Reduce premise dimensionality** by grouping rare premise types then compare against the full version.
4. **Add the metrics top-3 accuracy and per-class results**

## Teaming Strategy
- Individual team member contributions.

| Name            | Contribution                          | Section(s) Authored / Tasks Completed |
|-----------------|---------------------------------------|---------------------------------------|
| Luis Flores | Baseline lead and data cleaning. Loaded and standardized the data, cleaned placeholder values, removed crimes with no person victim, built the time-based split and cross-validation, and ran the majority-class and decision tree baselines with their evaluation. | Data cleaning, EDA, baseline models and evaluation |
| Kelley Jenkins | Model improvement lead. Built the Random Forest and XGBoost models with randomized hyperparameter search, the model comparison table, and the feature-importance analysis. | Improvement models, model comparison, feature importance |


## Mitigation Plan

- Key milestones or tasks to be completed by project end.
- Finish model improvements, completely finalize Exploratory Data Analysis
- Rerun Random Forest and XGBoost on the cleaned data, add location features, and add top-3 accuracy
- Who is responsible for each task?
- We are working according to a general outline, separately, and then combining the best of both notebooks after a discussion. 
- Luis: data cleaning, EDA, baselines. Kelley: Random Forest, XGBoost, tuning, feature importance. Both: merging into the final notebook, slides, and recording.
- Timeline/checkpoints to ensure on-time submission.
- Finish final notebook by by 11/24
- Work and finish slides and record by 11/30
- What if you fail? 
- If we fail we will try to see if the data can be further cleaned to reduce garbage in-garbage out. If further cleaning can not be done, then the objective for the project will be adjusted to work with the dataset. 

