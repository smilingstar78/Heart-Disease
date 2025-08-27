# ❤️ Heart Disease Predictor

**Predict the likelihood of heart disease using Logistic Regression!**  

This project is a **machine learning-based heart disease predictor** that uses **Logistic Regression** to assess the risk of heart disease in patients based on their health metrics.  

---

## 🧠 Features

- Predict whether a patient has heart disease (binary classification).  
- Outputs **predicted class** (`0` = No disease, `1` = Disease) and **prediction probabilities**.  
- Uses **feature scaling** for better model performance.  
- Provides **confusion matrix visualization** for evaluating predictions.  

---

## 📊 Dataset

- Dataset contains patient features such as age, sex, chest pain type, blood pressure, cholesterol, fasting blood sugar, ECG results, heart rate, exercise-induced angina, ST depression, slope, number of major vessels, and thalassemia type.  
- Target variable: `0` = No heart disease, `1` = Heart disease.  
---

## 🛠️ Technologies & Libraries Used

- Python  
- pandas, numpy  
- scikit-learn  
- Matplotlib (for confusion matrix visualization)  

---

## 🚀 How to Run

1. Clone this repository:  

Install required libraries:
````
pip install -r requirements.txt
````

2. Load your dataset and preprocess it (train-test split, scaling).

3. Train the Logistic Regression model.

4. Predict for new patients using the trained model:

### Example: predicting for a new patient
````
new_patient = [[54, 1, 2, 130, 230, 0, 1, 150, 0, 1.5, 2, 0, 3]]
predicted_class, probability = predict_new_patient(new_patient)
print(predicted_class, probability)
````

# 📈 Evaluation

Confusion Matrix: visualize model performance on test data

Accuracy and F1-Score reported

# 💡 Motivation

Heart disease is a leading cause of death worldwide. Early prediction can save lives by allowing timely intervention. This project demonstrates practical application of Logistic Regression in healthcare.

# ⚡ Future Improvements

Add more features from patient history and lifestyle.

Explore ensemble methods or deep learning for higher accuracy.

Build a web app for real-time predictions.

# ✨ Author

Muskan Tariq – BS Artificial Intelligence student, passionate about machine learning and building real-world AI applications.
