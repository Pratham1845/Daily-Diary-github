
# Day 16 – Label Encoding and One-Hot Encoding

## 1. Topics Covered
- Introduction to categorical data.
- Numerical and categorical features.
- Need for feature encoding.
- Label Encoding.
- One-Hot Encoding.
- Ordinal and nominal data.
- Encoding using Scikit-learn.

## 2. Concepts Learned

### Categorical Data
Categorical data represents information divided into groups or categories. Examples include department names, job roles, education levels, and employment types.

### Feature Encoding
Feature encoding is the process of converting categorical information into numerical representations so that machine learning algorithms can process it.

### Label Encoding
Label Encoding assigns a numerical value to each category. For example, categories such as Low, Medium, and High may be represented using numerical labels.

It is important to understand that assigning numbers to unordered categories may introduce an artificial order. Therefore, the encoding technique should be selected according to the nature of the data and the algorithm.

### One-Hot Encoding
One-Hot Encoding converts each category into a separate binary column. Each column contains 0 or 1 depending on whether the observation belongs to that category.

For example, a Department column containing HR, Sales, and IT can be converted into three separate columns.

### Nominal and Ordinal Data
- Nominal Data: Categories without any natural order, such as department or city.
- Ordinal Data: Categories having a meaningful order, such as Low, Medium, and High.

## 3. Practical Work
- Identified categorical columns in a dataset.
- Applied Label Encoding.
- Applied One-Hot Encoding.
- Used Scikit-learn preprocessing tools.
- Compared encoded and original data.
- Examined the resulting feature columns.
- Explored the importance of selecting an appropriate encoding technique.

## 4. Learning Outcome
I understood how categorical data can be converted into numerical form. I learned the difference between Label Encoding and One-Hot Encoding and understood how encoding helps prepare datasets for machine learning algorithms.
