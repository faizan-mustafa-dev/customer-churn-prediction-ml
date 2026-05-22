# 📌 Customer Churn Prediction using Machine Learning

## 🧠 Project Overview

This project predicts **customer churn** (whether a customer will leave a service) using machine learning models.

The goal is to help businesses:

- Identify at-risk customers early
- Improve customer retention strategies
- Reduce revenue loss

---

## 🎯 Problem Statement

Telecom and subscription-based companies face customer churn regularly.

👉 Objective:
Predict whether a customer will churn based on service usage and account information.

---

## 📊 Dataset Information

**Dataset:** Telco Customer Churn (IBM)

### Key Features:

- customerID
- gender
- tenure
- MonthlyCharges
- TotalCharges
- Contract
- InternetService
- PaymentMethod
- Churn (Target)

---

## 🏗️ Project Workflow

### 1️⃣ Data Preprocessing

- Removed irrelevant columns (customerID)
- Handled missing values
- Converted data types
- Encoded categorical features
- Scaled numerical features

### 2️⃣ Exploratory Data Analysis (EDA)

- Churn distribution analysis
- Feature relationship insights
- Visualization using Matplotlib & Seaborn

### 3️⃣ Model Building

Models used:

- K-Nearest Neighbors (KNN)
- Decision Tree Classifier
- Support Vector Machine (SVM)

---

## 📈 Model Evaluation Metrics

- Accuracy
- Precision
- Recall ⭐ (Most Important)
- F1 Score
- Confusion Matrix

---

## 📊 Final Model Comparison

| Model         | Accuracy | Precision | Recall | F1 Score |
| ------------- | -------- | --------- | ------ | -------- |
| Decision Tree | 0.74     | 0.51      | 0.78   | 0.61     |
| KNN           | 0.73     | 0.50      | 0.80   | 0.61     |
| SVM           | 0.73     | 0.50      | 0.79   | 0.61     |

---

## 🏆 Best Model

- **KNN** → Highest Recall (0.80)
- **Decision Tree** → Balanced performance
- **SVM** → Stable but slightly lower recall

👉 In churn prediction, **Recall is critical** because missing a churned customer is costly.

---

## 📈 Key Insights

- Customers with low tenure are more likely to churn
- Month-to-month contracts increase churn risk
- Higher monthly charges increase churn probability
- Contract type is a strong predictor

---

## 📊 Visualizations

- Churn distribution plots
- Feature analysis graphs
- Correlation heatmap
- Confusion matrices

---

## 📁 Project Structure

```
customer-churn-prediction-ml/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_eda_preprocessing.ipynb
│   └── 02_model_training_evaluation.ipynb
│
├── models/
│   ├── best_knn_model.pkl
│   ├── best_decision_tree_model.pkl
│   └── best_svm_model.pkl
│
├── visuals/
├── reports/
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🚀 Technologies Used

- Python 🐍
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Joblib

---

## 🧠 Business Impact

This project helps businesses:

- Identify customers likely to churn
- Improve customer retention strategies
- Reduce revenue loss
- Increase customer satisfaction

---

## 📌 Future Improvements

- Hyperparameter tuning (GridSearchCV)
- Deployment using Streamlit
- Feature importance analysis
- Advanced ensemble models (Random Forest, XGBoost)

---

## 👨‍💻 Author

**Faizan Mustafa**  
Machine Learning Enthusiast

---

## ⭐ Support

If you like this project:
⭐ Star this repository and connect!

---

## 🏁 Conclusion

This project demonstrates a complete ML pipeline:

✔ Data preprocessing  
✔ Feature engineering  
✔ Model building  
✔ Evaluation  
✔ Business insights
