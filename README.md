# AIFinalProjectAlexN

**Abstract**
This project aims to predict the hourly bike rental count (cnt) for Washington, D.C.'s Capital Bikeshare. It uses the 17,379 rows of hour.csv from the UCI Bike Sharing data set. Predictor variables include date/time (season, year, month, hour, holiday, weekday and workingday) and weather (weathersit, temperature, 'feels like' temperature, humidity and wind speed). Casual and registered variables were omitted as their values add to give cnt. Data was divided into training and hold-out subsets using a 70/30 ratio. Twenty-four regression models were analysed using 10-fold cross-validation and ordered by RMSE. The best model, LightGBM, was then tuned and bagged, and the top three models (LightGBM, XGBoost and Extra Trees) were blended and stacked. The optimal model (a stacking ensemble of LightGBM, XGBoost and Extra Trees with a linear regression meta-model) had a hold-out RMSE of 37.71 bikes/hr and R^2 of 0.957. Feature importance analysis showed that the model relied most on wind speed, 'feels like' temperature, hour, humidity and temperature, although this measure counts how often a feature is used in splits rather than how much it improves predictions. Finally, the model was re-trained on the whole data set and exported to form a re-usable pipeline.

**Video Link**
https://youtu.be/PwtLzHI0Mi4
