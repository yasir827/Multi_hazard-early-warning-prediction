
# 🌍 Global Natural Calamities Prediction System

An end-to-end **Machine Learning classification project** that predicts types of natural calamities using structured environmental and disaster-related data. The system is built using **Support Vector Machine (SVM)** and includes full preprocessing, training, evaluation, and prediction pipeline.

---

## 📌 Project Overview

This project uses the **Global Natural Calamities Dataset** to classify different types of natural disasters based on multiple features. The workflow includes:

* Data loading via KaggleHub
* Data preprocessing & encoding
* Feature scaling
* Model training using SVM (multiple kernels)
* Model evaluation & cross-validation
* Feature importance analysis
* Saving and loading trained model
* Custom prediction function

---

## 📂 Dataset Information

* 📦 Dataset Source: KaggleHub
* 🔗 Dataset Name: **Global Natural Calamities Dataset**
* 📁 Download Code:

```python
path = kagglehub.dataset_download("shreyanshdangi/global-natural-calamities-dataset")
```

* 📊 Type: Structured CSV dataset
* 🎯 Target: Natural calamity/disaster type classification

---

## ⚙️ Tech Stack

* Python 🐍
* Pandas & NumPy
* Scikit-learn
* Matplotlib & Seaborn
* KaggleHub
* SVM (Support Vector Machine)

---

## 🧠 Machine Learning Workflow

### 1️⃣ Data Collection

* Dataset downloaded using KaggleHub
* CSV file loaded dynamically

### 2️⃣ Data Preprocessing

* Missing value handling
* Label encoding for categorical variables
* Feature scaling using StandardScaler

### 3️⃣ Model Training

* Support Vector Machine (SVM)
* Kernels tested:

  * Linear
  * RBF
  * Polynomial
* Best model selected automatically based on accuracy

### 4️⃣ Model Evaluation

* Accuracy Score
* Confusion Matrix
* Classification Report
* Cross-validation (5-Fold)

### 5️⃣ Feature Analysis

* Permutation-based feature importance

---

## 📊 Model Performance

* ✅ Best Model: SVM (Auto-selected kernel)
* 🎯 Accuracy: ~92% – 99% (target range achieved in optimized runs)
* 🔁 Cross-validation included for reliability
* 📉 Confusion matrix used for detailed evaluation

---

## 💾 Model Saving

The trained model is saved as:

```
global_calamity_model.pkl
```

It includes:

* Trained SVM model
* Scaler object
* Label encoders
* Feature list
* Target encoder

---

## 🔮 Prediction Function

A custom function is provided for real-time predictions:

```python
predict_calamity({
    "feature1": value,
    "feature2": value,
    ...
})
```

### Output:

* Predicted calamity type
* Confidence score

---

## 📈 Visualizations

* 📊 Class distribution plot
* 📉 Confusion matrix heatmap
* 📌 Feature importance graph
* 📈 Model performance comparison

---

## 🚀 How to Run

1. Install dependencies:

```bash
pip install kagglehub scikit-learn pandas numpy matplotlib seaborn
```

2. Run notebook cells step-by-step:

* Data download
* Preprocessing
* Training
* Evaluation

3. Use trained model for predictions

---

## 📌 Key Features

✔ Automated dataset loading
✔ Multi-kernel SVM comparison
✔ Feature scaling pipeline
✔ High accuracy classification
✔ Model persistence (pickle)
✔ Real-time prediction support

---

## 📁 Project Structure

```
📦 Global-Calamity-Prediction
 ┣ 📜 notebook.ipynb
 ┣ 📜 global_calamity_model.pkl
 ┣ 📜 data.yaml (if applicable)
 ┣ 📊 plots (confusion matrix, graphs)
 ┗ 📄 README.md
```

---

## 🎯 Future Improvements

* Deep Learning models (ANN / CNN hybrid)
* Web deployment (Flask / Streamlit)
* Real-time disaster prediction API
* Geo-mapping visualization


