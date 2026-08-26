### Deployment Strategy & Cost Optimization

## Why I Chose a Free Deployment Approach

One of my goals for this project was to make the Traffic Flow Predictor available online without purchasing a cloud server or paying for a cloud hosting platform.

Instead of using paid cloud infrastructure such as AWS, Azure, or Google Cloud, I explored a combination of free services and GitHub-based model distribution.

The main challenge was not hosting the Flask application itself. The bigger challenge was handling the relatively large trained machine learning model.

I wanted to find a practical way to deploy the project while keeping the cost at zero.

---

## The Challenge

After training the initial Random Forest model, the serialized `model.pkl` file was approximately:

```text
308 MB