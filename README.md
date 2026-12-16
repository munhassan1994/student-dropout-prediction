# Predicting Student Dropout Early
I built a model that predicts which university students will drop out, and tested how early it can make that prediction.

## The problem
Dropping out costs students time and money, and costs universities resources. Predicting it early matters because the university will have a chance to support students before it's too late.

## Data
- This data comes from UCI Machine Learning Repository, "Predict Students' Dropout and Academic Success".
- It includes 4,424 students, each with 36 attributes that describe them. 
- We want to predict the target, which has three classes: Graduate, Dropout and Enrolled.
- We have 50% Graduates, 32% Dropouts and 18% Enrolled (still studying after the normal course length).
- Credit: original authors Realinho et al. (2022), licence CC BY 4.0

## Research question
How early can we predict dropout, and how much performance do we lose by predicting earlier?
I used three main moments:
- A (at enrollment): background, family and financial information.
- B (after semester 1): A plus semester 1 results.
- C (after semester 2): B plus semester 2 results.

## Approach
- I explored the data: class proportions, how dropouts and graduates differ, first-semester zero grades, and financial factors.
- I created a baseline model which is a majority-class baseline that always predicts Graduate.
- I then compared three different models, logistic regression, random forest and gradient boosting using 5-fold stratified cross-validation.
- I compared the mean and standard deviation of the three models. I focused on macro F1 and Dropout recall, because accuracy is misleading with imbalanced classes.
- I compared models with and without class weights to see how they affect the recall for each class.
- I ran the model on the test set, for final evaluation, not to make a decision. 
- I chose three moments in time to know when is the best time to predict early dropouts.
- I ran a data leakage check with and without financial columns.
- I added a zero grade feature to check for relevance.
- I examined the model's weights to see which features push predictions towards or away from Dropout.
- I conducted a fairness check to compare Dropout recall for female and male students, then tested removing Gender.
## Results
- The baseline model produced a macro F1 of 0.22, compared with 0.70 for balanced logistic regression in cross-validation.

**Early prediction (cross-validation):**

| Moment | Macro F1 (CV) | Dropout recall | Enrolled recall |
|---|---|---|---|
| A: enrollment | 0.567 | 0.59 | 0.49 |
| B: + semester 1 | 0.680 | 0.71 | 0.55 |
| C: + semester 2 | 0.710 | 0.74 | 0.60 |


- At enrollment, macro F1 ranges from 0.52 to 0.57, depending on whether fee and debt information is available.
- Moment B reaches about 96% of the full model's macro F1 (0.68 vs 0.71), a whole semester earlier.
- On the untouched test set, the recommended model (Moment B, balanced logistic regression, without Gender) scored a macro F1 of 0.65 and a Dropout recall of 0.67, almost the same Dropout recall as the full-year model (0.68).
- The strongest signals were 1st semester courses passed relative to courses enrolled (pass rate), semester 1 grades, and whether tuition fees were up to date. Grades at admission had almost no weight.
- The zero-grade feature I engineered added almost nothing in macro F1 (from 0.680 to 0.682), which is a 0.002 change and is within the normal variation, because other semester 1 columns had the same information.