# 🧠 Diabetes Risk Prediction & Model Comparison (Microsoft Fabric)

This project builds and compares multiple machine learning models to predict diabetes progression and classify patient risk levels using the classic diabetes dataset. It demonstrates a **complete ML workflow** — from data ingestion to model evaluation — within a modern analytics environment.

---

## 🚀 Project Overview

The objective is twofold:

* **Regression Task:** Predict the progression of diabetes (`Y`)
* **Classification Task:** Classify patients into **High Risk** vs **Low Risk**

We implement, evaluate, and compare multiple models while ensuring:

* Reproducibility
* Proper validation
* Clean ML pipelines
* Experiment tracking

---

## 📂 Dataset

Source:
https://www4.stat.ncsu.edu/~boos/var.select/diabetes.tab.txt

This dataset contains:

* Demographics: `age`, `sex`
* Clinical measures: `bmi`, `bp`
* Blood serum values: `s1`–`s6`
* Target: `y` (disease progression)

---

## ⚙️ Tech Stack

* Python (Pandas, NumPy)
* Scikit-learn
* MLflow (experiment tracking)
* Microsoft Fabric (notebook environment)

---

## 🧩 Workflow

### 1. Data Ingestion

* Loaded directly from source URL
* Standardized column naming

### 2. Data Preparation

* Verified data integrity
* Created classification label (`Risk`) using median threshold

### 3. Feature Engineering

* Selected predictive variables
* Separated regression and classification targets

### 4. Train/Test Split

* 80/20 split with fixed random state for reproducibility

### 5. Modeling

#### Regression:

* Linear Regression

#### Classification:

* Logistic Regression
* Decision Tree
* Random Forest

All models are implemented using **scikit-learn pipelines** with scaling where appropriate.

---

## 📊 Evaluation Metrics

### Regression:

* RMSE (Root Mean Squared Error)
* R² Score

### Classification:

* Accuracy
* Cross-validation score (5-fold)
* Classification report (Precision, Recall, F1-score)

---

## 📈 Model Comparison

Models are evaluated consistently and compared based on:

| Model               | Accuracy | CV Score |
| ------------------- | -------- | -------- |
| Logistic Regression | —        | —        |
| Decision Tree       | —        | —        |
| Random Forest       | —        | —        |

*(Results populate dynamically during execution)*

---

## 🔬 Experiment Tracking

MLflow is used to:

* Log metrics (accuracy, RMSE, R²)
* Track model runs
* Enable reproducibility

---

## 🧠 Key Learnings

* Importance of **feature scaling** for certain models
* Difference between regression and classification approaches
* Value of **cross-validation** over single split evaluation
* How to structure ML workflows for real-world applications
* Using MLflow for experiment management

---

## 🏦 Real-World Relevance

This project mirrors real-world use cases such as:

* **Credit risk scoring**
* **Customer segmentation**
* **Fraud detection**
* **Health risk modeling**

The workflow aligns with **industry practices in financial analytics**, where:

* Model validation is critical
* Interpretability matters
* Performance must be measurable and reproducible

---

## 🔧 Future Improvements

* Hyperparameter tuning (GridSearchCV)
* Feature importance analysis
* Model explainability (SHAP/LIME)
* Deployment as an API or dashboard
* Integration with Power BI (Fabric)

---

## 📌 How to Run

```bash
# Clone repository
git clone https://github.com/your-username/your-repo.git

# Install dependencies
pip install -r requirements.txt

# Run notebook
```

---

## 👤 Author

**Ugochukwu Jeremiah Okpoko**
Data & Product Analytics | Machine Learning | Banking & Financial Services

---

## ⭐ Final Note

This project demonstrates not just model building, but **structured thinking, evaluation discipline, and alignment with real-world analytics problems**.

If you’re reviewing this as a recruiter or collaborator, feel free to reach out.
