🚀 Project Title: Algerian Forest Fire — Fire Weather Index (FWI) Prediction
📊 Type: Machine Learning + Flask Web Application

🌿 Overview

I recently completed a machine learning project aimed at predicting the Fire Weather Index (FWI) for Algerian forest fires.
The goal of this project was to leverage environmental data to predict fire risk, which can help in early detection and prevention strategies.

📂 Dataset

Source: Algerian Forest Fires Dataset (Kaggle)

The dataset includes key meteorological parameters such as temperature, relative humidity, wind speed, rain, and other FWI system components.

Data cleaning and preprocessing were performed to ensure model accuracy.

🧠 Tech Stack & Tools

Python Libraries:

Pandas and NumPy → Data cleaning and transformation

Matplotlib / Seaborn → Exploratory Data Analysis & visualization

scikit-learn → Model training and evaluation

ML Model: Ridge Regression (after feature scaling with StandardScaler)

Frontend & Deployment:

Flask web framework to build a simple and interactive frontend

HTML/CSS for UI

Pickle for model serialization

🛠 Key Steps

Data Preprocessing: Cleaned missing values, normalized numerical features, encoded categorical columns.

Exploratory Data Analysis: Identified patterns & correlations between weather variables and fire events.

Model Building: Trained a Ridge Regression model with StandardScaler for better generalization.

Evaluation: Measured model performance using R² score and RMSE.

Deployment: Integrated the model with a Flask application to provide real-time predictions through a web form.

🌐 Web App Functionality

Users can input temperature, relative humidity, wind speed, rain, FFMC, DMC, ISI, and region.

The model instantly predicts the FWI value.

Simple and intuitive interface for non-technical users.

🏁 Outcome & Learnings

Achieved good prediction performance on the test set.

Gained practical experience in end-to-end ML project development, including:

Data preprocessing

Model training & optimization

Flask app development

Frontend integration

Understood the importance of real-world deployment and user interaction with ML models.

📸 Future Improvements

Deploying the application on Render / Railway / AWS for public access.

Adding visual fire risk classification (e.g., Low, Moderate, High).

Enhancing UI for better user experience.


📢 Closing Note

This project was an excellent opportunity to practice full-stack data science — from data cleaning and modeling to deployment and interface design. Excited to keep building more projects like this! 💻🔥

#MachineLearning #DataScience #Flask #Python #ScikitLearn #EDA #ModelDeployment #WebApp #ForestFire #LinkedInProject
