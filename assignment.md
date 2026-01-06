# Technical Assignment: Flood Nowcasting & Hydrological Modeling

## Overview
***
This assignment is designed to assess the applicant's capabilities in **Time-series Analysis**, **Hydrological Domain Knowledge**, and **Machine Learning** application for disaster management.

**Objectives:**
1.  **Data Proficiency:** Evaluate skills in handling raw telemetry sensor data (cleaning, resampling, and gap filling).
2.  **Modeling Skills:** Assess the ability to build a predictive model for short-term flood forecasting (Nowcasting).
3.  **Domain Insight:** Test the understanding of hydrological behaviors and the ability to translate technical results into actionable warnings.

**Constraints:**
* This assignment must be completed independently.
* You have **31 days** (or 3 weeks, depending on your policy) to submit your solution.

## Data Description
***
You are provided with a dataset at Yala munipality: `waterlevel_yala_20260106862636054628811.csv`, `weather_yala_20260106862636054629033.csv`,`discharge_yala_20260106862636054628811.csv`.
This dataset represents telemetry records from a critical canal at POINT (101.296755 6.53586).
(The datasets are seperated due to various devices)

**Columns:**
* `timestamp`: Date and Time (5 minutes).
* `water_level` (meters): Measured around Yala's canal.
* `discharge/instantaneous_flow` (cms or m³/s): Water flow rate measured at the station.
* `humidity` (%): Relative Humidity obtained from a co-located weather sensor.
* `temperature` (°C): Ambient air temperature.
* `Rainfall` (mm): . Measured around Yala's canal.

*Note: As with real-world sensor data, expect some missing values, outliers, or noise.*

## Assignment Tasks
***

### Task 1: Data Preprocessing & Hydrological EDA
Before feeding data into any model, understanding the physical nature of the data is crucial.

1.  **Quality Control (QC):**
    * Perform data cleaning. How do you handle missing values and outliners?
    * Please provide a rationale for your imputation or removal strategy specific to hydrological time-series.
2.  **Feature Analysis:**
    * Visualize the **Stage-Discharge Relationship (Rating Curve)**. Does the relationship hold true throughout the dataset? Identify any hysteresis or anomalies.
    * Analyze the correlation between meteorological variables (`humidity`, `temperature`) and the water level.
    * You can purpose any other techniques. 

### Task 2: Flood Nowcasting Model
Develop a Machine Learning or Deep Learning model to forecast the **Water Level** for the next **6 hours** (Lead time = $t+6$).

1.  **Feature Engineering:**
    * Create relevant features (e.g., Lag features, Rolling means, Rate of change).
    * *Constraint:* Ensure strictly no data leakage. You cannot use future data to predict the present.
2.  **Modeling:**
    * Train a model (e.g., LSTM, GRU, XGBoost, or others) to predict the target.
    * Split your data into Train/Validation/Test sets effectively (respecting the time-series nature).
3.  **Evaluation:**
    * Evaluate performance using **Nash-Sutcliffe Efficiency (NSE)**, **RMSE**, and **MAE**.
    * **Critical Event Analysis:** Assume a Flood Warning Level at **X meters** (define a threshold based on your EDA). How well does your model predict the *onset* of a flood event in the test set?

### Task 3: Concept Proposal (Bonus)
The provided dataset lacks other precipitation dataset such as GPM & TMD, which is a primary driver for floods.
* **Question:** If you were to integrate Satellite Rainfall Data (e.g., GPM, GSMaP, TMD) into this pipeline to improve accuracy, how would you process it? (e.g., spatial aggregation, temporal downscaling).
* *Output:* A brief paragraph or a diagram in your presentation.

## Submission Guidelines
***
Please submit a `.zip` file containing the following:

1.  **Source Code (`solution_nowcasting.ipynb`):**
    * A clean, well-commented Jupyter Notebook.
    * Include a `requirements.txt` or strictly define library versions.
2.  **Presentation (`presentation.pdf` or `.pptx`):**
    * A short deck (max 7 slides) covering:
        * Your Data Cleaning Strategy.
        * Model Architecture & Feature Importance.
        * Performance Analysis (Show the Hydrograph: Observed vs. Predicted).
        * Business/Operational Recommendations based on your model accuracy.
3.  **Result File (`prediction.csv`):**
    * A CSV containing the Test Set timestamps, Actual Values, and Predicted Values ($t+6$).

## Evaluation Criteria
***
We look for:
* **Hydrological "Common Sense":** Understanding that water levels don't jump randomly; physical consistency matters.
* **Code Quality:** Modular, readable, and reproducible code.
* **Metric Selection:** Understanding why NSE might be preferred over $R^2$ in this context.
* **Problem Solving/analytic skills:** How you handle the lack of rainfall data using the available proxies (Humidity/Temp).

---

## Contact
***
**[Your Name/HR Name]**
tossawonn@bedrockanalytics.ai
https://www.bedrockanalytics.ai/th
