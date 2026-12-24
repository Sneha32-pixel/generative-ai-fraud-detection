# Ecommerce Fraud Detection

A Python web application for flagging potentially fraudulent e-commerce transactions, built around a Generative AI approach (GAN and VAE).

> **Project status:** This is a prototype. The model training page currently shows placeholder (mock) messages, so no performance results are reported here.

## Features
- User registration and login
- Separate admin login
- Model training page for GAN, VAE and Hybrid models (mock)
- Transaction form: amount, payment method, location and IP address
- Fraud prediction result shown on screen

## Approach
Fraud cases are usually rare, which makes a dataset imbalanced. GANs and VAEs can generate synthetic fraud samples to help a classifier learn from more examples.

## Screenshots

### Home
![Home](home.png)

### User Registration
![User Registration](register.png)

### User Login
![User Login](user-login.png)

### Admin Login
![Admin Login](admin-login.png)

### User Dashboard
![User Dashboard](dashboard.png)

### Model Training (mock)
![Model Training (mock)](training.png)

### Predict Fraud
![Predict Fraud](predict.png)

### Prediction Result
![Prediction Result](result.png)

## Future Improvements
- Replace the mock training with real GAN and VAE training
- Evaluate on a held-out test set and report precision, recall and F1-score
- Connect the trained model to the prediction form

## Author
Sneha Allamadugu
