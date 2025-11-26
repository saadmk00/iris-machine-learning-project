# iris-machine-learning-project
# 🌸 Machine Learning Project: Evaluating & Comparing Algorithms on the Iris Dataset

This project explores, implements, and compares four machine learning algorithms — **K-Nearest Neighbors (KNN)**, **K-Means Clustering**, **Decision Trees**, and **Linear Regression** — using the classic **Iris dataset**.  
Two models (KNN and K-Means) were **implemented from scratch**, demonstrating a deep understanding of ML fundamentals.

The goal of this project is to evaluate algorithm performance, interpretability, computational efficiency, and suitability for structured datasets.

---

## 📌 **Project Overview**

**Algorithms implemented:**
- ✔ **KNN (from scratch)** – Supervised classification  
- ✔ **K-Means (from scratch)** – Unsupervised clustering  
- ✔ **Decision Tree (Scikit-Learn)** – Supervised classification  
- ✔ **Linear Regression (Scikit-Learn)** – Supervised regression  

**Key evaluations:**
- Accuracy, Precision, Recall, F1  
- Confusion Matrix  
- Silhouette Score & Davies–Bouldin Index  
- Cross-validation (5-fold)  
- Decision boundaries  
- Feature importance visualization  

---

## 🧠 **Dataset: Iris (Fisher, 1936)**

- 150 samples  
- 3 species: *Setosa, Versicolor, Virginica*  
- 4 features: sepal length/width, petal length/width  
- Well-separated → ideal for ML experimentation  
---

## 🛠️ **Technologies & Libraries**
- Python  
- NumPy, Pandas  
- Scikit-Learn  
- Seaborn, Matplotlib  
- StandardScaler  
- Jupyter Notebook  

---

## 🔬 **Methodology**

### **1️⃣ Data Preprocessing**
- Loaded dataset using Scikit-Learn  
- Converted to DataFrame  
- Standardized features using **StandardScaler**  
- Visualized feature relationships using **pairplot**  

---

### **2️⃣ KNN (Implemented from Scratch)**  
- Custom Euclidean distance  
- Custom distance-based voting  
- Achieved **100% accuracy** on test set  
- Perfect confusion matrix:
  [[10, 0, 0],
   [ 0, 9, 0],
   [ 0, 0, 11]]

**Cross-Validation Accuracy:** `90.66%`  

---

### **3️⃣ K-Means (Implemented from Scratch)**  
- Random centroid initialization  
- Iterative centroid updating  
- Performance evaluated using cluster purity:
  
**Purity Score:** `86.67%`  
**Silhouette Score:** `0.463`  
**Davies-Bouldin Index:** `0.832`  

➡️ Shows difficulty in separating Versicolor & Virginica due to overlapping features.

---

### **4️⃣ Decision Tree Classifier (Scikit-Learn)**  
- Achieved **100% accuracy**  
- Perfect precision, recall, F1-score  
- Feature importance visualized  
- Decision boundaries plotted  

**Cross-Validation Accuracy:** `95.33%`  

---

### **5️⃣ Linear Regression**  
- Predicted petal width using other features  
- **MSE: 5.06 × 10⁻³²** (near-perfect linear relationship)  

---

## 📊 **Comparative Analysis**

| Algorithm        | Accuracy | Precision | Recall | F1 Score | Silhouette |
|------------------|----------|-----------|--------|----------|------------|
| **KNN**          | 100%     | 1.00      | 1.00   | 1.00     | N/A        |
| **Decision Tree**| 100%     | 1.00      | 1.00   | 1.00     | N/A        |
| **K-Means**      | 86.67%   | N/A       | N/A    | N/A      | 0.46       |
| **Linear Reg.**  | N/A      | N/A       | N/A    | N/A      | N/A        |

---

## 🎨 **Visualizations Included**
- Pairplot (EDA)  
- Decision boundaries (KNN & Decision Tree)  
- Feature importance (Decision Tree)  
- Cluster plots  
- Silhouette & Davies–Bouldin evaluation  

---

## 🧾 **Key Learnings**
- Supervised models (KNN, Decision Tree) perform extremely well on structured datasets.  
- K-Means struggles with overlapping clusters (Versicolor vs Virginica).  
- Linear Regression reveals strong linear relationships in Iris features.  
- Implementing algorithms from scratch improves conceptual understanding.  
- Cross-validation provides a more realistic evaluation.  

---

## 🚀 **Future Improvements**
- Add PCA for dimensionality reduction  
- Implement Gaussian Mixture Models  
- Add Random Forest vs. Gradient Boosting comparison  
- Deploy as an interactive Streamlit dashboard  
- Improve KNN scalability using KD-Trees  

---

## 👨‍💻 **Author**
**Saad Malik**  
BSc Computer Science (AI), University of London  

