Predicting Cardiovascular Disease from Framingham Baseline and Early Follow-up Risk Factors

A statistical learning analysis of the Framingham Heart Study longitudinal dataset, built as a final project for STAT 432 (Basics of Statistical Learning) at the University of Illinois Urbana-Champaign.

Overview

This project asks whether a participant's baseline (Period 1) health measurements, together with how those measurements change by the next exam (Period 2), can predict their future risk of cardiovascular disease (CVD).

Dataset: Framingham Heart Study longitudinal data (frmgham.csv), publicly available for teaching purposes
Sample: 3,794 participants who attended both Period 1 and Period 2 exams and were free of prevalent coronary heart disease at Period 1
Outcome: Incident CVD over the full study follow-up (23.3% of the sample)
Predictors: Period 1 baseline values (age, sex, BMI, blood pressure, cholesterol, glucose, smoking, diabetes, heart rate) plus the Period 1-to-2 change in the continuous variables
Methods

Unsupervised learning. K-Means clustering on six standardized baseline variables (age, BMI, systolic and diastolic blood pressure, cholesterol, glucose). K=2 was selected using both the elbow method and the silhouette score (0.241 at K=2, falling steadily thereafter). The clusters were not built using CVD status, but they showed a clear split in CVD incidence: 33.7% in the higher-risk cluster versus 15.2% in the lower-risk one.

Supervised learning. Logistic regression and random forest classifiers, tuned with 5-fold stratified cross-validation on the training set (optimizing ROC-AUC), compared on a held-out validation set, and evaluated once on a test set. Both models used class_weight='balanced' to account for class imbalance. The data were split 60/20/20 into training, validation, and test sets, and the imputers and scaler were fitted on the training set only.

Key Results
Metric	Validation	Test
Logistic regression ROC-AUC	0.757	0.758
Random forest ROC-AUC	0.754	not evaluated — the test set was reserved for the final model
Recall, final model	0.706	0.706
Precision, final model	0.394	0.399

Logistic regression was selected as the final model. Age, sex, systolic blood pressure, diastolic blood pressure, and glucose were the strongest predictors, consistent with both the exploratory data analysis and the unsupervised clustering results.

Repository Contents
frmgham_jiezhou_pr.ipynb — full analysis notebook (data processing, EDA, clustering, modeling, results)
frmgham_jiezhou_pr.pdf — the notebook exported with all output and figures
frmgham.csv — the Framingham teaching dataset used by the notebook
Reproducibility

A single random seed (RANDOM_STATE = 42) is used throughout for data splitting, K-Means initialization, and cross-validation. The notebook runs top to bottom in a clean environment using only pandas, numpy, matplotlib, seaborn, and scikit-learn, with frmgham.csv in the same directory.

Limitations

The CVD outcome spans the participant's entire follow-up rather than only the period after Period 2. A small number of events could therefore have occurred between Period 1 and Period 2, which means some change features may partly reflect the consequences of an event rather than purely predict it. See the notebook's Introduction and Results sections for a full discussion.
