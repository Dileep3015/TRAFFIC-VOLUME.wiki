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

RandomForestRegressor(
    n_estimators=100,
    max_depth=None
)

## Minimizing the model

This allows each decision tree to keep growing until its stopping conditions are reached. With 100 trees, the resulting forest can contain a very large number of tree nodes, which makes the serialized .pkl file large.

## This is the modified code which carries 56 MB model

RandomForestRegressor(
    n_estimators=50,
    max_depth=20,
    min_samples_leaf=2,
    random_state=42,
    n_jobs=-1
)

## Explanation

The biggest contributors to the file-size reduction were:

100 → 50 trees
and
unlimited depth → maximum depth of 20.

min_samples_leaf=2 also restricts unnecessary tree growth.

## So my process is:

1. _### Original Random Forest_
1. _### 100 trees_
1. _### Unlimited tree depth_
1. _###         ↓_
1. _### Very large number of tree nodes_
1. _###         ↓_
1. _### model.pkl ≈ 308 MB_
1. _###         ↓_
1. _### Deployment exceeded available memory_
1. _###         ↓_
1. _### Reduce forest complexity_
1. _###         ↓_
1. _### 50 trees_
1. _### max_depth = 20_
1. _### min_samples_leaf = 2_
1. _###         ↓_
1. _### Much fewer tree nodes_
1. _###         ↓_
1. _### model.pkl ≈ 56 MB_
1. _###         ↓_
1. _### Much more suitable for deployment_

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