# 🎓 Student Performance Classification (Machine Learning)

## 📌 Overview
This project focuses on building a **machine learning classification model** to predict student academic performance levels based on demographic, academic, and behavioral features.

The model classifies students into:
- 🔴 Low Performer (Grade < 60)
- 🟡 Medium Performer (60–79)
- 🟢 High Performer (≥ 80)

The goal is to help educational institutions **identify at-risk students early** and support data-driven decision-making.

---

## 🚀 Key Features
- ✅ End-to-end Machine Learning pipeline
- ✅ Data preprocessing and cleaning
- ✅ Feature engineering (custom behavioral metrics)
- ✅ Model training and evaluation
- ✅ Data visualization for insights
- ✅ Performance comparison of multiple models

---

## 📊 Dataset
- 📁 649 student records
- 📌 33 features including:
  - Demographics (Age, Gender)
  - Academic (Study Time, Failures, Grades)
  - Lifestyle (Health, Free Time, Absences)
  - Parental Background

### 🔧 Enhancements Applied:
- Introduced missing values (real-world simulation)
- Created new features:
  - **Study Efficiency**
  - **Engagement Index**
- Converted final grades into classification labels

---

## ⚙️ Tech Stack

### 🐍 Programming
- Python

### 📚 Libraries
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

### 🛠 Tools
- Jupyter Notebook
- Git & GitHub

---

## 🧪 Machine Learning Models

### 1️⃣ K-Nearest Neighbors (KNN)
- Optimized using cross-validation
- Best performance at **k = 5**

### 2️⃣ Decision Tree Classifier
- Used for comparison
- Tuned using hyperparameters

---

## 📈 Results

| Model           | Accuracy |
|----------------|---------|
| KNN (k=5)      | ~76%    |
| Decision Tree  | ~74%    |

### 🏆 Best Model:
👉 **KNN achieved the highest accuracy with balanced performance across all classes**

---

## 📊 Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 📉 Data Visualization
- 📌 Correlation Heatmap
- 📌 Histograms (Grades, Absences, Study Time)
- 📌 Confusion Matrix
- 📌 Accuracy vs K Graph
- 📌 Feature Importance (Decision Tree)

---

## 🧠 Feature Engineering

- **Study Efficiency** = studytime / (failures + 1)
- **Engagement Index** = freetime × goout

These features significantly improved model performance by capturing hidden behavioral patterns.

---

## 🔄 Project Workflow

```text
Data Collection → Data Cleaning → Feature Engineering → Model Training → Evaluation → Visualization
