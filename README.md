# Bayesian Network for Diabetes Analysis

## 📌 Project Overview

This project implements a **Bayesian Network** using Python to analyze diabetes-related data and perform probabilistic inference.

The model uses patient health attributes such as glucose, BMI, age, blood pressure, and pregnancies to estimate the probability of diabetes.

## 🎯 Objectives

- Understand the concept of Bayesian Networks.
- Build a probabilistic graphical model.
- Learn Conditional Probability Distributions (CPDs).
- Estimate probabilities using Maximum Likelihood Estimation.
- Perform probabilistic inference using Variable Elimination.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- pgmpy

## 📊 Dataset Description

The project uses a diabetes dataset containing the following attributes:

1. Pregnancies
2. Glucose
3. Blood Pressure
4. Skin Thickness
5. Insulin
6. BMI (Body Mass Index)
7. Diabetes Pedigree Function
8. Age
9. Diabetes (Target Variable)

## ⚙️ Methodology

### 1. Data Preprocessing
- Load the diabetes dataset using Pandas.
- Rename the dataset columns.
- Convert numerical values into three categories using `pd.cut()`.

### 2. Bayesian Network Construction

A Bayesian Network is created using the following relationships:

- Glucose → Diabetes
- BMI → Diabetes
- Age → Diabetes
- Pregnancies → Diabetes
- Blood Pressure → Diabetes
- Diabetes Pedigree Function → Diabetes

### 3. Parameter Learning

Maximum Likelihood Estimation (MLE) is used to learn the Conditional Probability Distributions (CPDs).

### 4. Probabilistic Inference

Variable Elimination is used to calculate the probability of diabetes based on different evidence variables.

## 🔍 Inference Queries

The project performs three inference queries:

1. Probability of diabetes given Glucose = 2.
2. Probability of diabetes given BMI = 2.
3. Probability of diabetes given Age = 2.

## 📈 Results

The model produces the following probability distributions:

| Evidence | Diabetes (0) | Diabetes (1) |
|---|---:|---:|
| Glucose = 2 | 37.33% | 62.67% |
| BMI = 2 | 62.09% | 37.91% |
| Age = 2 | 74.88% | 25.12% |

These results represent the model's estimated probabilities for the selected evidence categories.

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:

```bash
pip install pandas openpyxl pgmpy notebook
```

4. Place the diabetes Excel dataset in your project folder.
5. Update the dataset file path in the notebook.
6. Open Jupyter Notebook:

```bash
jupyter notebook
```

7. Open `bayesian-network-diabetes.ipynb`.
8. Run all cells to execute the project.

## 📁 Project Files

- `bayesian-network-diabetes.ipynb` – Complete Python implementation of Bayesian Network construction and inference.
- `diabetes.xlsx` – Diabetes dataset (if included in the repository).

## 👩‍💻 Author

**K. Aiswarya**

GitHub: [aiswarya2000k](https://github.com/aiswarya2000k)

---

⭐ If you find this project useful, feel free to explore and learn from it!
