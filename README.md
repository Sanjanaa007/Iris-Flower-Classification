# Iris-Flower-Classification
Iris flower classification using Logistic Regression with Exploratory Data Analysis (EDA), data preprocessing, and a Scikit-learn machine learning pipeline.

<div align="center">

# 🌸 Iris Flower Classification
### End-to-End Machine Learning Pipeline using Logistic Regression

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](#-license)

*A clean, beginner-to-intermediate ML project demonstrating the full workflow — from raw data to a production-style pipeline.*

</div>

---

## 📌 Overview

This project builds a **multi-class classifier** that predicts the species of an Iris flower — *Setosa*, *Versicolor*, or *Virginica* — from four physical measurements. It's structured as a progressive learning journey:

1. **Explore** the data to understand its structure and relationships
2. **Model** using Logistic Regression with proper evaluation
3. **Productionize** the workflow into a reusable Scikit-learn pipeline

| Aspect | Details |
|---|---|
| **Task Type** | Multi-class Classification |
| **Algorithm** | Logistic Regression |
| **Dataset** | Iris Dataset (150 samples, 4 features, 3 classes) |
| **Source** | [Kaggle](https://www.kaggle.com/datasets/uciml/iris) |

---

## 📂 Project Structure

```
Iris-Flower-Classification/
│
├── 📓 01_EDA.ipynb                       # Data exploration & visualization
├── 📓 02_Logistic_Regression_Model.ipynb # Model training & evaluation
├── 📓 03_ML_Pipeline.ipynb               # Scikit-learn pipeline implementation
├── 📄 Iris.csv                           # Dataset
├── 📘 README.md                          # Project documentation
└── 🚫 .gitignore
```

---

## 🔍 Exploratory Data Analysis

The `01_EDA.ipynb` notebook covers:

- ✅ Loading and inspecting the dataset structure
- ✅ Checking for missing or inconsistent values
- ✅ Generating summary statistics (mean, std, quartiles)
- ✅ Visualizing feature distributions (histograms, box plots, pair plots)
- ✅ Correlation analysis between features and target classes

---

## 🤖 Model Building

The `02_Logistic_Regression_Model.ipynb` notebook covers:

- 📌 **Feature Selection** — identifying the most informative measurements
- ✂️ **Train-Test Split** — stratified splitting to preserve class balance
- ⚙️ **Logistic Regression** — training the classifier
- 📈 **Model Evaluation**
  - 🎯 Accuracy Score
  - 📊 Confusion Matrix
  - 📑 Classification Report (precision, recall, F1-score)

---

## 🔄 ML Pipeline

The `03_ML_Pipeline.ipynb` notebook wraps the workflow into a single, reusable `Pipeline` object:

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

pipeline = Pipeline([
    ("scaler", StandardScaler()),
    ("classifier", LogisticRegression())
])

pipeline.fit(X_train, y_train)
predictions = pipeline.predict(X_test)
```

This ensures preprocessing and modeling steps stay consistent between training and inference — no data leakage, no repeated code.

---

## 🛠️ Technologies Used

<div align="center">

| Category | Tools |
|---|---|
| **Language** | 🐍 Python |
| **Data Handling** | 🐼 Pandas · 🔢 NumPy |
| **Visualization** | 📊 Matplotlib · 🎨 Seaborn |
| **Machine Learning** | 🤖 Scikit-learn |
| **Environment** | 📓 Jupyter Notebook |

</div>

---

## ⚡ Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-username>/Iris-Flower-Classification.git
cd Iris-Flower-Classification

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# Launch Jupyter and run the notebooks in order
jupyter notebook
```

---

## 🚀 Future Improvements

- [ ] 🌳 Decision Tree Classifier
- [ ] 🌲 Random Forest Classifier
- [ ] 🚀 Support Vector Machine (SVM)
- [ ] ⚡ Hyperparameter Tuning (GridSearchCV)
- [ ] 📈 Cross-Validation for robust evaluation
- [ ] 🌐 Streamlit app for interactive predictions

---

## 👩‍💻 Author

**K. Sanjana**
🎓 B.Tech — Artificial Intelligence & Machine Learning
🏫 Panimalar Engineering College

---

<div align="center">

⭐ **If you found this project helpful, consider starring the repository!** ⭐

</div>
