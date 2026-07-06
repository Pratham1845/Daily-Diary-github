
# Day 11 – Advanced Data Preprocessing

## 1. Topics Covered
- Data cleaning techniques.
- Handling numerical and categorical features.
- Feature selection basics.
- Train-test split.
- Feature scaling.
- Standardisation and normalisation.
- Introduction to preprocessing pipelines.

## 2. Concepts Learned

### Numerical and Categorical Features
Numerical features contain measurable values such as age, salary, and working hours. Categorical features represent groups or labels such as department, job role, and location.

### Train-Test Split
Train-test splitting is a technique used to divide a dataset into separate training and testing portions.

- Training data: Used to teach the model and identify patterns.
- Testing data: Used to evaluate how well the trained model performs on unseen data.

### Feature Scaling
Feature scaling is a preprocessing technique used to bring numerical features to comparable scales. It is particularly useful for algorithms that are sensitive to differences in feature magnitudes.

### Standardisation
Standardisation transforms numerical values so that they have approximately zero mean and unit standard deviation. Scikit-learn provides `StandardScaler` for this purpose.

### Normalisation
Normalisation commonly refers to rescaling values into a specified range, often between 0 and 1. Scikit-learn provides `MinMaxScaler` for this operation.

### Feature Selection
Feature selection is the process of choosing relevant input variables for a machine learning model. It can help reduce unnecessary information and improve model simplicity.

## 3. Practical Work
- Separated numerical and categorical columns.
- Applied train-test splitting using Scikit-learn.
- Practised standardisation using `StandardScaler`.
- Practised normalisation using `MinMaxScaler`.
- Explored basic feature selection concepts.
- Examined the importance of preprocessing before model training.

## 4. Learning Outcome
I understood how advanced preprocessing techniques prepare data for machine learning algorithms. I learned the purpose of train-test splitting, feature scaling, and feature selection, and how these techniques support model development.
