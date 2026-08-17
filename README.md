-------------------------------------------------------
Ridge and Lasso Regression on Diabetes Dataset
-------------------------------------------------------
Machine Learning | Regularization | Scikit-learn

This experiment explores Ridge and Lasso Regression and compares their performance with standard Linear Regression using the Diabetes dataset from Scikit-learn.

The main goal is to understand how regularization helps control model complexity and prevent overfitting.

🎯 Objective

To implement and compare:

📈 Linear Regression
🟦 Ridge Regression (L2 Regularization)
🟩 Lasso Regression (L1 Regularization)

The models are evaluated using Mean Squared Error (MSE) and R² Score.

📂 Dataset

The experiment uses the built-in Diabetes Dataset provided by Scikit-learn.

Dataset details:

Samples: 442
Features: 10
Target: Quantitative measure of disease progression
from sklearn.datasets import load_diabetes

diabetes = load_diabetes()
X = diabetes.data
y = diabetes.target

⚙️ Workflow
Diabetes Dataset
       │
       ▼
Train / Test Split
       │
       ├───────────────┐
       │               │
       ▼               ▼
Linear Regression   Regularization
                       │
                ┌──────┴──────┐
                ▼             ▼
             Ridge          Lasso
               │              │
               └──────┬───────┘
                      ▼
                GridSearchCV
                      │
                      ▼
               Model Evaluation
                      │
             ┌────────┴────────┐
             ▼                 ▼
            MSE              R² Score

🔧 Implementation
1. Train-Test Split

The dataset is divided into:

80% Training Data
20% Testing Data
X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42
)

2. Linear Regression

A standard Linear Regression model is trained as the baseline model.

3. Ridge Regression

Ridge Regression applies L2 regularization.

The following alpha values are tested using GridSearchCV:

0.1
1
10

4. Lasso Regression

Lasso Regression applies L1 regularization, which can also shrink some feature coefficients to zero.

The following values are tested:

0.001
0.01
0.1

📊 Model Evaluation

Each model is evaluated using:

Mean Squared Error
MSE = Average of squared prediction errors


Lower MSE → Better performance

R² Score
R² = Proportion of variance explained by the model


Higher R² → Better performance

🏆 Model Comparison

The program automatically displays the best hyperparameters and performance of each model.

Best Ridge Alpha : ...
Best Lasso Alpha : ...

-------------------------------------------------------
Model               MSE            R2 Score
-------------------------------------------------------
Linear Regression   ...            ...
Ridge Regression    ...            ...
Lasso Regression    ...            ...


This makes it easy to determine which regularization technique performs best on the test data.

🧠 Key Concepts Learned
Ridge Regression — L2

Ridge adds a penalty based on the squared magnitude of coefficients.

It helps:

Reduce large coefficients
Handle multicollinearity
Improve model stability
Reduce overfitting
Lasso Regression — L1

Lasso adds a penalty based on the absolute magnitude of coefficients.

It can:

Reduce model complexity
Shrink coefficients toward zero
Perform automatic feature selection
Produce simpler models
🔍 Why GridSearchCV?

Instead of manually choosing the regularization strength, GridSearchCV tests multiple values using 5-fold cross-validation and selects the best-performing parameter.

GridSearchCV(model, parameters, cv=5)


This provides a systematic way to tune the models.

📌 Technologies
Python
NumPy
Scikit-learn
Machine Learning
Regression
Cross-Validation
Hyperparameter Tuning

📁 Project Structure
Experiment-3/
│
├── ridge_lasso_diabetes.py
└── README.md

🚀 How to Run

Clone the repository and run:

python ridge_lasso_diabetes.py


Make sure Scikit-learn is installed:

pip install scikit-learn

💭 Conclusion

This experiment demonstrates the practical difference between ordinary regression and regularized regression.

By comparing Linear, Ridge, and Lasso Regression, we can understand
