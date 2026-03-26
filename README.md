# Wine-Quality-Prediction-6
This project aims to predict the quality of red wine based purely on its chemical composition. By replacing subjective human taste tests with a machine learning model, producers can evaluate wine quality faster and more consistently.

## 📊 The Dataset
The dataset consists of 1,599 samples of red variants of the Portuguese "Vinho Verde" wine. 

**Key Features Include:**
* **Physicochemical Tests:** Fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free/total sulfur dioxide, density, pH, sulphates, and alcohol.
* **Target Variable:** `quality` (A human-evaluated score from 0 to 10).

## 🚀 Methodology

### 1. Exploratory Data Analysis (EDA)
* Visualized the distribution of wine quality scores and the relationships between various chemical properties (e.g., alcohol content vs. quality).
* Handled library-specific syntax updates (e.g., explicitly defining axes in Seaborn countplots) to ensure clean, accurate data visualization.

### 2. Machine Learning Modeling
This was framed as a **Classification** problem to categorize the wine into quality tiers. The data was split into training and testing sets, and the following models were evaluated:
* Logistic Regression
* K-Nearest Neighbors (KNN)
* Support Vector Classifier (SVC)
* Decision Tree
* Gaussian Naive Bayes
* **Random Forest (Winning Model)**
* **XGBoost (Winning Model)**

## 🏆 Results
The models were evaluated based on their accuracy scores. The **Random Forest** and **XGBoost** models tied for the best performance, both achieving an impressive **89.3% accuracy**, proving that ensemble tree-based methods are highly effective for this type of chemical data.

## 🛠️ Tech Stack
* **Language:** Python 3
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn, XGBoost

## 💻 How to Run
1. Clone this repository to your local machine.
2. Install the required dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn xgboost`
3. Ensure the `winequality-red.csv` file is in the same directory as the notebook.
4. Open `Wine_Quality_code.ipynb` in Jupyter Notebook or Google Colab and run all cells.
