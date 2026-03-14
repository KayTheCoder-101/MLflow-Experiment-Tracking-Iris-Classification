# MLflow Experiment Tracking – Iris Classification

## Objective
The objective of this activity was to demonstrate the complete MLflow workflow including experiment tracking, parameter logging, artifact logging, model comparison, payload validation, and model registration.

---

## Dataset
The Iris dataset from sklearn.datasets was used.  
It contains 150 samples of iris flowers with 4 features:
- Sepal length
- Sepal width
- Petal length
- Petal width

The goal is to classify flowers into 3 species.

---

## Models Used

Two machine learning models were trained and compared:

1. Logistic Regression
2. Random Forest Classifier

The dataset was split into training and testing sets before training.

---

## Parameters Logged

The following parameters were logged using MLflow:

- C (Logistic Regression regularization)
- max_depth (Random Forest)
- n_estimators (Random Forest)
- model1 = LogisticRegression
- model2 = RandomForest

---

## Metrics Logged

The following metrics were tracked:

- Logistic Regression Accuracy
- Logistic Regression F1 Score
- Random Forest Accuracy
- Random Forest F1 Score

These metrics were logged using `mlflow.log_metric()`.

---

## Artifacts Logged

The following artifacts were generated and stored in MLflow:

- Logistic Regression Confusion Matrix
- Random Forest Confusion Matrix
- Model Performance Comparison Plot

These were logged using `mlflow.log_artifact()`.

---

## Model Logging

The trained model was logged using:

mlflow.sklearn.log_model()

This allows the model to be reproduced and deployed later.

---

## Payload Validation

A validation function was implemented before prediction to ensure:

- Correct number of input features
- Numeric input values
- No missing values

This helps prevent invalid inference requests.

---

## Model Registration

The best model was registered in the MLflow Model Registry with the name:

MLflow_Iris_Classifier

This allows versioning and lifecycle management of the model.

---

## Model Comparison Result

After comparing the runs in the MLflow UI:

Random Forest performed better than Logistic Regression based on Accuracy and F1 Score.

Therefore Random Forest was selected as the best performing model.

---

## Conclusion

This activity demonstrated the end-to-end MLflow pipeline including experiment tracking, artifact logging, model comparison, payload validation, and model registry.