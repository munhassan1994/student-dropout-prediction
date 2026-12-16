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