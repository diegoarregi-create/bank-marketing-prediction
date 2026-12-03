# Bank Marketing Prediction with Machine Learning

Final data analysis and supervised machine learning project developed in Python. The objective is to predict whether a client will subscribe to a fixed-term bank deposit based on demographic, financial, and previous marketing campaign data.

## Dataset
* **Source:** Bank Marketing Dataset (`bank-full.csv`).
* **Dimensions:** 45,211 rows and 17 features (numerical and categorical variables such as age, job, yearly balance, credit history, and contact duration).
* **Target Variable (`y`):** Binary classification (`yes` / `no`).

## Workflow and Methodology
1. **Exploratory Data Analysis (EDA):** Data type inspection, handling of missing or unknown values (`unknown`), and descriptive statistical analysis.
2. **Preprocessing:** Categorical variable encoding, numerical feature scaling, and stratified train-test split (`train_test_split`).
3. **Modeling:** Training and comparison of supervised classification models using `scikit-learn` (Decision Trees and Random Forest), applying class weight adjustment (`class_weight="balanced"`) to handle natural class imbalance.
4. **Evaluation:** Performance analysis using a confusion matrix, accuracy, precision, recall, and F1-score (`classification_report`).

## Technologies Used
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn
* **Environment:** Google Colab / Jupyter Notebook
