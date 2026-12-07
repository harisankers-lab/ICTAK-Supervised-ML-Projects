# ICTAK – Supervised Machine Learning Projects

This repository contains two supervised machine learning projects completed as part of the **Certified Specialist in AI/ML course at ICT Academy of Kerala (ICTAK)**.

The projects cover both regression and classification problems using Python and Scikit-learn. They helped me understand the basic machine learning workflow, from preparing the dataset to training, evaluating, and making predictions with a model.

## Projects

### 1. Auto MPG – Linear Regression

**Problem:** Predict the fuel efficiency (MPG) of a car based on its specifications.

**Dataset:** Auto MPG

**Target variable:** `mpg`

**Work carried out:**
- Data loading and exploratory data analysis (EDA)
- Handling missing values
- Train-test splitting
- Outlier detection and treatment
- Encoding categorical features
- Feature scaling
- Linear Regression model training
- Model evaluation using MAE, RMSE and R² score
- Hyperparameter tuning using GridSearchCV
- Saving and loading the trained model using Joblib

**Test performance:**
- MAE: 2.46
- RMSE: 3.26
- R² Score: 0.792

### 2. Pima Indians Diabetes – Logistic Regression

**Problem:** Predict whether a person has diabetes based on medical diagnostic measurements.

**Dataset:** Pima Indians Diabetes

**Target variable:** `Outcome`

**Work carried out:**
- Data loading and exploratory data analysis (EDA)
- Identifying invalid zero values and handling missing data
- Train-test splitting with stratification
- Feature scaling
- Logistic Regression model training
- Model evaluation using accuracy, precision, recall, F1-score and ROC-AUC
- Confusion matrix analysis
- Hyperparameter tuning using GridSearchCV
- Saving and loading the trained model using Joblib
- Making predictions on test samples

**Test performance:**
- Accuracy: 70.78%
- ROC-AUC: 0.813

## Repository Structure

```text
ICTAK-Supervised-ML-Projects/
│
├── notebooks/
│   ├── Auto_MPG_Linear_Regression.ipynb
│   └── Pima_Indians_Diabetes_Classification.ipynb
│
├── datasets/
│   ├── auto-mpg.csv
│   └── diabetes.csv
│
├── models/
│   ├── best_linear_regression.pkl
│   └── best_diabetes_logistic_regression.pkl
│
└── README.md
```

## Tools and Libraries

- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/harisankers-lab/ICTAK-Supervised-ML-Projects.git
   ```

2. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn joblib
   ```

3. Open the notebooks folder and run the required Jupyter Notebook or upload it to Google Colab.

4. Make sure the dataset paths in the notebooks match the repository's folder structure.

## Note

These projects were completed for learning and practice as part of my AI/ML training at ICTAK. The diabetes classification model is for educational purposes only and should not be used as a substitute for professional medical diagnosis.

---

**Author:** Harisanker S  
**Course:** Certified Specialist in AI/ML – ICTAK
