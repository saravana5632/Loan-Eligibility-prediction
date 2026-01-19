# Loan Eligibility Prediction using Machine Learning

This project predicts whether a loan application will be **approved or not** using Machine Learning techniques.  
It is built using **Python**, **Pandas**, **Scikit-learn**, and **Logistic Regression**.

The project follows a complete ML pipeline including data preprocessing, feature encoding, model training, and evaluation.

---

## 📊 Dataset Information

- File name: `Loan Eligibility Prediction.csv`
- Target variable: `Loan_Status`
  - Y → Loan Approved
  - N → Loan Not Approved

### Features Used
- Gender
- Married
- Education
- Self_Employed
- ApplicantIncome
- CoapplicantIncome
- LoanAmount
- Loan_Amount_Term
- Credit_History
- Property_Area

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## ⚙️ Project Workflow

1. Load and explore dataset
2. Handle missing values
3. Encode categorical variables using `get_dummies`
4. Split dataset into training and testing sets
5. Apply feature scaling using `StandardScaler`
6. Train model using Logistic Regression
7. Evaluate model performance

---

## 🧠 Machine Learning Model

- **Algorithm**: Logistic Regression  
- **Reason**: Suitable for binary classification problems

---

## 📈 Model Evaluation

Evaluation metrics used:
- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-score)

---