# wildfire-prediction
# Wildfire Prediction in British Columbia using ML & DL  
*(Research Project and Master’s Thesis)*

## 📌 Overview
This repository contains the implementation and analysis of wildfire prediction models based on a comprehensive data-driven framework developed for British Columbia, Canada. The study integrates environmental, meteorological, and spatial data to build predictive models using advanced machine learning and deep learning techniques. 

---

## 📌 Problem Statement
Wildfires pose a significant threat to ecosystems, infrastructure, and public safety in British Columbia. Traditional index-based and statistical models often fail to capture nonlinear interactions in multi-source environmental data. This work proposes a scalable ML/DL framework for wildfire occurrence prediction with high-resolution spatiotemporal data. 

---

## 📌 Dataset
The dataset is constructed by integrating:
- Wildfire incident data from the **Canadian Wildland Fire Information System (CWFIS)**
- Climate reanalysis data from **ERA5**  
The final dataset comprises:
- **3.6M+ spatiotemporal records**
- **148 environmental, meteorological, and geospatial features** :contentReference[oaicite:3]{index=3}

> For privacy/legal reasons, the raw dataset may not be included; see instructions below.

---

## 📌 Feature Selection
Six feature selection techniques were compared to assess model performance and interpretability across the predictive models. 

---

## 📌 Models Evaluated
The following ML and DL models were trained and compared:
- Random Forest  
- XGBoost  
- LightGBM  
- CatBoost  
- RNN + LSTM  
Results show CatBoost as the best-performing model with the highest AUC and F1-score. 

---

## 📊 Results & Key Insights
| Metric | CatBoost | RandomForest |
|--------|----------|--------------|
| Accuracy | 93.4% | 92.6% |
| F1-score | 92.1% | — |
| ROC-AUC | 0.94 | — |

Key predictors include:
- Surface temperature  
- Humidity  
- Wind speed  
- Soil moisture  
These variables strongly influence wildfire occurrence likelihood. 

## 🛠️ Pipeline Overview
The project includes:
- `notebooks/` – Step-by-step analysis  
- `src/` – Reusable scripts (preprocessing, modeling)  
- `reports/` – Figures and results summaries  
- `models/` – Trained model artifacts

---

## 📌 How to Run
1. Install dependencies:

pip install -r requirements.txt

2.Run notebooks in order:
01_data_exploration.ipynb  
02_feature_engineering.ipynb  
03_modeling_ml.ipynb  
04_modeling_dl.ipynb  
05_evaluation.ipynb

## Interpretation

This research demonstrates that:

Ensemble methods and gradient boosting yield reliable wildfire risk predictions

Deep learning models (RNN + LSTM) capture temporal patterns

CatBoost provides top performance for structured tabular data in wildfire prediction

##Citation
If you use this code or data in your research, please cite:
Nasourinia, M. & Passi, K. Wildfire Prediction in British Columbia Using Machine Learning and Deep Learning Models: A Data-Driven Framework. Big Data and Cognitive Computing 9(11), 290 (2025). https://doi.org/10.3390/bdcc9110290



