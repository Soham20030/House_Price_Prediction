# 🏠 House Price Prediction using Machine Learning

A machine learning project that predicts house prices using the Boston Housing dataset. Implements Linear Regression and Random Forest Regressor with feature engineering, data preprocessing, and model evaluation. Includes data exploration, feature importance analysis, and predictions on unseen data.

## 📋 Overview

This project uses the Boston Housing dataset to build regression models that predict median house prices (MEDV) based on various features such as crime rate, number of rooms, property age, and other neighborhood characteristics. The project demonstrates a complete machine learning workflow from data exploration to model deployment.

## ✨ Features

- **Data Exploration**: Comprehensive analysis with summary statistics and scatter plots for feature-target relationships
- **Data Preprocessing**: 
  - Handling missing values
  - Feature scaling using StandardScaler
  - Train-test split (80-20)
- **Multiple Models**:
  - Linear Regression
  - Random Forest Regressor (for feature importance)
- **Model Evaluation**: Mean Squared Error (MSE) for both training and test sets
- **Visualizations**: True vs Predicted scatter plots for model performance analysis
- **Feature Selection**: Comparison between full-feature and reduced-feature models
- **Prediction Capabilities**: Make predictions on unseen data with proper preprocessing

## 🛠️ Technologies Used

- **Python 3.x**
- **NumPy**: Numerical computations
- **Pandas**: Data manipulation and analysis
- **Matplotlib**: Data visualization
- **Scikit-learn**: Machine learning library
  - `LinearRegression`: Linear regression model
  - `RandomForestRegressor`: Random forest for feature importance
  - `StandardScaler`: Feature scaling
  - `train_test_split`: Data splitting
  - `mean_squared_error`: Model evaluation metric

## 📊 Dataset

The project uses the **Boston Housing dataset** (`HousingData.csv`), which contains:
- **506 samples**
- **13 features**: CRIM, ZN, INDUS, CHAS, NOX, RM, AGE, DIS, RAD, TAX, PTRATIO, B, LSTAT
- **1 target**: MEDV (Median value of owner-occupied homes in $1000's)

## 🔬 Methodology

1. **Data Loading**: Load the Boston Housing dataset from CSV
2. **Data Exploration**: Analyze dataset structure, statistics, and feature distributions
3. **Data Visualization**: Create scatter plots for each feature against the target variable
4. **Data Preprocessing**:
   - Separate features and target variable
   - Apply StandardScaler to normalize features
   - Handle missing values
   - Split data into training (80%) and testing (20%) sets
5. **Model Training**: 
   - Train Linear Regression model
   - Train Random Forest Regressor for feature importance analysis
6. **Model Evaluation**:
   - Calculate MSE for training and test sets
   - Visualize true vs predicted values
7. **Feature Selection**: Compare full-feature model with reduced-feature model
8. **Predictions**: Make predictions on unseen data with proper preprocessing

## 📈 Results

The project evaluates model performance using Mean Squared Error (MSE) on both training and test sets, and provides visual comparisons between true and predicted house prices.

## 🚀 Getting Started

### Prerequisites

Install the required packages:

```bash
pip install numpy pandas matplotlib scikit-learn
```

### Running the Project

1. Clone this repository:
```bash
git clone https://github.com/Soham20030/House_Price_Prediction.git
cd House_Price_Prediction
```

2. Open the Jupyter notebook:
```bash
jupyter notebook House_Price_Prediction.ipynb
```

3. Make sure `HousingData.csv` is in the same directory or update the file path in the notebook

4. Run all cells to execute the complete workflow

## 📝 Project Structure

```
House_Price_Prediction/
├── House_Price_Prediction.ipynb
├── HousingData.csv
└── README.md
```

## 🎯 Key Insights

- Feature scaling improves model performance by normalizing different measurement scales
- Random Forest helps identify the most important features for price prediction
- The model can be simplified by using only the most important features without significant performance loss
- Proper data preprocessing (scaling, handling missing values) is crucial for accurate predictions

## 📄 License

This project is open source and available for educational purposes.

---

⭐ If you find this project helpful, please consider giving it a star!

