Task-03: Decision Tree Classifier – Bank Marketing Dataset
Overview

The goal of this task is to build a decision tree classifier to predict whether a customer will purchase a product or service based on their demographic and behavioral data.

We use the Bank Marketing dataset from the UCI Machine Learning Repository
.
.
Requirements

Make sure you have Python installed (>=3.7).
Install dependencies with:

pip install pandas scikit-learn matplotlib seaborn

 Files

bank.csv → Dataset containing customer demographics and behavior.

decision_tree_classifier.py → Python script for training and evaluating the decision tree model.

Usage

Run the script:

python decision_tree_classifier.py

Steps in the Script
1. Load Dataset
df = pd.read_csv("bank.csv", sep=";")

2. Encode Categorical Features

Convert text columns (job, marital, education, etc.) into numbers using Label Encoding.

3. Train-Test Split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

4. Train Decision Tree
clf = DecisionTreeClassifier(criterion="entropy", max_depth=5, random_state=42)
clf.fit(X_train, y_train)

5. Evaluate Model

Accuracy Score

Classification Report (Precision, Recall, F1-Score)

Confusion Matrix (Heatmap)

6. Visualize Decision Tree
plot_tree(clf, feature_names=X.columns, class_names=["No", "Yes"], filled=True)

 Example Output
Accuracy
Model Accuracy: 0.87

Confusion Matrix

A heatmap showing correct vs. incorrect predictions.

Decision Tree Plot

A visual representation of how the decision tree splits features (e.g., age, job, balance, contact, etc.) to decide Yes/No for purchase.

Conclusion

A Decision Tree Classifier can effectively predict customer purchase behavior.

The model highlights important features such as age, job type, balance, and contact method.

This helps businesses target the right customers for marketing campaigns.