Predicting Cardiovascular Disease from Framingham Baseline and Early Follow-up Risk Factors

A statistical learning analysis of the Framingham Heart Study longitudinal dataset, built as a final project for STAT 432 (Basics of Statistical Learning) at the University of Illinois Urbana-Champaign.

Overview

This project asks whether a participant's baseline (Period 1) health measurements, together with how those measurements change by the next exam (Period 2), can predict their future risk of cardiovascular disease (CVD).

Dataset: Framingham Heart Study longitudinal data (frmgham.csv), publicly available for teaching purposes
Sample: 3,794 participants who attended both Period 1 and Period 2 exams and were free of prevalent coronary heart disease at Period 1
Outcome: Incident CVD over the full study follow-up (23.3% of the sample)
Predictors: Period 1 baseline values (age, sex, BMI, blood pressure, cholesterol, glucose, smoking, diabetes, heart rate) plus the Period 1-to-2 change in the continuous variables
Methods

Unsupervised learning: K-Means clustering on six standardized baseline variables (age, BMI, systolic/diastolic blood pressure, cholesterol, glucose). K=2 was selected using both the elbow method and silhouette score. The resulting clusters were not built using CVD status, but showed a clear split in CVD incidence (33.7% vs. 15.2%).

Supervised learning: Logistic regression and random forest classifiers, tuned with 5-fold stratified cross-validation on the training set (optimizing ROC-AUC), compared on a held-out validation set, and evaluated once on a test set. Both models used class_weight='balanced' to account for class imbalance.

Key Results
Metric	Validation	Test
Logistic Regression AUC	0.757	0.758
Random Forest AUC	0.754	—
Recall (final model)	—	0.706
Precision (final model)	—	0.399

Logistic regression was selected as the final model. Age, sex, systolic blood pressure, diastolic blood pressure, and glucose were the strongest predictors, consistent with both the exploratory data analysis and the unsupervised clustering results.

Repository Contents
final_project_jiezhou.ipynb — full analysis notebook (data processing, EDA, clustering, modeling, results)
build_notebook.py — script that programmatically regenerates the notebook end-to-end
frmgham.csv — Framingham dataset (if included)
Reproducibility

A single random seed (RANDOM_STATE = 42) is used throughout for data splitting, K-Means initialization, and cross-validation. The notebook runs top to bottom in a clean environment using only pandas, numpy, matplotlib, seaborn, and scikit-learn.

Limitations

Because the CVD outcome spans the participant's entire follow-up rather than only the period after Period 2, it is possible for a small number of events to have occurred between Period 1 and Period 2, meaning some change features could partly reflect the consequences of the event rather than purely predict it. See the notebook's Introduction and Results sections for a full discussion.
