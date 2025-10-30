# Student Final Grade Prediction (Machine Learning)

This project predicts students' final exam grades (G3) based on study habits, demographics, and past performance data from the UCI Student Performance dataset.

## 🎯 Objective
Build regression models to predict students' final grades in Mathematics using machine learning techniques.

## 📊 Dataset
**Source:** UCI Machine Learning Repository  
**File:** `student-mat.csv`  
**Target variable:** `G3` (final grade)  
**Features used:** `age`, `studytime`, `failures`, `absences`, `G1`, `G2`

## 🔧 Methods
| Task | Tools |
|------|-------|
| Data analysis | pandas, numpy |
| Modeling | scikit-learn |
| Visualization | matplotlib |
| Models tried | Linear Regression, Random Forest |

## ✅ Results

| Model | RMSE | R² |
|------|------|-----|
| Linear Regression | ~2.11 | ~0.78 |
| Random Forest | ~1.71 | ~0.86 ✅ |

Random Forest performed significantly better.

### 📈 Actual vs Predicted
(Insert screenshot here)

## 📚 Key Learnings
- How to preprocess CSV data with non-standard separators (`sep=";"`)
- Importance of feature selection (`G1`, `G2` very predictive)
- Train/test split for fair evaluation
- Model comparison (Linear Regression vs Random Forest)

## 🚀 Next Steps
- Add cross-validation
- Hyperparameter tuning (GridSearchCV)
- Build a Streamlit or Flask app to input student info and predict grade

---