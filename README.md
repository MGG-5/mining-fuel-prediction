# Mining haul truck fuel prediction

Predicts per-shift fuel use and operating metrics for mine dumpers from GPS and sensor telemetry.
Mindshift Analytics Haul Mark Challenge, AI Club hackathon, IIT Madras (top 10).

## Team (Kudukara Sangha)
Sudhanva Saligram Dinesh, Pranav Gopi, Samprit Krishna CS

## Pipeline
1. **Zones:** GPS points are matched to mine geofences, plus areas around active loaders.
2. **Features per vehicle and shift:** distance, idle time, stops, climb work and braking energy.
3. **History:** out-of-fold averages of fuel use by vehicle, operator and vehicle-operator pair.
4. **Models:** average of XGBoost, CatBoost and LightGBM, with 5-fold cross-validation.
5. **Pseudo-labelling:** test predictions are added to the training data and the models retrained.
6. **Submission matching:** night shifts are matched across adjacent dates.

Targets: fuel volume, production hours, idle hours, distance and tonnage.

## Known limitations
- Loaded and empty flags apply only while a truck is inside a loading or dumping area. The forward-fill meant to carry them through the haul has no effect.
- Payload is a rough proxy based on fuel tank capacity.
- This notebook uses a single seed (42).

## Running it
`fuel_prediction.ipynb` was written for Kaggle (Python 3.12) and runs on CPU. Competition data is not included. Needs pandas, numpy, geopandas, shapely, scikit-learn, xgboost, catboost and lightgbm.
