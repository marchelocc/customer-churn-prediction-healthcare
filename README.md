# Customer Churn Prediction for Healthcare Assistance Service

This project explores the development of a predictive model to identify potential customer churn in a healthcare assistance service company.

Due to confidentiality restrictions, the dataset and source code used in this project cannot be publicly shared. This repository documents the methodology, analysis process, and conclusions obtained during the project.

## Project Context
Servicio de Acompañantes is a healthcare assistance company providing patient companions during hospital or sanatorium stays. The business model is similar to a subscription service, where members pay a small monthly fee to receive assistance during hospitalizations.

The company operates in Uruguay and has **thousands of active members**.

Maintaining a stable customer base is critical for the sustainability of the business. Currently, customer churn is handled **reactively**, meaning retention actions occur only after a member requests cancellation. At that point, it is often too late to reverse the decision.

This project proposes a **predictive churn model** that allows the company to identify members who are likely to cancel their subscription and address the issue proactively.

## Project Objective
The objective of this project is to develop a model capable of predicting which members are more likely to cancel their subscription.

The goal is to support proactive retention strategies by identifying high-risk customers before they leave the service.

## Data Source
The dataset used in this project was built from several tables extracted via SQL from the company's ERP system.

The database includes both **active and inactive members** and contains relevant information about membership characteristics and service usage.

All data was **anonymized and simplified for academic purposes**.

## Methodology
The project followed a standard data science workflow:

1. Data extraction and preparation  
2. Exploratory data analysis  
3. Feature engineering  
4. Model development  
5. Model evaluation  

## Key Learnings
Although the final models showed strong statistical performance, the results indicate that they may not generalize well to unseen data, highlighting the importance of careful feature selection, multicollinearity detection, and model validation.

## Future Work
- Expanding the dataset  
- Applying additional machine learning techniques  
- Improving feature engineering  
- Implementing more robust validation strategies  

## Technologies Used
- Python  
- Regression models  
- Regularization techniques  
- Statistical diagnostics (VIF)  

## Notes on Code Availability
Due to privacy and confidentiality constraints related to company data, the original code and dataset cannot be published in this repository. The methodology and analytical process are fully documented here.

## Author
Marcelo Cabral
