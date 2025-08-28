# 🔎 KNN Classification & Regression

This project demonstrates **K-Nearest Neighbors (KNN)** for both **classification** and **regression** tasks using two datasets:

* 🏦 **Bank Dataset** → Customer classification (UCI Bank Marketing dataset)
* 🏡 **Boston Dataset** → House price regression

The implementation covers **model training, hyperparameter tuning (GridSearchCV), evaluation, and visualization** in a single Jupyter Notebook.

---

## 📌 Features

* Apply **KNN Classifier** for binary classification
* Apply **KNN Regressor** for continuous prediction
* Perform **hyperparameter tuning** with **GridSearchCV** and **KFold cross-validation**
* Evaluate models using:

  * Accuracy & Classification Report (for classification)
  * RMSE – Root Mean Squared Error (for regression)
* Visualize **Misclassification Error vs K**

---

## 📂 Project Structure

```
knn-classification-regression/
│── data/
│    ├── Bank.CSV                                    # Bank marketing dataset
│    └── Boston.CSV                                  # Boston housing dataset
│── MLO-KNN-Classification-Regression.ipynb          # Main file with classification & regression code
│── requirements.txt                                 # Dependencies
│── README.md                                        # Documentation
```

---

## ⚙️ Installation

```bash
# Clone repository
git clone https://github.com/vipunsanjana/MLO-KNN-Classification-Regression.git
cd MLO-KNN-Classification-Regression

# Install dependencies (Python 3.8+ recommended)
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

---

## 🚀 Usage

The script `MLO-KNN-Classification-Regression.ipynb` will:

* Load **Bank** & **Boston** datasets
* Train and evaluate **KNN Classification** & **KNN Regression**
* Perform **GridSearchCV** to find the best `k`
* Print:

  * Classification accuracy & report
  * Regression RMSE
* Plot **Misclassification Error vs K**

👉 Alternatively, you can view the notebook directly on **VS Code**, **nbviewer**, or **JupyterLab**.

---

## 📊 Example Output

### 🔹 Classification (Bank Dataset)

```
Accuracy: 0.90

Classification Report:
              precision    recall  f1-score   support
           0       0.87      0.92      0.89       800
           1       0.76      0.65      0.70       200
```

---

### 🔹 Regression (Boston Dataset)

```
Best Params: {'n_neighbors': 5}
Root Mean Squared Error: 7.1
```

---

## 🛠️ Tech Stack

* Python 3.8+
* pandas, numpy
* scikit-learn
* matplotlib

---

## 👨‍💻 Author

**Vipun Sanjana**
*Software Engineer | Full Stack | ML & DevOps*

---
