Drug Response Prediction and Ranking using XGBoost
About

This project focuses on predicting and ranking drug responses using machine learning. The work is based on the GDSC1 fitted dose response dataset and aims to understand how different drugs affect cancer cell lines.

The project follows a step-by-step approach starting from data preprocessing and feature selection, moving to model comparison, and finally implementing an XGBoost model with explainability.

Dataset

Dataset used: GDSC1_fitted_dose_response_27Oct23

The dataset has not been included in this repository due to its size. It can be downloaded from the official GDSC source and should be placed in the project folder before running the notebooks.

Project Workflow
Data Preprocessing

The raw dataset is cleaned and prepared by handling missing values and formatting it for further analysis.

Exploratory Data Analysis

Basic analysis is performed to understand the distribution and patterns in drug response data. Power BI is used for visualization.

Feature Selection

Relevant features are selected to improve model performance and reduce unnecessary complexity.

Model Comparison

Different machine learning models are tested and compared using appropriate evaluation metrics.

Final Model (XGBoost)

XGBoost is used for predicting and ranking drug responses due to its strong performance.

Explainability

Explainable AI techniques are applied to understand the model’s predictions and rankings.

Files Included
data_preprocessing,_feature_selection,_model_comparision.ipynb
Covers preprocessing, feature selection, and model comparison
xgboost_drugRankingWithExplainableAI(5).ipynb
Final model with ranking and explainability
EDA_PREPROCESSED_DATASET.pbix.zip
Power BI file for visual analysis
preprocessed_data.csv
Processed dataset used for training
How to Run
Download the dataset (GDSC1_fitted_dose_response_27Oct23)
Place it in the project directory
Open the notebooks using Jupyter Notebook or Google Colab
Run the preprocessing and model comparison notebook
Then run the XGBoost notebook
Technologies Used

Python, Pandas, NumPy, Scikit-learn, XGBoost, Power BI

Output

The project produces drug response predictions, ranks drugs based on effectiveness, and provides insights into model behavior through explainability techniques.

Note

The dataset path may need to be updated depending on your system. The preprocessed_data.csv file can be used directly if you want to skip preprocessing.
