## Deployment & Production

## Overview

The Traffic Flow Predictor was developed as a machine learning application and deployed as a live web application using **Render**.

The deployment process involved integrating the trained machine learning model with a Flask application, managing the large model file separately from the source repository, and configuring the application to run in a cloud environment.

### Live Application

**Traffic Flow Predictor:**  
https://traffic-volume-predictor.onrender.com

---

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