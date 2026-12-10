# CLIMATE SENSITIVITY PREDICTION USING MACHINE LEARNING

## 1. PROJECT OVERVIEW

This project focuses on using machine learning techniques to predict whether a deceased person was climate-sensitive based on demographic, geographical, and historical climate information.

The objective is to identify patterns and relationships between climate variables, such as temperature and precipitation, alongside personal and geographical characteristics, to classify individuals as climate-sensitive or not climate-sensitive.

The project involves data cleaning, exploratory data analysis, feature engineering, preprocessing, model development, evaluation, and prediction.

## 2. PROJECT OBJECTIVE

The primary objective is to develop a machine learning classification model that can predict the climate sensitivity status of individuals using the available dataset.

Specifically, the project aims to:

- Understand the distribution and characteristics of the dataset.
- Identify patterns and relationships between climate variables and climate sensitivity.
- Clean and prepare the data for machine learning.
- Develop and evaluate different classification models.
- Select a suitable model based on its performance.
- Generate predictions for the test dataset.

## 3. DATASET DESCRIPTION

The project uses two datasets:

- **Train Dataset:** Contains historical records and the target variable, `is_climate_sensitive`, which is used to train and evaluate the machine learning models.
- **Test Dataset:** Contains records without the target variable. It is used to generate the final predictions.

### Features Used

| Feature | Description |
|---|---|
| ID | Unique identifier for each mortality record |
| Zone | Area classification (e.g. Rural or Peri-urban) |
| Gender | Gender of the individual |
| Age | Age of the individual |
| Deathdate | Date of death |
| Average Temperature | Average temperature at the location and time of record |
| Maximum Temperature | Maximum temperature at the location and time of record |
| Minimum Temperature | Minimum temperature at the location and time of record |
| Precipitation | Total precipitation at the location and time of record |
| Latitude |Latitude coordinate of the location |
| Longitude | Longitude coordinate of the location |
| Year | Year extracted from the death date |
| Month | Month extracted from the death date |
| is_climate_sensitive | Binary target indicating whether the death is climate-sensitive (1) or not (0) |

## 4. LIBRARIES USED

The project was developed using **Python** and **Jupyter Notebook**.

The following libraries were used:

- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical computations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical data visualization.
- **Scikit-learn:** Data preprocessing, model development, cross-validation, and evaluation.

## 5. PROJECT WORKFLOW

The project followed these major stages:

### A. Data Cleaning

This stage involved inspecting the datasets to understand their structure and identify potential data quality issues.

**Activities included:**

- Loading the training and test datasets.
- Inspecting dataset dimensions and column names.
- Checking for missing values.
- Identifying duplicate records and IDs.
- Reviewing data types.
- Converting the death date column to datetime format.
- Checking age and climate variable ranges.
- Standardizing inconsistent location names where appropriate.

### B. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset and identify patterns that could influence climate sensitivity.

**Activities included:**

- Examining the distribution of the target variable.
- Analysing age distribution.
- Comparing climate sensitivity across geographical zones and genders.
- Examining temperature and precipitation patterns.
- Visualizing relationships between numerical variables.
- Analysing geographical locations and their distributions.
- Exploring climate sensitivity across different age groups.

### C. Data Preprocessing and Feature Engineering

The data was prepared for machine learning by performing the following operations:

- Extracting the year and month from the death date.
- Selecting relevant features for model development.
- Separating categorical and numerical variables.
- Applying One-Hot Encoding to categorical features.
- Applying Standard Scaling to numerical features.
- Creating preprocessing pipelines to ensure consistent transformations during model training and prediction.

### D. Model Development

Different classification algorithms were explored and evaluated to identify a suitable model for the prediction task.

**The models included:**

1. Logistic Regression
2. Random Forest Classifier
3. Decision Tree Classifier
4. Gradient Boosting Classifier

Additional experiments were conducted to examine the influence of selected features on model performance.

### E. Model Evaluation

The models were evaluated using different classification metrics, including:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC

Stratified K-Fold Cross-Validation was also used to compare model performance across multiple data splits and assess consistency.

Based on the cross-validation results, **Logistic Regression** was selected as the final model due to its performance and consistency across the evaluated folds.

### F. Final Prediction

After selecting the final model, Logistic Regression was trained using the available training data.

The trained model was then used to predict the climate sensitivity status of records in the test dataset.

The predictions were saved in a CSV file named:

`Climate_Sensitivity_Predictions.csv`

**The output contains:**

- `ID`
- `is_climate_sensitive`

## 6. MODEL PERFORMANCE

The following are the mean F1-scores obtained during the five-fold stratified cross-validation comparison:

| Model | Mean F1-Score |
|---|---:|
| Logistic Regression | 0.8200 |
| Gradient Boosting | 0.8030 |
| Random Forest | 0.7803 |
| Decision Tree | 0.7514 |

Logistic Regression achieved the highest mean F1-score among the evaluated models and was selected for the final prediction stage.

These results represent cross-validation performance on the training dataset and should not be interpreted as performance on an independent test set with known labels.

## 7. INSTALLATION AND REQUIREMENTS

To run this project locally, ensure that Python and Jupyter Notebook or JupyterLab are installed.

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## 8. HOW TO RUN THE PROJECT

1. Clone or download this repository.
2. Ensure that the training and test datasets are available in the appropriate directory.
3. Open the project folder in Jupyter Notebook or JupyterLab.
4. Open `Health Prediction.ipynb`.
5. Update the dataset file paths in the notebook to match your local directory.
6. Run the notebook cells sequentially, from data loading through model development and final prediction.
7. Check the generated `Climate_Sensitivity_Predictions.csv` file for the final predictions.

## 9. PROJECT LIMITATIONS

- The predictions depend on the quality, completeness, and representativeness of the available data.
- The dataset does not establish causation between climate conditions and an individual's death.
- The target variable reflects the climate sensitivity labels provided in the training dataset.
- The test dataset does not contain actual target labels, so independent test accuracy cannot be calculated from the available data.
- Further validation with additional datasets and domain knowledge would be useful to assess the model's generalizability.

## 10. FUTURE IMPROVEMENTS

Potential improvements include:

- Testing additional machine learning algorithms.
- Conducting more extensive feature engineering.
- Investigating the influence of age, geographical location, and time-related variables.
- Performing further hyperparameter tuning.
- Validating the model using additional independent datasets.
- Exploring additional climate and demographic variables.


## 11. CONCLUSION

This project demonstrates the application of machine learning techniques to a climate-related classification problem.

Through data cleaning, exploratory data analysis, preprocessing, feature engineering, and model evaluation, different classification algorithms were developed and compared.

Logistic Regression was selected as the final model based on its five-fold cross-validation performance and used to generate predictions for the test dataset.

The project provides an opportunity to explore how demographic, geographical, and climate-related information can be used in a machine learning classification task.

---

## AUTHOR INFORMATION

**Author:** Mabel Oche

**Contributor:** Emmanuel Adeyemi

**Project:** Climate Sensitivity Prediction

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn and Jupyter Notebook
