#  Diamonds Analysis using Regression Models

This project analyzes the **Diamonds dataset** (`diamonds.csv`) containing the following features:

`carat, cut, color, clarity, depth, table, price`

The main goal is to **explore the dataset**, perform **feature engineering**, and **build regression models** to predict the **price of diamonds**.

---

##  Project Workflow

### **1. Explore Dataset & Examination**
#### **1.1 Importing Libraries**  
Essential Python libraries such as NumPy, Pandas, Matplotlib, Seaborn, and Scikit-Learn.

#### **1.2 Extract Dataset**  
Load `diamonds.csv` into a pandas DataFrame.

#### **1.3 Features Overview**  
Quick inspection of dataset structure and data types.

#### **1.4 Drop the `Unnamed: 0` Column**  
This column is unnecessary and removed for a clean dataset.

#### **1.5 Examine NaN Values**  
Check for missing values across all features.

#### **1.6 Dropping Rows with Dimension Issues**  
Remove entries where X, Y, or Z dimensions are inconsistent or invalid.

#### **1.7 Scaling of All Features**  
Initial scaling for better visualization and analysis.

---

## **2. Correlation Between Features**
Analyze relationships between numerical features.  
Heatmaps and correlation matrices help identify trends affecting diamond prices.

---

## **3. Visualization of All Features**

### **3.1 Carat**  
Distribution and effect on price.

### **3.2 Cut**
- Distribution of different cut types
- **Cut vs Price** relationship

### **3.3 Color**
Price variation across diamond color grades.

### **3.4 Clarity**
Impact of clarity levels on pricing.

### **3.5 Depth**
Understanding depth distribution and outliers.

### **3.6 Table**
Analysis of table percentage and its effect on diamond value.

### **3.7 Dimensions (X, Y, Z)**
Visual patterns in physical measurements.

---

## **4. Feature Engineering**

### **4.1 Create New Feature `Volume`**

Helps capture 3D characteristics of diamonds.

### **4.2 Drop X, Y, Z**  
After creating volume, raw dimensions are removed.

---

## **5. Feature Encoding**
Categorical features:
- `cut`
- `color`
- `clarity`

are encoded using **Label Encoding** or **One-Hot Encoding**.

---

## **6. Feature Scaling**
StandardScaler or MinMaxScaler applied to numerical features for normalization.

---

## **7. Regression Modelling Algorithms**
Models used to predict **diamond price**:

### **7.1 Linear Regression**  
Baseline model.

### **7.2 Lasso Regression**  
L1 regularization to reduce feature complexity.

### **7.3 AdaBoost Regression**  
Boosting-based regression technique.

### **7.4 Ridge Regression**  
L2 regularization for improved generalization.

### **7.5 GradientBoosting Regression**  
Powerful ensemble regressor.

### **7.6 Random Forest Regression**  
Tree-based ensemble model.

### **7.7 KNeighbours Regression**  
Distance-based model for regression.

---

## **8. Visualizing R² Score of All Algorithms**
Bar graph comparing R² scores of all regression models.

---


