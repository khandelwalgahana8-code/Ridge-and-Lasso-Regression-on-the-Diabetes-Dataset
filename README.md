Ridge and Lasso Regression on the Diabetes Dataset
📌 Objective

To implement and compare Linear Regression, Ridge Regression, and Lasso Regression using the Diabetes dataset available in Scikit-learn.

🧰 Technologies Used
Python
Scikit-learn
Linear Regression
Ridge Regression
Lasso Regression
GridSearchCV
Mean Squared Error (MSE)
R² Score
📊 Dataset

The experiment uses the built-in Diabetes dataset from sklearn.datasets.

The dataset contains 442 samples and 10 features related to diabetes progression.

🔬 Methodology
Load the Diabetes dataset.
Split the data into training and testing sets using an 80:20 ratio.
Train a standard Linear Regression model.
Train a Ridge Regression model and use GridSearchCV to find the best alpha value from:
0.1
1
10
Train a Lasso Regression model and use GridSearchCV to find the best alpha value from:
0.001
0.01
0.1
Evaluate all three models using:
Mean Squared Error (MSE)
R² Score
Compare the performance of the models.
📈 Evaluation Metrics

Mean Squared Error (MSE): Measures the average squared difference between actual and predicted values. Lower values indicate better performance.

R² Score: Measures how well the model explains the variance in the target variable. Higher values indicate better performance.

🧪 Models Compared
Model	Regularization	Hyperparameter Tuning
Linear Regression	None	No
Ridge Regression	L2	Yes
Lasso Regression	L1	Yes
💡 Key Learning Outcomes
Understand the concept of regularization in regression.
Learn how Ridge (L2) regularization helps reduce the impact of large coefficients.
Learn how Lasso (L1) regularization can perform feature selection by shrinking coefficients toward zero.
Use GridSearchCV for hyperparameter tuning.
Compare regression models using MSE and R² metrics.
🚀 Conclusion

This experiment demonstrates how regularization techniques can be used to improve and control regression models. Linear, Ridge, and Lasso Regression are evaluated on the same dataset, allowing their performance to be compared using standardized evaluation metrics.

The complete implementation is available in the Python source file included in this repository.

📁 Files
Experiment-3/
│
├── ridge_lasso_diabetes.py
└── README.md

🏷️ Tags

Python Machine Learning Regression Ridge Regression Lasso Regression Scikit-learn GridSearchCV Diabetes Dataset
