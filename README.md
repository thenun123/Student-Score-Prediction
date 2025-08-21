# Student Performance Factors Analysis and Prediction 📊🎓

This repository contains a **data analysis and machine learning project** focused on understanding and predicting student exam scores based on various influencing factors.

---

## 📌 Project Overview  
The goal of this project is to explore a dataset containing information about students—covering study habits, demographics, family background, and school-related factors—and build regression models to predict their exam performance.  

---

## 📚 Dataset  
The dataset is sourced from **Kaggle: Student Performance Factors**.  
It includes features such as:

- Hours Studied ⏰  
- Attendance ✅  
- Parental Involvement 👨‍👩‍👧‍👦  
- Access to Resources 💻  
- Extracurricular Activities ⚽  
- Sleep Hours 😴  
- Previous Scores 💯  
- Motivation Level 🔥  
- Internet Access 🌐  
- Tutoring Sessions 🤝  
- Family Income 💰  
- Teacher Quality 👩‍🏫  
- School Type 🏫  
- Peer Influence 👍👎  
- Physical Activity 💪  
- Learning Disabilities 🤔  
- Parental Education Level 📝  
- Distance from Home 🏠  
- Gender 🚻  
- **Exam Score 🎯 (Target Variable)**  

---

## 🔬 Analysis and Modeling Steps  

1. **Data Loading and Exploration**  
   - Loaded dataset and performed initial inspection (missing values, duplicates, distributions).  

2. **Data Preprocessing**  
   - Handled missing values (mode imputation).  
   - Encoded categorical features using Label Encoding.  

3. **Exploratory Data Analysis (EDA)**  
   - Visualized numerical feature distributions.  
   - Explored relationships between key features and the target (`Exam_Score`).  

4. **Regression Modeling**  
   - **Single Feature Linear Regression** (Hours Studied).  
   - **Single Feature Polynomial Regression** (Hours Studied, degree 2).  
   - **Multiple Features Linear Regression**.  
   - **Multiple Features Polynomial Regression** (degree 2).  

5. **Model Evaluation**  
   - Metrics: Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R² Score.  

6. **Comparison of Results**  
   - Identified the best-performing regression approach.  

---

## 💡 Key Findings and Insights  

- Missing values were present in some columns and filled using mode.  
- Hours studied strongly correlated with exam score, but multiple features improved predictions.  
- **Polynomial regression with multiple features (degree 2)** outperformed all other models, highlighting the importance of non-linear relationships.  
- Using multiple relevant features significantly enhanced predictive performance compared to using a single feature.  

---

## 🏆 Models and Performance (Summary)  

| Model                            | MAE    | MSE     | RMSE   | R²     |
|----------------------------------|--------|---------|--------|--------|
| Single Feature Linear             | 2.4476 | 10.8559 | 3.2948 | 0.2320 |
| Single Feature Polynomial (Deg 2) | 2.4448 | 10.8450 | 3.2932 | 0.2328 |
| Multiple Features Linear          | 2.3330 | 10.1587 | 3.1873 | 0.2813 |
| Multiple Features Polynomial (Deg 2) | **2.2966** | **9.8843** | **3.1439** | **0.3007** |

➡️ **Best Model:** Multiple Features Polynomial Regression (Degree 2).  

---

## 🔧 How to Reproduce  

1. Clone this repository:  
   ```bash
   git clone https://github.com/your-username/student-performance-prediction.git
   cd student-performance-prediction
