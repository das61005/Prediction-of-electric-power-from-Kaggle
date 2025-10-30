# 🔌 Electric Power Prediction (SVR Model)

This repository contains my solution for the [Kaggle competition: Prediction of Electric Power](https://www.kaggle.com/competitions/prediction-of-electric-power). The goal is to predict electric power output based on sensor and location data.

## 🧠 Method Overview

- **Data Source**: `train_df.csv`, `test_df.csv` from Kaggle
- **Preprocessing**:
  - Removed `'A'` from `SOT` and converted to numeric
  - Extracted `MONTH` from `DATE`
  - Filled missing values with median
  - Dropped `ID` and `DATE` columns
  - Scaled features using `StandardScaler`
- **Selected Features**: `V_2`, `V_3`, `V_6`, `V_8`, `V_9`, `V_11`, `V_12`, `LAT`, `MONTH`
- **Model**: Support Vector Regression (SVR) with RBF kernel, `C=50.0`
- **Prediction**: Applied trained model to scaled test data
- **Submission**: Output formatted as `ID,POWER` in `csv2.csv`

## 📁 Files

├── train_df.csv # Training data 
├── test_df.csv # Test data for prediction 
├── svr_rbf_model.pkl # Trained SVR model (RBF kernel) 
├── prediction_of_electric_power.ipynb # Main notebook
├── last_submission.csv # Final submission file (ID + predicted POWER)
## 📈 Evaluation

Model performance was evaluated using MSE and R². Further tuning (e.g. gamma, feature selection) may improve results.

