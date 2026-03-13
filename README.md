# 🎵 Spotify Tracks Popularity Prediction

## 📊 Project Overview
This project analyzes **232,724 Spotify tracks** across **27 genres** and **14,564 artists** to predict song popularity using machine learning.

## 🎯 Key Achievements
- ✅ **Best Model:** Random Forest Regressor with **R² Score of 0.7323**
- ✅ **Prediction Accuracy:** Average error of **±9.45 points** on 0-100 scale
- ✅ **Key Insight:** Genre is the most important factor (55% importance)
- ✅ Successfully compared 5 different regression models

## 📈 Model Performance Comparison

| Model | R² Score | RMSE | MAE |
|-------|----------|------|-----|
| **Random Forest** | **0.7323** | **9.4521** | **7.1886** |
| Gradient Boosting | 0.6995 | 10.0147 | 7.6635 |
| Linear Regression | 0.2350 | 15.9780 | 12.8641 |
| Ridge Regression | 0.2350 | 15.9780 | 12.8641 |
| Lasso Regression | 0.2350 | 15.9781 | 12.8651 |

## 🔑 Top 5 Important Features
1. **Genre** - 55.0% importance
2. **Acousticness** - 17.8% importance
3. **Speechiness** - 4.8% importance
4. **Instrumentalness** - 3.7% importance
5. **Loudness** - 3.6% importance

## 🛠️ Technologies Used
- **Python** (Pandas, NumPy, Scikit-learn)
- **Data Visualization** (Matplotlib, Seaborn)
- **Machine Learning** (Random Forest, Gradient Boosting, Linear Models)
- **Jupyter Notebooks**

## 🚀 Quick Start
1. Clone repository
2. Install requirements: `pip install -r requirements.txt`
3. Run Jupyter: `jupyter notebook`
4. Open `tracks.ipynb`

## 📁 Project Structure
