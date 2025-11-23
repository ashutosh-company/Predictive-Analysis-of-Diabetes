# 🩺 Diabetes Prediction using Logistic Regression

This project applies **Logistic Regression** to predict the likelihood of diabetes based on medical attributes.  
The dataset undergoes thorough preprocessing, including **data imputation**, **normalization**, and **outlier visualization** using box plots.

---

## 📌 Project Workflow

### 1️⃣ Data Preprocessing  
- **Handled missing values** using median imputation.  
- **Replaced zero values** in medical attributes where zero is not valid (e.g., *Insulin*, *BMI*, *Blood Pressure*).  
- **Converted columns to numeric** to avoid errors during analysis.  

### 2️⃣ Data Normalization  
- Applied **Standardization (Z-score normalization)** to scale features.

### 3️⃣ Exploratory Data Analysis  
- Used **box plots** to detect and visualize outliers.  
- Checked overall data distribution and relationships among variables.

### 4️⃣ Model Used  
- Implemented **Logistic Regression** for binary classification.  
- Splitted dataset into **train/test sets**.

### 5️⃣ Model Evaluation  
- Calculated **accuracy score**.  
- Checked confusion matrix and classification report.  
- Verified prediction capability on unseen data.

---

## 📊 Results  
- Achieved high model performance using Logistic Regression after feature scaling and cleaning.  
- Model is stable and interpretable.  

---

## 🛠️ Technologies Used  
- **Python**  
- **Pandas**  
- **NumPy**  
- **Scikit-learn**  
- **Matplotlib** / **Seaborn**
 