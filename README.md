# 🏃‍♂️ Human Activity Recognition using Smartphones

## 📌 Overview
This project classifies human activities (such as Walking, Sitting, Standing, etc.) based on sensor data collected from smartphones. The dataset used is the classic **UCI Human Activity Recognition database**, built from recordings of 30 participants performing Activities of Daily Living (ADL) while carrying a waist-mounted smartphone with embedded inertial sensors.

## 🎯 Objective
To build a robust Machine Learning model that can accurately predict human activity using 3-axial linear acceleration and 3-axial angular velocity captured by the smartphone's accelerometer and gyroscope.

## 📊 Dataset Details
- **Activities Classified (6 Classes):** WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, LAYING.
- **Sensors Used:** Accelerometer & Gyroscope (sampled at 50Hz).
- **Features:** A 561-feature vector generated from time and frequency domain variables using sliding windows.

## 🧠 My Approach & Pipeline
1. **Data Preprocessing:** Handled missing values (if any), scaled the numerical sensor data, and prepared the feature matrix.
2. **Exploratory Data Analysis (EDA):** Analyzed the distribution of activities to check for class imbalances and visualized feature separations.
3. **Model Selection & Training:** Trained multiple classification models (e.g., Logistic Regression, Support Vector Machines, Random Forest) to find the best performing algorithm.
4. **Evaluation:** Used metrics like Accuracy, Precision, Recall, and Confusion Matrix to evaluate model performance on unseen test data.

## 🏆 Results
- Successfully classified human activities with an overall accuracy of **[Your Accuracy, e.g., 95%+]**.
- **[Optional: Add a one-liner about which model performed the best, e.g., "The Support Vector Machine (SVM) model outperformed others in distinguishing between dynamic and static activities."]**

## 💻 Technologies Used
- Python
- Pandas & NumPy (Data Manipulation)
- Scikit-Learn (Machine Learning Models)
- Matplotlib & Seaborn (Data Visualization)
- Jupyter Notebook

---
*Feel free to explore the notebook `human_activity_recognition_using_smartphone_Y.ipynb` for the complete code and visualizations!*
