# House Price Prediction using Machine Learning

## Project Overview
This project predicts residential house prices using machine learning techniques and Ames Housing Dataset.

The goal is to build and evaluate regression models, compare their performance, and select a model that can predict house prices from property characteristics.

## Dataset
- Dataset: Ames Housing Dataset
- Training records: 1,460
- Features: 79 input features
- Target variable: `SalePrice`

The Kaggle test dataset contains 1,459 records without target values and was used to generate final predictions.

## Data Preprocessing
- Explored dataset structure, distributions, and missing values.
- Handled missing values using appropriate imputation strategies.
- Classified features into numerical, nominal categorical, and ordinal categorical groups.
- Applied `StandardScaler` to numerical features.
- Applied `OneHotEncoder` to nominal categorical features.
- Applied `OrdinalEncoder` to ordinal categorical features.
- Used Scikit-learn pipelines and `ColumnTransformer` to organize preprocessing.

## Models Evaluated
- Random Forest Regressor
- Decision Tree Regressor
- Gradient Boosting Regressor

Models were compared using 5-fold cross-validation.

## Best Model
**Gradient Boosting Regressor**

Best hyperparameters:
- `learning_rate`: 0.05
- `max_depth`: 3
- `n_estimators`: 300

Hyperparameter tuning was performed using `GridSearchCV`.

## Model Evaluation

| Metric | Result |
|---|---:|
| MAE | 16,691.34 |
| RMSE | 26,753.91 |
| R² Score | 0.9067 |
| Best Cross-Validation R² | 0.8659 |

These evaluation metrics were calculated on the held-out validation dataset.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Project Output
Generated house-price predictions for 1,459 unseen records and saved them locally as `submission.csv`.

## Files
- `House_Price_Prediction.ipynb` — Complete project notebook.
- `submission.csv` — Generated predictions for the unseen test dataset.

## Key Learning Outcomes
- Data preprocessing and feature engineering.
- Handling numerical and categorical missing values.
- Building machine learning pipelines.
- Comparing regression algorithms.
- Cross-validation and hyperparameter tuning.
- Model evaluation and feature importance analysis.
- Predicting values for unseen data.