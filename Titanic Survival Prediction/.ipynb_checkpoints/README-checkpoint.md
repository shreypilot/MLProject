# Titanic Survival Prediction 🚢

This project uses a **logistic regression model** to predict whether a passenger survived the Titanic disaster based on passenger data. It demonstrates how to load data, clean it, explore patterns, preprocess features, train a machine learning model, and evaluate its performance.

---

## Key Concepts

- **Supervised Learning** – Model learns from labeled examples (`Survived = 0 or 1`).
- **Classification** – Predict a categorical outcome (survival or not).
- **Logistic Regression** – A statistical model for binary classification that outputs probabilities.

---

## Dataset

We use the [Titanic dataset from Kaggle](https://www.kaggle.com/c/titanic/data). Key columns include:

- `PassengerId` – Unique ID for each passenger  
- `Survived` – Target variable (`0 = No`, `1 = Yes`)  
- `Pclass` – Ticket class (1st, 2nd, or 3rd)  
- `Name` – Passenger name  
- `Sex` – Gender  
- `Age` – Age in years  
- `SibSp` – # of siblings/spouses aboard  
- `Parch` – # of parents/children aboard  
- `Ticket` – Ticket number  
- `Fare` – Passenger fare  
- `Cabin` – Cabin number  
- `Embarked` – Port of embarkation (`C`, `Q`, or `S`)  

---

## Project Steps

### 1. Data Loading and Cleaning
- Load `train.csv` with **pandas**  
- Fill missing `Age` with median age  
- Fill missing `Embarked` with most frequent port  
- Drop unused columns (`Name`, `Ticket`, `Cabin`)  

### 2. Exploratory Data Analysis (EDA)
- Use **matplotlib** and **seaborn** to plot:
  - Histograms for `Age` and `Fare`
  - Bar charts for survival by `Sex`, `Pclass`, and `Embarked`

### 3. Feature Engineering and Preprocessing
- Convert categorical variables (`Sex`, `Embarked`) into numeric using one-hot encoding or label encoding  
- Standardize or scale features if required  

### 4. Model Training
- Split data into **training** and **testing** sets  
- Train a logistic regression model using **scikit-learn**  
- Model learns optimal weights to classify survival probability  

### 5. Evaluation
- Evaluate model using:
  - **Accuracy Score** – % of correct predictions  
  - **Confusion Matrix** – True vs predicted outcomes  
  - **Classification Report** – Precision, recall, F1-score  

---

## How to Run

1. **Clone the repository**  
   ```bash
   git clone https://github.com/yourusername/titanic-survival-prediction.git
   cd titanic-survival-prediction
