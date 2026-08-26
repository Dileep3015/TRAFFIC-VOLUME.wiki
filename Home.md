# Traffic Volume Prediction

A machine learning project that predicts traffic volume using weather conditions and time-based information.

## Live Application

[Open Traffic Volume Predictor](https://traffic-volume-predictor.onrender.com)

## Project Overview

Traffic volume changes depending on several factors, including weather conditions, date, and time.

This project uses historical traffic data to train machine learning regression models and predict the expected traffic volume for given conditions.

The final model is integrated into a Flask web application and deployed on Render.

## Machine Learning

Several regression algorithms were explored during development:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Support Vector Regression
- XGBoost Regressor

The deployed application uses the **Random Forest Regressor**.

### Model Configuration

- Number of estimators: 50
- Maximum depth: 20
- Minimum samples per leaf: 2
- Random state: 42

## Input Features

The application accepts the following inputs:

- Holiday
- Temperature
- Rain
- Snow
- Weather
- Year
- Month
- Day
- Hour
- Minute
- Second

The model predicts:

**Traffic Volume**

## Model Performance

The Random Forest model was evaluated using the test dataset.

| Metric | Result |
|---|---:|
| MAE | 528.59 |
| RMSE | 818.83 |
| R² Score | 0.8286 |

The R² score of approximately 0.83 indicates that the model captures a substantial portion of the variation in the test data.

## Application

The web application is built using Flask.

When a user submits the weather and time-related information, the Flask backend processes the inputs and sends them to the trained Random Forest model.

The predicted traffic volume is then displayed on the web page along with a traffic-level classification.

### Traffic Classification

- Below 500 → Low Traffic
- 500–1999 → Medium Traffic
- 2000 and above → High Traffic

## Deployment

The application is deployed on Render.

The trained `model.pkl` file is relatively large, so it is not stored directly in the Git repository.

Instead, the model is maintained as an asset in the GitHub Release:

**Traffic Volume Model v1.0**

The Flask application automatically downloads the model from the release when it is not available locally.

## Project Structure

```text
TRAFFIC-VOLUME/
│
├── app.py
├── encoder.pkl
├── requirements.txt
├── README.md
├── TRAFFICTELLIGENCE.ipynb
│
├── templates/
│   └── index.html
│
└── .gitignore