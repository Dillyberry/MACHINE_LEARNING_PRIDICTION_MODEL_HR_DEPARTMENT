This project applies Supervised Machine Learning through Multiple Linear Regression to estimate employee salaries using quantifiable variables such as years of experience, test results, and interview scores. The algorithm is trained on historical data to identify patterns and relationships, which it then uses to generate predictions for new, unseen cases.

The process includes the following steps:
- The input variables (experience, test score, and interview score) are organized and preprocessed.
- The target variable (salary) is isolated from the feature set to prevent data leakage.
- A Linear Regression model is trained (fitted) to capture the relationship between the input features and salary.
- Once trained, the model is capable of predicting salaries for new applicants based on their respective scores.
