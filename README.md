# voting_prediction
# Canada 2029 Popular Vote Forecasting Model

This repository contains a statistical modelling project that predicts the 2029 Canadian federal popular vote using **logistic regression** and **poststratification**. The analysis integrates survey responses from the **2021 Canadian Election Study (CES)** with demographic counts from the **2021 Canadian Census** to generate nationally representative estimates of Liberal and Conservative vote share.

---

## 📁 Project Overview

This project demonstrates how survey modeling and population weighting can be combined to correct sampling imbalance and produce credible national election forecasts. Using demographic variables such as **region**, **age**, **education**, and **household income**, the model estimates the probability of supporting the Liberal Party and adjusts these estimates based on census population structure.

---

## 📊 Key Features

- Cleaning and harmonization of CES 2021 and Census 2021 datasets  
- Logistic regression model predicting Liberal vs. Conservative support  
- Poststratification to weight survey-based predictions by population size  
- Reproducible R scripts for data processing and modeling  
- Visualizations summarizing demographic patterns and vote distributions  
- Full written report following academic standards (included in repository)

---

## 🧠 Methodology Summary

1. **Modeling**  
   A logistic regression model predicts probability of Liberal support based on:  
   - Region (5 categories)  
   - Age group (18–29, 30–44, 45–64, 65+)  
   - Education (HS or less, college/trade, university)  
   - Household income (4 brackets)  
   - Education × Income interaction  

2. **Poststratification**  
   Predicted probabilities are weighted using census cell counts:  

   \[
   \hat{y}_{PS} = \frac{\sum_j N_j \hat{p}_j}{\sum_j N_j}
   \]

   This yields nationally representative vote-share estimates.

---

## 📈 Results

- **Liberal Party:** ~58.5% predicted national support  
- **Conservative Party:** ~41.5% predicted national support  

These results reflect demographic patterns observed in 2021 and demonstrate how population structure influences national vote outcomes.

---
