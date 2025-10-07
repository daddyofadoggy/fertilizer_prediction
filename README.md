
# Fertilizer Prediction Project
[link](https://www.kaggle.com/competitions/playground-series-s5e6/code)
Predicting optimal fertilizers for crops based on soil and climate conditions.

## Dataset
- Training samples: 750,000
- Test samples: 250,000
- Features: Temperature, Humidity, Moisture, Soil Type, Crop Type, NPK values
- Target: 7 fertilizer types (10-26-26, 14-35-14, 17-17-17, 20-20, 28-28, DAP, Urea)

## Models
- LightGBM with Focal Loss
- XGBoost with Focal Loss  
- CatBoost (default)
- Ensemble (soft voting)

## Results
- MAP@3 Score: 0.354
- Top-3 Accuracy: ~XX%

## Setup
```bash
pip install pandas numpy scikit-learn lightgbm xgboost catboost matplotlib seaborn
