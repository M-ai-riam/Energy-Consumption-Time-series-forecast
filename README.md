# Energy-Consumption-Time-series-forecast
Household Power Consumption Forecast
This project implements an comparative time-series forecasting pipeline to predict hourly household power consumption utilizing household_power_consumption.csv. It builds, evaluates, and contrasts statistical, additive, and machine learning models to forecast future power demands.

■ Task objective
The primary goal of this project is to model short-term household electricity load dynamics and generate accurate multi-hour forecasts. Specifically, the project aims to:

Hourly Demand Planning: Transform irregular high-frequency electrical telemetry data into structured, stationary hourly aggregations.

Algorithmic Benchmarking: Systematically cross-evaluate traditional statistical frameworks against scalable gradient-boosted models for short-horizon time-series forecasting.

Error Minimization: Optimize resource forecasting reliability by identifying the model with the lowest Root Mean Squared Error (RMSE).

■ Your approach
The forecasting pipeline utilizes a structured data science workflow engineered to handle localized temporal changes:

Data Cleaning & Engineering:

Merges discrete spatial parameters (Date and Time) into a structural unified Datetime timeline index.

Treats missing values (?) as explicit NaNs and purges entries missing the target feature (Global_active_power).

Resamples the dataset to an hourly temporal frequency ('h'), smoothing high-frequency noise while preserving localized daily trends.

Features are engineered directly out of the datetime index, establishing explicitly parsed time-based states: hour, dayofweek, and an indicator flag for is_weekend.

Chronological Data Splitting: Implements strict temporal serialization by splitting data chronologically (reserving a trailing 6-hour evaluation window) to evaluate forecasts without data leakage.

Multi-Model Training Framework:

ARIMA (1, 1, 0): Establishes a localized autoregressive linear baseline tracking sequential trend differences.

Prophet: Deploys a generalized additive model configured explicitly to isolate sub-daily seasonal fluctuations (daily_seasonality=True), running via optimization solvers.

XGBoost Regressor: Trains a tabular gradient-boosted decision tree framework using structural temporal features (hour, dayofweek, is_weekend) to learn nonlinear recurring demand behaviors.

Model Benchmarking & Visualization: Evaluates predictions against the ground truth using the Root Mean Squared Error (RMSE) metric and plots overlapping trend lines tracking forecasted curves against actual power demand.

■ Results and findings
The pipeline establishes direct predictive performance tracking over the test window:

1. Performance Summary
The validation engine ranks the models' forecasting performance across the testing horizon, directly yielding comparative errors:

Plaintext
ARIMA RMSE:   <calculated_error>
Prophet RMSE: <calculated_error>
XGBoost RMSE: <calculated_error>
2. Analytical Findings
Temporal Patterns: The generated visualization maps structural changes in demand over a 6-hour test frame, revealing how different algorithms react to sudden intraday electrical load fluctuations.

Algorithmic Variance: Traditional sequential models like ARIMA rely heavily on recent history patterns, whereas XGBoost maps static structural clock hours and Prophet calculates smooth diurnal wave patterns. The lowest RMSE indicates which methodology aligns best with short-horizon power anomalies.

⚙️ How to Run
Clone the repository:

Bash
git clone https://github.com/your-username/household-power-forecasting.git
cd household-power-forecasting
Install requirements:

Bash
pip install numpy pandas matplotlib statsmodels prophet xgboost scikit-learn
Data Placement: Place your household_power_consumption.csv file directly into the project root directory.

Execution: Execute the code block or script within your preferred interactive Python space to build historical horizons, execute the models, and render the final comparison charts.
