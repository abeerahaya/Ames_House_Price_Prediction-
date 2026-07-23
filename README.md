**Ames House Price Prediction**

**Project Overview**

This project focuses on predicting house prices using Machine Learning Regression techniques. The model learns from historical housing data and predicts the final sale price of houses based on different features such as area, quality, location-related attributes, and other property characteristics.

The project includes data preprocessing, exploratory data analysis, feature engineering, model training, hyperparameter tuning, and performance evaluation.


🎯 Objective

The main objective of this project is to build an accurate machine learning model that can predict house prices and understand the factors affecting property values.

**Dataset**

Dataset: Ames Housing Dataset (Kaggle)

The dataset contains various features describing residential properties, including:

- Overall Quality
- Living Area
- Number of Rooms
- Garage Features
- Basement Information
- Year Built
- Neighborhood Details

Target Variable:

- SalePrice

**Technologies Used**

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

**Project Workflow**

1. Data Loading

- Imported training and testing datasets.
- Checked dataset structure and dimensions.

2. Exploratory Data Analysis (EDA)

- Analyzed data distributions.
- Visualized relationships between features and house prices.
- Identified important features.

3. Data Preprocessing

- Handled missing values.
- Encoded categorical variables.
- Applied feature transformations.
- Prepared data for machine learning models.

4. Model Training

Implemented different regression models:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor

5. Model Optimization

- Applied hyperparameter tuning.
- Used RandomizedSearchCV/GridSearchCV for improving model performance.

6. Model Evaluation

Models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

**Results**

The final optimized model achieved improved prediction performance after preprocessing and hyperparameter tuning.

Evaluation metrics were used to compare different models and select the best performing model.

**Project Structure**

Ames-House-Price-Prediction/

│── Ames_House_Price_Prediction.ipynb
│── README.md
│── requirements.txt

**How to Run**

1. Clone this repository:

git clone repository-link

2. Install required libraries:

pip install -r requirements.txt

3. Open the notebook:

Ames_House_Price_Prediction.ipynb

4. Run all cells.

**Author**

Abeera Haya

**Machine Learning Project**
