
# Day 17 – Random Forest Algorithm

## 1. Topics Covered
- Introduction to ensemble learning.
- Introduction to Random Forest.
- Concept of multiple decision trees.
- Bootstrap sampling.
- Random feature selection.
- Voting and averaging.
- Random Forest classification and regression.

## 2. Concepts Learned

### Ensemble Learning
Ensemble learning is a machine learning approach that combines predictions from multiple models to produce a final prediction. The objective is to improve prediction performance, stability, or generalisation.

### Random Forest
Random Forest is an ensemble machine learning algorithm that combines multiple Decision Trees to make predictions. It can be used for both classification and regression tasks.

### Working of Random Forest
Random Forest generally works through the following steps:
1. Different samples are selected from the training dataset using bootstrap sampling.
2. Multiple Decision Trees are created using these samples.
3. Random subsets of features are considered when selecting splits.
4. Each tree generates its own prediction.
5. Predictions are combined to produce the final output.

### Bootstrap Sampling
Bootstrap sampling is a method in which samples are selected from the original dataset with replacement. It allows different decision trees to be trained on different samples.

### Voting and Averaging
- Classification: Predictions from different trees are combined using majority voting.
- Regression: Predictions are generally combined by calculating their average.

### Feature Importance
Feature importance indicates how much a particular feature contributes to the predictive decisions made by a model, according to the model's importance measure.

## 3. Practical Work
- Imported RandomForestClassifier from Scikit-learn.
- Prepared a sample classification dataset.
- Split data into training and testing sets.
- Trained a Random Forest model.
- Generated predictions.
- Evaluated model performance.
- Explored feature importance.

## 4. Learning Outcome
I understood the working principle of Random Forest and learned how combining multiple decision trees can improve prediction stability. I also learned about ensemble learning, bootstrap sampling, voting, and feature importance.
