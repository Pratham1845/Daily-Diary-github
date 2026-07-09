
# Day 14 – Decision Tree Algorithm

## 1. Topics Covered
- Introduction to Decision Trees.
- Decision nodes and leaf nodes.
- Root node and branches.
- Working principle of Decision Tree.
- Classification and Regression Trees.
- Gini Impurity.
- Entropy and Information Gain.

## 2. Concepts Learned

### Decision Tree
A Decision Tree is a supervised machine learning algorithm used for classification and regression tasks. It makes predictions by dividing data into smaller groups based on conditions applied to input features.

### Structure of a Decision Tree
A decision tree contains the following components:

- Root Node: The first node that represents the complete dataset.
- Decision Node: A node where a condition or test is applied to divide the data.
- Branch: A connection between nodes representing the outcome of a condition.
- Leaf Node: The final node that provides the predicted output.

### Entropy
Entropy measures the uncertainty or impurity present in a dataset. Lower entropy indicates that the observations are more concentrated in particular classes.

### Information Gain
Information Gain measures how much uncertainty is reduced after splitting a dataset based on a particular feature. A decision tree uses this concept to identify useful splitting features.

### Gini Impurity
Gini Impurity measures the probability of incorrectly classifying a randomly selected observation if it is labelled according to the class distribution in a group. It is another criterion used for selecting splits in decision trees.

## 3. Practical Work
- Imported DecisionTreeClassifier from Scikit-learn.
- Prepared a sample classification dataset.
- Trained a Decision Tree model.
- Generated predictions.
- Evaluated the model using accuracy.
- Explored tree visualization.
- Examined how different splitting criteria affect tree construction.

## 4. Learning Outcome
I understood the structure and working of Decision Trees. I learned how a model uses decision rules to divide data and generate predictions. I also gained knowledge of entropy, information gain, and Gini impurity.
