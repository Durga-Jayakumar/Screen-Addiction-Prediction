# Screen-Addiction-Prediction
Predicting screen addiction from daily behavioral and device-usage data using a 5-fold stratified ensemble of XGBoost, LightGBM, and CatBoost

## Overview

This project identifies whether an individual shows signs of screen addiction using daily phone usage habits—including total screen time, social media and gaming hours, sleep duration, app opens, and stress levels across nearly 691,000 records. After encoding categorical variables, three gradient-boosted models (XGBoost, LightGBM, and CatBoost) are trained using 5-fold stratified cross-validation and combined via weighted probability blending.


**Data Set Information**

This dataset is referred from Kaggle & UCI Repository.

**Data Description**

- Id: unique identifier assigned to each record.
- Age: 18-35 years
- Daily screen time hours: avg hours spent per day 
- Social media hours: daily hours spend on social media apps
- Gaming hours: average daily time spent playing mobile games.
- Work study hours: daily productive usage time (work or study related).
- Sleep hours: average number of hours the user sleeps per day.
- Notification per day: total number of notifications received daily.
- App opens per day
- Weekend screen time: average smartphone screen time during weekends.
- Gender: Male/Female/Other
- Stress level: self-reported stress category (Low / Medium / High).
- Academic work impact: indicates whether smartphone usage impacts productivity (Yes / No).


Target:

Addicted label: Binary classification target variable. 0 = Not Addicted 1 = Addicted
