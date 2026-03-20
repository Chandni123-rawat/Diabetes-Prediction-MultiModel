 Diabetes Prediction Using Multi-Model Comparison
🔹 Project Overview
Predicts whether a patient has diabetes based on health metrics using multiple machine learning models (SVM, Logistic Regression, Random Forest) and compares their performance. Demonstrates real-world ML application and model evaluation for healthcare analytics.
🔹 Dataset
**Source:** Pima Indians Diabetes Dataset  
**Features:**
  - Pregnancies
  - Glucose
  - Blood Pressure
  - Skin Thickness
  - Insulin
  - BMI
  - Diabetes Pedigree Function
  - Age
- **Target:** Diabetes (0 = No, 1 = Yes)

## 🔹 Models Used
- **SVM (Support Vector Machine)**
- **Logistic Regression**
- **Random Forest**

**Highlights:**
- Multi-model comparison: accuracy, precision, recall, F1-score
- Real-time prediction for new patients
- Confusion matrix and performance visualization

## 🔹 Usage Example

```python
import pandas as pd

# Example new patient data
input_data = (10, 220, 90, 35, 200, 40, 1.2, 60)
columns = ['Pregnancies','Glucose','BloodPressure','SkinThickness','Insulin','BMI','DiabetesPedigreeFunction','Age']

input_df = pd.DataFrame([input_data], columns=columns)

# SVM Prediction
svm_pred = classifier.predict(input_df)
print("SVM → Diabetic" if svm_pred[0] else "SVM → Not Diabetic")

# Logistic Regression Prediction
log_pred = log_model.predict(input_df)
print("Logistic → Diabetic" if log_pred[0] else "Logistic → Not Diabetic")

# Random Forest Prediction
rf_pred = rf_model.predict(input_df)
