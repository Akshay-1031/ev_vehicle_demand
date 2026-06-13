# Electric Vehicle Adoption Forecasting System

## Overview

This project predicts future Electric Vehicle (EV) adoption trends across counties in Washington State using Machine Learning and time-series feature engineering. The application provides interactive forecasting and county-wise comparison dashboards through a Streamlit web interface.

The system leverages historical EV registration data to forecast EV adoption for the next 36 months and visualize long-term growth patterns.

---

## Features

* Interactive Streamlit dashboard
* County-wise EV adoption forecasting
* 3-year future EV demand prediction
* Historical vs Forecast trend visualization
* Multi-county comparison (up to 3 counties)
* Growth percentage analysis
* Machine Learning-based forecasting pipeline
* Automated feature engineering using lag and trend features

---

## Tech Stack

### Programming Language

* Python

### Libraries & Frameworks

* Streamlit
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Joblib

### Machine Learning

* Supervised Regression-Based Forecasting
* Feature Engineering
* Time-Series Trend Analysis

---

## Dataset

The project utilizes Electric Vehicle population data aggregated by county in Washington State.

Key attributes include:

* County Name
* Registration Date
* Total Electric Vehicles
* Historical Growth Trends

Data preprocessing includes:

* Date transformation
* County encoding
* Missing value handling
* Lag feature generation
* Rolling statistics
* Growth trend computation

---

## Forecasting Methodology

The forecasting pipeline generates future EV demand using engineered features such as:

* EV Count Lag-1
* EV Count Lag-2
* EV Count Lag-3
* Rolling Mean
* Percentage Growth Trends
* EV Growth Slope
* County Encoding
* Temporal Features

The trained model recursively predicts future EV adoption month-by-month for a 36-month forecasting horizon.

---

## Application Workflow

1. Load historical EV adoption data
2. Select a county
3. Generate engineered forecasting features
4. Predict EV adoption for the next 36 months
5. Visualize cumulative historical and forecasted growth
6. Compare forecasts across multiple counties
7. Analyze projected EV adoption growth percentages

---

## Project Structure

```text
.
├── app.py
├── forecasting_ev_model.pkl
├── Electric_Vehicle_Population_By_County.csv
├── preprocessed_ev_data.csv
├── requirements.txt
├── ev.ipynb
├── README.md
└── assets/
    └── ev-car-factory.jpg
```

---

## Dashboard Capabilities

### County Forecasting

* Select any county from Washington State
* View historical EV adoption trends
* Forecast EV adoption for the next 3 years
* Analyze cumulative EV growth

### County Comparison

* Compare up to 3 counties simultaneously
* Visualize adoption trajectories
* Evaluate projected growth percentages

---

## Sample Insights

The forecasting model enables stakeholders to:

* Estimate future EV demand
* Identify high-growth regions
* Support charging infrastructure planning
* Analyze adoption trends across counties
* Aid policy and investment decisions

---

## Future Enhancements

* Deep Learning-based forecasting (LSTM/GRU)
* XGBoost and LightGBM comparison
* Interactive geographic visualization
* Charging station demand forecasting
* State-level forecasting
* Real-time EV registration updates
* Model explainability using SHAP

---

## Installation

```bash
git clone <repository-url>

cd ev-adoption-forecasting

pip install -r requirements.txt

streamlit run app.py
```

---

## Author

Venkat Akshay Grandhi

B.Tech Artificial Intelligence
Mahindra University

---

## License

This project is intended for educational, research, and learning purposes.
