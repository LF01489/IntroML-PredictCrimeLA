# Project Progress Report Title: 

*Predicting Where Crimes Type are in Los Angeles by Crime Location, Time, and Victim Attributes*

** Every team member **NEEDS** to submit the files on CANVAS.**

## Team

- Name (NetID): Expanded roles and current contributions.
- Luis Flores, laf129, [Baseline Lead, Data Cleaning]
- Kelley Jenkins, mnt61, [Model Improvement Lead]

## Project Abstract
- [ ] Refined abstract, incorporating instructor comments.
- Police departments send patrols to areas with a high overall crime rate, but if the goal is to reduce one specific type of crime, like assault, the areas with a generally high crime rate may not be where the assaults are actually occurring. This wastes resources and unnecessarily over-polices residents. We want to predict what type of crime in Los Angeles is likely to occur, using what is known ahead of time: the location of the crime, the time of day, the day of week, the month and the attributes of the victim. Additionally, we would like to see if there can even be a strong prediction for guessing locations where certain types of crimes occur.

- To achieve this we will use the LA crime dataset from OpenML (1.5+ million reported crimes from 2010 to 2018, 25 attributes, about 14.6 million numeric values). The data is very noisy so we will clean the noise, build baselines using majority class and decision tree models and then improve the model using random forest and extreme gradient boosting (XGBoost). The majority class for this dataset is Battery - simple assault at roughly 14.89% of the crimes. We will compare simple baselines with stronger models using accuracy, top-3 accuracy, f-score, and actual police reports of crime types in the given areas. If crime type can be predicted, police departments could target patrols to specific crimes instead of the general crime areas.


## Problem Statement
- [ ] Expanded explanation, addressing all feedback and what has been learned about the dataset and the task since the project proposal.

## Dataset
- [ ] Data description and visualization (figures/tables as relevant).

### Data description and visualization

* **Source:** [OpenML dataset](https://www.openml.org/search?type=data&status=active&id=46894&sort=runs), City of Los Angeles (LAPD) crime records published on data.gov. ARFF format, loaded with pandas:
* **Size:** 1,555,986 crimes × 25 attributes, from January 1, 2010 to February 24, 2018. That is about 11.5 million non-missing numeric values, or about 14.6 million with the Location column split into latitude and longitude, so it is above the 10-million-float requirement.
* **Target:** Crime Code Description, the type of crime (130 types in the raw data). We predict the 10 most common.
* **Inputs used in the baseline:** area (21 LAPD areas), premise type (297 types in the modeling data), victim age, victim sex, victim descent, and hour, day of week, and month, all derived from the date and time the crime occurred.
* **Used only to build the time-based split:** the date the crime was reported. It is never a model input.

**From raw data to modeling data:**

| Step | Crimes |
|---|---|
| Raw dataset | 1,555,986 |
| Remove crimes with no person victim (mostly stolen vehicles) | 1,420,141 |
| Keep the 10 most common crime types (chosen from 2010–2016 only) | 972,832 |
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


- [ ] Observations of distributions, correlations, outlier detection, and data cleaning.

### Observations: distributions, correlations, outliers, and data cleaning

**Distributions.**
* **The classes are moderately balanced.** The largest class (simple assault, 15.7%) is about 2.4 times the smallest (robbery, 6.4%), and no class dominates. Accuracy is therefore meaningful, but we also report macro F1 so the smaller classes count equally.
* **Victim age** ranges from 10 to 99, with a median of 36 (middle half 26–50).
* **Victim sex** is nearly evenly split in the modeling data (50.9% male, 48.7% female).

**Missing values (raw data).**

| Column | Missing | Why | Decision |
|---|---|---|---|
| Crime Code 2, 3, 4 | 94.2–100% | Most crimes have only one offense | Excluded |
| Cross Street | 83.1% | Only filled in for intersections | Excluded |
| Weapon | 65.9% | Blank when no weapon was used | Excluded |
| MO Codes | 10.3% | How the crime was done; sometimes left out | Excluded |
| Victim Sex, Victim Descent | 8.7% | Crimes with no person victim | Those crimes removed (see outliers below) |

- [ ] Insights gained from EDA that inform next steps.

## Methodology

### Baseline method implementation
- [ ] Description of baseline model(s) attempted.
- [ ] Results: quantitative metrics and  qualitative observations.
- [ ] Discussion of results: What do baseline results reveal about the problem/data?
- [ ] Visual or tabular summaries as appropriate.

### Improvements and other methods implementation
- [ ] Feature engineering, feature selection, high dimensionality mitigation. 
- [ ] Potentially better fit model proposed here. Explain why is it a better fit. 
- [ ] Show implementation, hypertuning.  
- [ ] Propose what you will do in the remaining week. 

## Teaming Strategy
- [ ] Individual team member contributions.

| Name            | Contribution                          | Section(s) Authored / Tasks Completed |
|-----------------|---------------------------------------|---------------------------------------|
| [ ] Team Member | What where how                        |

(Add additional rows as needed for each member.)


## Mitigation Plan

- [ ] Key milestones or tasks to be completed by project end.
- Finish model improvements, completely finalize Exploratory Data Analysis
- [ ] Who is responsible for each task?
- We are working according to a general outline, separately, and then combining the best of both notebooks after a discussion. 
- [ ] Timeline/checkpoints to ensure on-time submission.
- Finish final notebook 11/25/26
- Work and finish slides and record also by 11/30/26
- [ ] What if you fail? 
- If we fail we will try to see if the data can be further cleaned to reduce garbage in-garbage out. If further cleaning can not be done, then the objective for the project will be adjusted to work with the dataset. 


