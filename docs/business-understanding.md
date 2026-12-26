# Business Understanding

## 1. Problem and context
When an employee leaves the company, filling the position takes time and resources: someone new has to be found, hired and trained. Using the information it already records about each employee, the company wants to know whether that employee is at risk of leaving.

The data comes from the fictional dataset [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset), created by IBM data scientists. It contains characteristics of each employee and whether they left.

## 2. Decision supported by the model
The model will help Human Resources identify which employees to reach out to first, in order to try to retain them. It is a support tool: it does not make decisions on its own, and any follow-up should be respectful and minimally invasive.

A further goal is to understand which variables weigh the most in predicting the risk.

## 3. Cost of errors
- **Missing someone who leaves:** the company loses the chance to act and bears the cost of replacing them.
- **Flagging someone who was not going to leave:** time is spent on a follow-up that was not needed.

The first error is considered more costly. Even so, too many false alarms would make the model useless.

## 4. Success metric
Only about 16% of the employees in the dataset left. A model that always predicts "stays" would be right about 84% of the time without detecting anyone, so accuracy is not enough.

The model will be judged mainly by PR-AUC, along with recall, precision and F1. ROC-AUC will serve as a reference. Results will be compared against a baseline.

## 5. Technical objective
Train a binary classification model that predicts the `Attrition` variable and outputs a probability of leaving for each employee. A simple model will be compared with a more complex one, with emphasis on being able to explain the results.

## 6. Assumptions, limitations and risks
- The data is fictional, so the conclusions cannot be transferred to a real company.
- There are few cases: 1,470 employees, 237 of whom left.
- The period in which the departures happened is not stated.
- A variable carrying weight in the model does not prove that it causes attrition.

## 7. Ethics
The risk score must only be used to support and retain employees, never to penalize them or deny them opportunities. Only Human Resources should see individual results. Gender, age and marital status are sensitive variables: they will be analyzed, and the model will be compared with and without them before deciding whether to use them. No assumptions will be made about children or pregnancy, because the data does not record them.
