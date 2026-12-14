# Task 1: Data Cleaning & Preprocessing (Titanic Dataset)

**Author:** Inshirah Ansari
**Internship:** Synent Technologies, Data Science Internship Program

## Problem Statement

Raw data is rarely ready for analysis. The Titanic passenger dataset contains missing values, inconsistent column names, and columns stored in unsuitable data types. The goal of this task is to clean and preprocess the dataset so that it is ready for exploratory analysis and modeling.

## Key Insights

- Several columns needed cleaning: `Age` and `Embarked` had missing values, and `Cabin` was missing for most passengers, so it was dropped.
- Filling `Age` with the median kept the age distribution reasonable without removing passengers.
- After cleaning, the dataset has no missing values, consistent column names and suitable data types.
- The survival chart shows that female passengers had a much higher survival rate than male passengers.

## Dataset

- **Name:** Titanic Dataset
- **Source:** Kaggle (https://www.kaggle.com/c/titanic)
- **Description:** Passenger information from the Titanic, including age, sex, ticket class, fare, port of embarkation and whether the passenger survived.
- **Files:**
  - `data/titanic.csv`: original raw dataset
  - `outputs/titanic_clean.csv`: cleaned dataset

## Approach

1. **Inspected the data** using `shape`, `info()` and `isnull().sum()` to find missing values and data types.
2. **Handled missing values:**
   - Filled missing `Age` values with the median age.
   - Filled missing `Embarked` values with the most frequent value (mode).
   - Dropped the `Cabin` column because most of its values were missing.
3. **Removed duplicates** by checking for duplicate rows (ignoring the `PassengerId` column).
4. **Renamed columns** to lowercase snake_case, for example `PassengerId` to `passenger_id`, `SibSp` to `siblings_spouses` and `Parch` to `parents_children`.
5. **Converted data types:** `survived`, `pclass`, `sex` and `embarked` were converted to the category type.
6. **Saved the cleaned dataset** to `outputs/titanic_clean.csv`.
7. **Created a quick visualization** of survival rate by sex to verify the cleaned data.

## Results

- All missing values were handled, leaving none in the cleaned dataset.
- Duplicate rows were checked and removed.
- Column names are consistent and data types are suitable for analysis.
- The cleaned dataset is ready for analysis and modeling.

![Survival rate by sex](outputs/survival_by_sex.png)

## Screenshots

- Load and inspect
- Missing Value
- duplicates
- rename columns and convert types
- save the clean file and chart

## How to Run

1. Clone the repository and open its folder.
2. Install the requirements:
   ```
   pip install -r requirements.txt
   ```
3. Open the notebook and run all cells:
   ```
   jupyter notebook notebooks/01_cleaning.ipynb
   ```
   (The notebook was built in Google Colab. If you run it locally, change the file path to `../data/titanic.csv`.)

## Tools Used

Python, Pandas, NumPy, Matplotlib, Google Colab, Jupyter Notebook
