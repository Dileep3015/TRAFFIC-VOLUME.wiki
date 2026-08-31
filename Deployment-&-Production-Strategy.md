# Deployment & Production Strategy

## Overview

One of the main goals of this project was to take the Traffic Volume Prediction model beyond a local Jupyter Notebook and make it available as a working web application.

I wanted to deploy the project without purchasing a dedicated cloud server or paid hosting infrastructure.

The final solution combines:

- Flask
- Gunicorn
- Scikit-learn
- Random Forest
- GitHub
- GitHub Releases
- Render
- Leaflet
- OpenStreetMap

The deployment process was not straightforward. The first deployment attempt exposed a memory limitation, which led me to rethink how the machine learning model should be packaged and delivered.

---

# 1. From Machine Learning Model to Web Application

The project originally started as a machine learning workflow where the model was trained and evaluated inside a Jupyter Notebook.

The next step was to make the trained model accessible through a Flask application.

The application accepts:

- Holiday
- Temperature
- Rain
- Snow
- Weather condition
- Year
- Month
- Day
- Hour
- Minute
- Second

The Flask backend passes these values to the trained Random Forest model and returns an estimated traffic volume.

Later, I extended the application with an interactive map using Leaflet and OpenStreetMap so that the prediction could also be presented together with a selected geographic location.

---

# 2. The First Deployment Problem

My first approach was to deploy the application together with the trained machine learning model.

However, the deployment environment reported:

> "Ran out of memory (used over 512MB) while running your code."

The problem was not simply the Flask application.

The serialized machine learning model itself was relatively large.

The original `model.pkl` file was approximately:

```text
308 MB