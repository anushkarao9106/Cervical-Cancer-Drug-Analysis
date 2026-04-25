# Drug Response Prediction and Ranking using XGBoost

## About

This project focuses on predicting and ranking drug responses using machine learning. It is based on the **GDSC1 fitted dose response dataset**, which contains information about how different drugs affect cancer cell lines.

The main goal is to understand drug effectiveness and rank them based on predicted response.

The project follows a step-by-step approach starting from data preprocessing, moving to model comparison, and finally using an XGBoost model with explainability.

---

## Dataset

Dataset used: **GDSC1_fitted_dose_response_27Oct23**

The dataset is not included in this repository due to its large size.
You can download it from the official GDSC source and place it in the project folder before running the notebooks.

---

## How it works

1. Raw dataset is cleaned and preprocessed
2. Exploratory Data Analysis (EDA) is performed to understand patterns
3. Important features are selected
4. Multiple ML models are tested and compared
5. Final model (XGBoost) is used for prediction and ranking
6. Explainability techniques are applied to understand model decisions

---

## Workflow

### Data Preprocessing

* Handle missing values
* Clean and format dataset

### Exploratory Data Analysis

* Analyze trends and distributions
* Visualized using Power BI

### Feature Selection

* Select relevant features
* Reduce unnecessary complexity

### Model Comparison

* Train and evaluate multiple models
* Compare performance using metrics

### Final Model (XGBoost)

* Used for prediction and ranking
* Chosen due to strong performance

### Explainability

* Applied to understand predictions
* Helps interpret model behavior

---

## Files

* `data_preprocessing,_feature_selection,_model_comparision.ipynb`
  → Covers preprocessing, feature selection, and model comparison

* `xgboost_drugRankingWithExplainableAI(5).ipynb`
  → Final model with ranking and explainability

* `EDA_PREPROCESSED_DATASET.pbix.zip`
  → Power BI file for visual analysis

* `preprocessed_data.csv`
  → Cleaned dataset used for training

---

## How to Run

1. Download the dataset (**GDSC1_fitted_dose_response_27Oct23**)
2. Place it in the project directory
3. Open notebooks using Jupyter Notebook or Google Colab

Run in this order:

```text id="run123"
1. data_preprocessing,_feature_selection,_model_comparision.ipynb
2. xgboost_drugRankingWithExplainableAI(5).ipynb
```

---

## Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* XGBoost
* Power BI

---

## Output

* Predicts drug response
* Ranks drugs based on effectiveness
* Provides insights using explainability techniques

---

## Note

* Dataset path may need to be updated based on your system
* You can directly use `preprocessed_data.csv` if you want to skip preprocessing

---


## Final Note

This project demonstrates how machine learning models like XGBoost can be used not only for prediction but also for ranking and interpretation in real-world biomedical data.
