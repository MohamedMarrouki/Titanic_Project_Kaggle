# 🚢 Titanic Survival Prediction (Kaggle Competition)

This project is my solution to the classic Kaggle competition: **Titanic - Machine Learning from Disaster**.

The goal is to predict whether a passenger survived the Titanic shipwreck based on features such as age, gender, class, and family information.

---

## 📌 Problem Description

The Titanic dataset is a binary classification problem:

- **Target variable:** `Survived` (0 = did not survive, 1 = survived)
- **Task:** Predict survival probability for each passenger

This is a supervised learning problem widely used for learning classification and feature engineering.

---

## 📊 Dataset

The dataset comes from Kaggle:

- Train set: labeled data (`Survived` available)
- Test set: unlabeled data (prediction required)

### Key features:
- PassengerId
- Pclass (ticket class)
- Name
- Sex
- Age
- SibSp (siblings/spouses aboard)
- Parch (parents/children aboard)
- Ticket
- Fare
- Cabin
- Embarked

---

## 🧠 Approach

The project follows a standard machine learning pipeline:

### 1. Data Cleaning
- Handling missing values (Age, Cabin, Embarked)
- Removing or imputing nulls

### 2. Feature Engineering
- Extracting titles from names (Mr, Mrs, etc.)
- Encoding categorical variables
- Creating family size feature (SibSp + Parch)
- Converting sex into numerical format

### 3. Preprocessing
- Label encoding / one-hot encoding
- Feature selection

### 4. Model Training
Several models were tested:
- Logistic Regression
- Random Forest
- Gradient Boosting models

Best results were obtained using:
- **XGBoost classifier**

---

## 🚀 Model Used

The final model is based on:

- XGBoost Classifier
- Optimized hyperparameters
- Cross-validation for performance evaluation

---

## 📈 Evaluation Metric

The model is evaluated using:

- **Accuracy score** (Kaggle leaderboard metric)

---

## 🏆 Results

- Validation Accuracy: ~**0.78 – 0.83** (depending on split)
- Kaggle Public Score: **0.77272**

---

## 🛠️ Technologies Used

- Python 🐍
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib / Seaborn


---

## 📌 Key Learnings

- Importance of feature engineering over model complexity
- Handling missing values significantly impacts performance
- Encoding categorical variables properly is crucial
- Simple models can perform very well with good preprocessing

---

## 🔮 Future Improvements

- Advanced feature engineering (interaction features)
- Hyperparameter tuning (Optuna / GridSearch)
- Ensemble models (XGBoost + LightGBM + CatBoost)
- Automated pipeline with sklearn Pipeline

---

## 👤 Author

- Data Scientist & AI Engineer
- Focused on Machine Learning, Deep Learning, and Reinforcement Learning

---

## 📎 Acknowledgements

- Kaggle Titanic Competition
- Scikit-learn documentation
- XGBoost documentation