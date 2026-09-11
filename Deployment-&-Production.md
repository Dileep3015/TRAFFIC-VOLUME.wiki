## Deployment & Production

## Overview

The Traffic Flow Predictor was developed as a machine learning application and deployed as a live web application using **Render**.

The deployment process involved integrating the trained machine learning model with a Flask application, managing the large model file separately from the source repository, and configuring the application to run in a cloud environment.

### Live Application

**Traffic Flow Predictor:**  
https://traffic-volume-predictor.onrender.com

---
## How I reduced it 308 MB to 46 MB?

I reduced the Random Forest model size from approximately 308 MB to 56 MB by reducing the number of estimators, limiting tree depth, and increasing the minimum samples per leaf.

The initial model used 100 trees with unlimited depth. During deployment, the model caused memory issues, so I reduced the forest to 50 trees, constrained each tree to a maximum depth of 20, and set min_samples_leaf=2. This substantially reduced the number of nodes stored in the serialized model, bringing the model size down from around 308 MB to around 56 MB while retaining useful prediction performance.

## This is the original code which carries 308 MB model

```text
RandomForestRegressor(
    n_estimators=100,
    max_depth=None
)

## Deployment Architecture

The application follows this deployment architecture:

```text
                    GitHub Repository
                           │
                           │ Source Code
                           ▼
                    ┌───────────────┐
                    │     Render    │
                    │   Web Service │
                    └───────┬───────┘
                            │
                            │ Deploy
                            ▼
                    ┌───────────────┐
                    │ Flask App     │
                    │    app.py     │
                    └───────┬───────┘
                            │
                    Model not found?
                            │
                            ▼
                  ┌─────────────────────┐
                  │    GitHub Release   │
                  │                     │
                  │     model.pkl      │
                  │     ~58 MB          │
                  └─────────┬───────────┘
                            │
                            │ Download
                            ▼
                    ┌───────────────┐
                    │ Random Forest │
                    │     Model     │
                    └───────┬───────┘
                            │
                            ▼
                    Traffic Prediction