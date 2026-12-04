# Predicting Cardiovascular Disease from Framingham Baseline and Early Follow-up Risk Factors

A statistical learning analysis of the Framingham Heart Study longitudinal teaching dataset. It began as my final project for STAT 432 (Basics of Statistical Learning) at the University of Illinois Urbana-Champaign, and I later revised the study design.

## Start here

**`framingham_landmark_revision.ipynb`** is the current analysis and the full code behind my programming supplement. It runs from top to bottom with `frmgham.csv` in the same folder.

## The question

Can a participant's risk factors at the first exam (Period 1), together with how far those factors moved by the second exam (Period 2), predict a first cardiovascular event after the second exam?

- **Data:** Framingham Heart Study longitudinal teaching data (`frmgham.csv`)
- **Sample:** 3,642 participants who attended both exams, had no CHD or stroke at Period 1, and had no CVD event before Period 2
- **Outcome:** a first CVD event after the Period 2 exam (20.1% of the sample)
- **Predictors:** 12 Period 1 values (age, sex, BMI, blood pressure, cholesterol, glucose, smoking, diabetes, blood pressure medication, heart rate) plus the Period 1 to Period 2 change in 7 continuous variables

## What changed from the course project

The change features are only known at Period 2. In the course project, events were counted from Period 1, and 152 of the 885 events happened before the Period 2 exam. For those people, the predictors were measured after the event. The course project also did not remove 17 people who had a stroke at Period 1.

The revision starts prediction at Period 2 and removes those cases.

| | Course project | Revision |
| --- | --- | --- |
| Sample | 3,794 | 3,642 |
| Event rate | 23.3% | 20.1% |
| Validation AUC, logistic regression | 0.757 | 0.742 |
| Validation AUC, random forest | 0.754 | 0.716 |
| Test AUC, final model | 0.758 | 0.697 |

## Methods

The data are split 60/20/20 into training, validation, and test sets, stratified by outcome. Numeric columns are imputed with the median and yes/no columns with the most frequent value, both fitted on the training set only. Logistic regression and a random forest are tuned with 5-fold stratified cross-validation on ROC-AUC, with balanced class weights. The model with the higher validation AUC (logistic regression) is evaluated once on the test set.

## Results (revision)

| Metric | Validation | Test |
| --- | --- | --- |
| Logistic regression ROC-AUC | 0.742 | 0.697 |
| Random forest ROC-AUC | 0.716 | not evaluated |
| Recall, final model | 0.671 | 0.653 |
| Precision, final model | 0.350 | 0.329 |

## Repository contents

- `framingham_landmark_revision.ipynb`: the current analysis, with all output and figures
- `frmgham_jiezhou_pr.ipynb`: the original STAT 432 final project, kept unchanged (also includes K-Means clustering)
- `frmgham_jiezhou_pr.pdf`: the original project exported with output
- `frmgham.csv`: the dataset

## Reproducibility

A single seed (`RANDOM_STATE = 42`) is used for the data split, the models, and cross-validation. The code uses only pandas, numpy, matplotlib, seaborn, and scikit-learn.

## Limitations

- The imputers and the scaler are fitted on the whole training set before cross-validation, so each validation fold has a small influence on them. A `Pipeline` would be stricter.
- The outcome is a yes or no label. It does not use the time to the event or treat death from other causes as a competing risk.
- The results apply to people who were alive and event free at the Period 2 exam.
