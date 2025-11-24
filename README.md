# NFL-Big-Data-Bowl-2026
This repository contains my solution for the NFL Big Data Bowl 2026 competition on Kaggle. The task is to predict the future player coordinates (x, y) based on tracking data.

📌 Project Overview

The goal of this project is to predict the player’s movement on the field using data such as:

Initial position: x_in, y_in

Speed: s

Acceleration: a

Orientation: o

Direction: dir

A Gradient Boosting Regressor model was trained separately for x and y predictions.

🧠 Approach
✔️ 1. Data Preprocessing

Filled missing values

Group-wise forward fill for player movement (x_in, y_in)

Added derived features (dx, dy, velocity components)

✔️ 2. Model Training

Separate models were trained for predicting x and y:

GradientBoostingRegressor(n_estimators=300)

Train/Validation split: 80/20

Evaluation metric: RMSE

✔️ 3. Model Performance
Target	RMSE
x	~3.998
y	~3.713
