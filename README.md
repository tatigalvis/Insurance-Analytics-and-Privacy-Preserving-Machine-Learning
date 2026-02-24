🏢 Sure Tomorrow Insurance – Machine Learning & Data Protection
📌 Project Overview

The Sure Tomorrow insurance company aims to leverage Machine Learning to improve marketing, benefit prediction, and data security.

This project explores four main tasks:

Find customers similar to a given customer (marketing support).

Predict whether a new customer will receive insurance benefits.

Predict the number of insurance benefits using regression.

Protect client personal data using data masking without degrading model performance.

The project combines similarity search, classification, regression, and privacy-preserving transformations.

📂 Dataset Description

Dataset: /datasets/insurance_us.csv

Features:

Gender

Age

Salary

Number of family members

Target:

Number of insurance benefits received in the last five years

🔎 Data Preparation

Loaded dataset

Verified absence of missing values

Checked for extreme values and inconsistencies

Verified data types

Conducted exploratory analysis

The dataset was clean and ready for modeling.

📊 Task 1: Customer Similarity (KNN)

To find similar customers, we used k-Nearest Neighbors (KNN).

Similarity was calculated using Euclidean distance:

𝑑
(
𝑥
,
𝑦
)
=
𝑠
𝑞
𝑟
𝑡
(
Σ
(
𝑥
𝑖
−
𝑦
𝑖
)
2
)
d(x,y)=sqrt(Σ(x
i
	​

−y
i
	​

)
2
)
Why scaling matters?

Because salary values are much larger than age or family size, features were scaled before applying KNN to prevent dominance.

Result:

Successfully identified similar customers

Demonstrated importance of feature scaling

🤖 Task 2: Insurance Benefit Prediction (Classification)

Goal: Predict whether a customer will receive at least one benefit.

Approach:

Converted target into binary:

1 → received benefit

0 → no benefit

Models Tested:

Logistic Regression

kNN Classifier

Dummy Classifier (baseline)

The dummy model predicts the majority class.

Findings:

Trained models outperformed the dummy model.

A trained model can perform worse than dummy if:

Data is highly imbalanced

Features are not informative

Model is poorly tuned

This demonstrates the importance of benchmarking.

📈 Task 3: Predicting Number of Benefits (Regression)

Used Linear Regression:

𝑦
=
𝑋
𝑤
+
𝑏
y=Xw+b
𝑤
=
w=
𝑏
=
b=
-10
-8
-6
-4
-2
2
4
6
8
10
-5
5
10
2.5, 3.5

Where:

X = feature matrix

w = weights

b = intercept

Evaluated using:

R²

RMSE

The model successfully predicted expected number of benefits.

🔐 Task 4: Data Masking (Privacy Protection)

Objective:
Transform the data so personal information cannot be recovered, but model performance remains unchanged.

Method Used: Matrix Multiplication Transformation

Original data matrix:

X

Transformed data:

𝑋
′
=
𝑋
∗
𝑃
X
′
=X∗P

Where:

P = invertible random matrix

Why this works:

In linear regression, predictions are:

𝑦
=
𝑋
𝑤
y=Xw
𝑤
=
w=
-10
-8
-6
-4
-2
2
4
6
8
10
-10
-5
5
10

After transformation:

𝑦
=
𝑋
′
𝑤
′
y=X
′
w
′

Because P is invertible, there exists a transformed weight vector that preserves predictions.

Result:

Model performance remained identical.

Raw personal data could not be reconstructed without knowing matrix P.

This proves the masking algorithm works correctly.

📊 Model Evaluation Summary
Task	Model	Performance
Similarity	KNN	Accurate neighbor detection
Classification	Logistic Regression	Better than dummy
Regression	Linear Regression	Strong predictive ability
Data Masking	Matrix transformation	No performance loss
🛠 Technologies Used

Python

Pandas

NumPy

Scikit-learn

Linear Algebra (matrix operations)

Cross-validation

🧠 Skills Demonstrated

Similarity modeling (KNN)

Classification & regression

Baseline model comparison

Feature scaling importance

Linear algebra for ML

Privacy-preserving transformations

Model evaluation and interpretation

Clean project structuring
