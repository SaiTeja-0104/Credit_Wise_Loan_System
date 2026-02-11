# CreditWise Loan System

## 📌 Project Overview
CreditWise Loan System is a supervised machine learning project designed to assist financial institutions in making informed loan approval decisions. The system predicts whether an applicant should be approved for a loan based on historical data and applicant features.  

The project emphasizes **recall score** as the primary evaluation metric, ensuring that applicants who should be approved are not mistakenly rejected.

---

## ⚙️ Features
- **Exploratory Data Analysis (EDA):**
  - Distribution plots
  - Missing value analysis
  - Correlation heatmap for feature relationships
- **Feature Engineering:**
  - Handling missing values
  - Creating new derived features
  - Scaling and normalization
- **Encoding:**
  - Label Encoding
  - One-Hot Encoding for categorical variables
- **Modeling Approaches:**
  - Logistic Regression
  - K-Nearest Neighbors (KNN)
  - Naive Bayes
- **Evaluation Metrics:**
  - Recall score (primary)
  - Accuracy, Precision, F1-score (secondary)

---

## 📊 Workflow
1. **Data Collection & Cleaning**
   - Import dataset
   - Handle missing values and outliers
2. **EDA**
   - Visualize distributions
   - Generate correlation heatmap
3. **Feature Engineering & Encoding**
   - Transform categorical variables
   - Scale numerical features
4. **Model Training**
   - Train Logistic Regression, KNN, and Naive Bayes models
5. **Model Evaluation**
   - Compare models using recall score
   - Select best-performing model for deployment

---

## 🧪 Results
- **Logistic Regression:** Balanced performance, interpretable coefficients.
- **KNN:** Captures non-linear patterns, sensitive to scaling.
- **Naive Bayes:** Fast and efficient, works well with categorical features.
- **Best Model Selection:** Based on recall score to minimize false negatives.

---

## 🚀 Getting Started
### Prerequisites
- Python 3.8+
- Libraries:
  - pandas
  - numpy
  - scikit-learn
  - matplotlib
  - seaborn

---

## 📈 Future Improvements
- Add more advanced models (Random Forest, XGBoost).
- Hyperparameter tuning with GridSearchCV.
- Deploy as a web application using Flask/Django.
- Integrate with real-time loan application systems.

---