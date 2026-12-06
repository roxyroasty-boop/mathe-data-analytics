# mathe-data-analytics

# Analyzing Mathematics Learning Performance Based on Student Assessment Results

**Course:** CPE IPC 311 – Introduction to Data Analytics  
**Section:** BSCpE 3-DAY  
**Team Members:** Kane Y. Alarin, Joniño T. Duazo, Ronah L. Gica, Jowe T. Yoro  

## Project Overview
This project analyzes 9,546 student assessment records from the MathE dataset to identify which mathematics topics have the highest and lowest answer accuracy, test whether question difficulty affects accuracy, and build a Logistic Regression model to predict student answer outcomes.

## Files in This Repository
* `MathE dataset.csv` – Raw dataset from the UCI Machine Learning Repository (https://doi.org/10.34620/dadosipb/PW3OWY)
* `MathE_cleaned.csv` – Cleaned dataset after stripping whitespace and removing duplicate rows
* `analysis.ipynb` – Complete Jupyter Notebook (cleaning, EDA, outlier check, Chi-Square test, and ML model)
* `requirements.txt` – Required Python libraries

## Setup & How to Run
1. Install the required libraries:
   ```bash
   pip install -r requirements.txt
