# 🩺 Diabetes Prediction Model

## 📌 Project Overview
This project predicts whether a patient has diabetes using medical diagnostic data.  
We applied and compared multiple machine learning algorithms:
- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest

The project was implemented in Google Colab using Python, Pandas, Scikit-learn, and Matplotlib.

---

## 📊 Dataset
- **Source:** Pima Indians Diabetes Dataset  
- **Size:** 768 samples, 8 features + 1 target column  
- **Target column:** `Outcome`  
  - `0` → Non-Diabetic  
  - `1` → Diabetic  

---

## 🔬 Steps Followed
1. **Exploratory Data Analysis (EDA)**  
   - Summary statistics (`df.describe()`)  
   - Class distribution (`Outcome` counts)  

2. **Data Preprocessing**  
   - Checked for missing values  
   - Feature scaling with `StandardScaler`  
   - Train-test split  

3. **Model Training**  
   - Logistic Regression  
   - SVM  
   - Random Forest  

4. **Model Evaluation**  
   - Accuracy score on test data  
   - Compared performance of models  

5. **Prediction Function**  
   - Implemented a function to test new patient data  

---

## 🏆 Results
| Model                | Accuracy |
|-----------------------|----------|
| Logistic Regression   | 0.7143   |
| SVM                   | 0.7532   |
| Random Forest         | 0.7597   |

---

## 🚀 How to Use
1. Open `diabetes_prediction.ipynb` in **Google Colab** or Jupyter Notebook.  
2. Run all cells in order.  
3. Use the `predict_diabetes()` function to test with new patient data.  

Example:
```python
new_patient = [6,148,72,35,0,33.6,0.627,50]
predict_diabetes(new_patient)
```

---

## 📦 Requirements
- Python 3.x  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  

---

## 👨‍💻 Author
- **Name:** Abdelrahman Elkady  
- **Course:** Machine Learning Project (Diabetes Prediction)  

---
