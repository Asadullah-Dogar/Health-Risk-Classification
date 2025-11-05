# Health Risk Classification - Open Ended Lab

## Project Information
**Project Name:** Diabetes Risk Prediction using Machine Learning  
**Roll No:** [Your Roll Number Here]  
**Date:** November 5, 2025

---

## 📋 Project Description

This project implements a machine learning solution to predict the likelihood of diabetes in patients based on health indicators from the **Pima Indians Diabetes Database**.

### Objectives:
- Perform comprehensive data preprocessing
- Apply and compare two ML models: **SVM** and **Decision Tree**
- Evaluate model performance with multiple metrics
- Analyze overfitting and accuracy trade-offs

---

## 📊 Dataset Information

**Dataset:** Pima Indians Diabetes Database

**Features:**
1. Pregnancies - Number of times pregnant
2. Glucose - Plasma glucose concentration
3. BloodPressure - Diastolic blood pressure (mm Hg)
4. SkinThickness - Triceps skin fold thickness (mm)
5. Insulin - 2-Hour serum insulin (mu U/ml)
6. BMI - Body mass index
7. DiabetesPedigreeFunction - Diabetes pedigree function
8. Age - Age (years)

**Target:** Outcome (0 = No diabetes, 1 = Diabetes)

**Dataset Size:** 768 samples, 8 features

---

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Jupyter Notebook or JupyterLab

### Installation

1. **Clone or download this repository**

2. **Install required packages:**
```powershell
pip install -r requirements.txt
```

3. **Run the Jupyter Notebook:**
```powershell
jupyter notebook health_risk_classification.ipynb
```

Or use JupyterLab:
```powershell
jupyter lab health_risk_classification.ipynb
```

---

## 📁 Project Structure

```
f:\Open_ended\
│
├── diabetes.csv                          # Dataset file
├── health_risk_classification.ipynb      # Main Jupyter notebook
├── requirements.txt                      # Python dependencies
├── README.md                             # This file
│
└── (Generated after running notebook)
    ├── best_svm_model.pkl                # Trained SVM model
    ├── best_decision_tree_model.pkl      # Trained Decision Tree model
    └── scaler.pkl                        # Feature scaler
```

---

## 🔬 Methodology

### 1. Data Preprocessing
- **Missing Value Handling:** Replaced biologically impossible zeros with NaN and imputed using median strategy
- **Feature Scaling:** Applied StandardScaler for normalization (critical for SVM)
- **Train-Test Split:** 80-20 split with stratification to maintain class balance

### 2. Model Integration

#### Support Vector Machine (SVM)
- **Kernel:** RBF (Radial Basis Function)
- **Hyperparameters Tuned:** C (regularization), gamma (kernel coefficient)
- **Optimization:** GridSearchCV with 5-fold cross-validation
- **Best for:** Generalization and complex decision boundaries

#### Decision Tree Classifier
- **Hyperparameters Tuned:** max_depth, min_samples_split, min_samples_leaf, criterion
- **Optimization:** GridSearchCV with 5-fold cross-validation
- **Best for:** Interpretability and fast predictions

### 3. Model Evaluation

**Metrics Used:**
- Accuracy
- Precision
- Recall (Sensitivity)
- F1-Score
- ROC-AUC

**Visualizations:**
- Confusion matrices (heatmaps)
- ROC curves comparison
- Learning curves (overfitting analysis)
- Cross-validation score comparisons

---

## 📈 Key Findings

### Model Performance Summary

| Aspect | SVM | Decision Tree |
|--------|-----|---------------|
| **Generalization** | ✅ Better | ✅ Good |
| **Overfitting Risk** | ✅ Low | ⚠️ Medium |
| **Training Speed** | ⚠️ Slower | ✅ Faster |
| **Interpretability** | ❌ Low | ✅ High |
| **Feature Scaling** | ⚠️ Required | ✅ Not Required |

### Overfitting Analysis
- **SVM:** Shows minimal train-test accuracy gap (< 5%), indicating good generalization
- **Decision Tree:** Larger train-test gap (may exceed 5-10%), prone to overfitting without proper pruning

### Recommendations
1. **For production use:** SVM recommended for better generalization
2. **For explainability:** Decision Tree with proper constraints
3. **Best approach:** Ensemble methods (Random Forest, Gradient Boosting)

---

## 💻 Usage Example

After training, you can load and use the models:

```python
import joblib
import numpy as np

# Load trained model and scaler
model = joblib.load('best_svm_model.pkl')
scaler = joblib.load('scaler.pkl')

# New patient data
new_patient = np.array([[6, 148, 72, 35, 0, 33.6, 0.627, 50]])

# Preprocess and predict
new_patient_scaled = scaler.transform(new_patient)
prediction = model.predict(new_patient_scaled)
probability = model.predict_proba(new_patient_scaled)

print(f"Prediction: {'Diabetes' if prediction[0] == 1 else 'No Diabetes'}")
print(f"Risk Probability: {probability[0][1]:.2%}")
```

---

## 📝 Deliverables

✅ **Source Code:** Complete Jupyter notebook with comments and explanations  
✅ **Dataset Description:** Detailed feature descriptions and preprocessing steps  
✅ **ML Models:** SVM and Decision Tree with hyperparameter tuning  
✅ **Model Evaluation:** Comprehensive metrics, confusion matrices, ROC curves, learning curves  
✅ **Discussion:** Overfitting analysis and accuracy trade-offs  

---

## 🔧 Troubleshooting

### Issue: ModuleNotFoundError
**Solution:** Ensure all packages are installed:
```powershell
pip install -r requirements.txt
```

### Issue: Kernel not starting
**Solution:** Restart Jupyter and select the correct Python kernel

### Issue: File not found error
**Solution:** Ensure `diabetes.csv` is in the same directory as the notebook

---

## 📚 References

- Pima Indians Diabetes Database: UCI Machine Learning Repository
- Scikit-learn Documentation: https://scikit-learn.org/
- Support Vector Machines: Vapnik, V. (1995)
- Decision Trees: Breiman, L. et al. (1984)

---

## 👤 Author

**Roll No:** [Your Roll Number]  
**Course:** Machine Learning Lab  
**Assignment:** Open Ended Lab - Health Risk Classification

---

## 📄 License

This project is for educational purposes as part of the Machine Learning Lab coursework.

---

**Last Updated:** November 5, 2025
