# Mobile Price Range Classification using Machine Learning

This project focuses on predicting the **price range of mobile phones** based on their hardware specifications using machine learning models.

The objective is to classify mobile devices into different price categories by analyzing various features such as battery power, RAM, processor cores, screen resolution, and memory.

---

# Project Objective

The goal of this project is to build machine learning models that can **classify mobile phones into price categories** based on their technical specifications.

The target variable is:

price_range

Price range categories:
- 0 → Low cost
- 1 → Medium cost
- 2 → High cost
- 3 → Very high cost

This is a **multiclass classification problem**.

---

# Dataset

The dataset contains multiple features related to mobile phone specifications.

Some important features include:

- battery_power → Battery capacity of the phone
- blue → Bluetooth support
- clock_speed → Processor clock speed
- dual_sim → Dual SIM support
- fc → Front camera megapixels
- four_g → 4G support
- int_memory → Internal memory
- mobile_wt → Weight of the mobile
- n_cores → Number of CPU cores
- pc → Primary camera megapixels
- px_height → Pixel resolution height
- px_width → Pixel resolution width
- ram → RAM size
- sc_h → Screen height
- sc_w → Screen width
- talk_time → Battery talk time
- three_g → 3G support
- touch_screen → Touch screen availability
- wifi → WiFi support

The dataset contains **2000 mobile phone records** with multiple features.

---

# Exploratory Data Analysis (EDA)

Before training the models, exploratory data analysis was performed to understand the dataset.

EDA steps included:

- Inspecting dataset structure using `head()`, `info()`, and `describe()`
- Checking for missing values
- Visualizing feature distributions
- Plotting histograms for numerical features
- Count plots for categorical features
- Boxplots to identify outliers
- Correlation heatmap to understand feature relationships

Visualization libraries used:

- Matplotlib
- Seaborn

---

# Feature Selection

Feature selection was performed to identify the most important variables affecting the price range.

Two statistical techniques were used.

## 1. ANOVA F-Test

The **ANOVA F-test** was applied to numerical features to determine their relationship with the target variable.

Features with low statistical significance were removed.

Example removed features:

- sc_w
- pc
- sc_h
- fc
- talk_time
- m_dep
- clock_speed

---

## 2. Chi-Square Test

The **Chi-Square test** was applied to categorical features to evaluate their importance.

Categorical features tested included:

- bluetooth
- dual_sim
- four_g
- three_g
- touch_screen
- wifi

Based on the p-values, several categorical features were removed.

---

# Data Preprocessing

The following preprocessing steps were performed:

1. Feature selection
2. Separating input features and target variable
3. Feature scaling using StandardScaler
4. Train-test split using stratified sampling

Train-test split ratio:

80% Training Data  
20% Testing Data

---

# Machine Learning Models

Two classification algorithms were used.

## Decision Tree Classifier

Decision Trees split the dataset based on feature values to create classification rules.

Advantages:
- Easy to interpret
- Handles nonlinear relationships
- Works well with structured data

Accuracy achieved:

**86%**

---

## Random Forest Classifier

Random Forest is an ensemble learning algorithm that builds multiple decision trees and combines their predictions.

Advantages:
- Reduces overfitting
- Higher accuracy
- More robust than single decision trees

Accuracy achieved:

**93%**

---

# Model Evaluation

The models were evaluated using:

- Accuracy Score
- F1 Score
- Confusion Matrix
- Classification Report

Results:

| Model | Accuracy |
|------|------|
| Decision Tree | 86% |
| Random Forest | 93% |

Random Forest performed better due to its ensemble learning approach.

---

# Technologies Used

Programming Language:
- Python

Libraries:
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

Development Environment:
- Jupyter Notebook / Google Colab

---

# Project Workflow

1. Load dataset
2. Perform exploratory data analysis
3. Visualize data distributions
4. Perform feature selection using statistical tests
5. Preprocess and scale features
6. Split dataset into training and testing sets
7. Train machine learning models
8. Evaluate model performance

---

# Learning Outcomes

Through this project I learned:

- Exploratory Data Analysis techniques
- Feature selection using statistical tests
- Handling numerical and categorical features
- Feature scaling
- Training classification models
- Evaluating machine learning models

---

# Future Improvements

Possible improvements include:

- Hyperparameter tuning using GridSearchCV
- Cross-validation
- Trying additional algorithms such as:
  - Logistic Regression
  - Gradient Boosting
  - XGBoost
- Feature importance analysis
- Model explainability techniques

---

# Author

Mitesh Bhoir

Computer Engineering Student  
Full Stack Developer 
Learning Machine Learning and AI

---

# GitHub Repository

If you found this project helpful, feel free to ⭐ the repository.
