# 🎁 Report on Automated Gift Recognition System for Santa’s Workshop

**Author:** Viktor Yordanov  

---

## 📖 Summary
As December approaches, Santa's Workshop faces the challenge of efficiently sorting gifts based on handwritten hexadecimal labels. This project develops an **automated gift recognition system** using **machine learning techniques**.  

The system is trained to:
- Identify **16 types of gifts** (hexadecimal digits 0–9, A–F).  
- Detect **Out-of-Distribution (OOD) images**, representing unmarked or misclassified items.  

### Key Findings
- **Classifiers used:** K-Nearest Neighbors (KNN) and Support Vector Machine (SVM).  
- Both achieved promising accuracy in distinguishing gift types.  
- **OOD detection** using classifier confidence scores was effective.  
- With more data and tuning, the system could significantly improve sorting efficiency.  

---

## 🗂 Technical Report

### 📊 Observations about the Dataset
- Dataset: Grayscale images of gifts flattened into **1D arrays**.  
- Each image: **20 × 20 pixels → 400 features**.  
- Labels: 16 hexadecimal classes (0–9, A–F).  
- Additional **corrupt dataset** with unlabeled (OOD) images.  

**Shapes:**
- `X`: `(n, 400)` – n images.  
- `y`: `(n,)` – corresponding labels.  

---

### ⚙️ Pre-processing Steps
- **Normalization:** Pixel values scaled to `[0, 1]`.  
- **Reshaping for visualization:** Images reshaped to `(20, 20)`.  

---

### 🤖 Choice of Models and Hyperparameters
**Candidate Models:**
- **K-Nearest Neighbors (KNN):** Simple, effective for multi-class classification.  
- **Support Vector Machine (SVM):** Robust in high-dimensional spaces.  

**Hyperparameters tuned:**
- KNN → Number of neighbors.  
- SVM → Regularization parameter `C`, kernel type, gamma.  

*(Other models such as logistic regression and neural networks were omitted due to complexity and training time constraints.)*  

---

### 📏 Performance Measure
- **Primary metric:** Accuracy.  
- Goal: Correct classification of labeled images into distinct categories.  

---

### 🧪 Model Selection
- **Method:** Grid Search with 5-fold Cross-Validation.  
- Ensured best-fit hyperparameters while balancing training and testing.  

---

### ✅ Final Classifier & Justification
- Both **SVM and KNN** performed similarly.  
- **KNN chosen** due to:
  - Robustness to noise.  
  - Simplicity.  
  - Scalability.  

---

### 🚀 Expected Production Performance
- Models are expected to generalize well to new data.  
- Real-world performance may vary due to differences in handwriting styles.  
- Continuous training on new data would further improve accuracy.  

---

### 🔻 Impact of Dimensionality Reduction (PCA)
- PCA reduced **400 → 100 components**.  
- Benefits:  
  - Faster training.  
  - Slight performance improvement by reducing noise.  
- Result: Better computational efficiency.  

---

### 🕵️ OOD Detection Methodology
- **Classifier-based detection:**  
  - Low-confidence predictions flagged as OOD.  
- **Random Forest OOD detection:**  
  - Identified ~100 OOD images with **87% certainty**.  
  - Aligned closely with the known 85 OOD images in the dataset.  

---

### 🛡 Measures to Avoid Overfitting
- **Cross-validation:** Prevented bias from a single train-test split.  
- **Hyperparameter tuning:** Optimized complexity and avoided overfitting.  

---

### 🔮 Future Improvements
- **Expand dataset** for better generalization.  
- Explore **deep learning models** (e.g., CNNs).  
- Use **ensemble methods** to combine multiple classifiers.  

---

## 📊 Figures and Plots
*(To be included in the full report):*
- Classifier performance metrics (accuracy, confusion matrix).  
- Example dataset images.  
- OOD detection results.  
- PCA visualizations.  

---
