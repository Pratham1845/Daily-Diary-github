
# Day 15 – Regularisation: Ridge and Lasso Regression

## 1. Topics Covered
- Introduction to overfitting and underfitting.
- Introduction to regularisation.
- Ridge Regression (L2 regularisation).
- Lasso Regression (L1 regularisation).
- Regularisation parameter.
- Feature coefficient reduction.
- Comparison of Linear, Ridge, and Lasso Regression.

## 2. Concepts Learned

### Overfitting
Overfitting occurs when a machine learning model learns the training data too closely, including noise and unnecessary patterns. Such a model may perform well on training data but poorly on unseen data.

### Underfitting
Underfitting occurs when a model is too simple to capture the important patterns in the training data. It generally performs poorly on both training and testing data.

### Regularisation
Regularisation is a technique used to control model complexity by adding a penalty term to the model's loss function. It helps reduce overfitting and can improve generalisation.

### Ridge Regression (L2 Regularisation)
Ridge Regression is a regularised version of Linear Regression. It adds a penalty based on the squared values of model coefficients. It reduces the magnitude of coefficients but generally does not make them exactly zero.

### Lasso Regression (L1 Regularisation)
Lasso Regression adds a penalty based on the absolute values of model coefficients. It can reduce some coefficients to exactly zero, which makes it useful for feature selection.

### Regularisation Parameter
The regularisation parameter controls the strength of the penalty applied to the model. A larger penalty generally results in stronger coefficient shrinkage.

## 3. Practical Work
- Imported Ridge and Lasso from Scikit-learn.
- Prepared a regression dataset.
- Trained a Linear Regression model.
- Trained Ridge and Lasso models.
- Compared model predictions.
- Examined the effect of regularisation on model coefficients.
- Explored how regularisation can help control overfitting.

## 4. Learning Outcome
I understood how Ridge and Lasso Regression help control model complexity. I learned the difference between L1 and L2 regularisation and how these techniques can improve model generalisation.
