# Code Implementation Breakdown
## Step 1: Importing Libraries and Loading Datasets

This step covers the initial phase of setting up the environment, importing the necessary Python libraries, and loading the datasets that will be used throughout the project. The libraries used are essential for data manipulation, model training, evaluation, and interpretation.

### 1. Importing Necessary Libraries

```python
# Importing necessary libraries
import numpy as np  
import pandas as pd  
import matplotlib.pyplot as plt  
import seaborn as sns  
from sklearn.ensemble import RandomForestRegressor  
from sklearn.model_selection import train_test_split, RandomizedSearchCV, cross_val_score  
from sklearn.metrics import mean_absolute_error, accuracy_score, roc_auc_score, precision_score, recall_score, f1_score  
from sklearn.preprocessing import StandardScaler  
from imblearn.over_sampling import SMOTE  
import shap  
from xgboost import XGBClassifier  
import warnings  
warnings.filterwarnings('ignore')  
```

- **Numpy and Pandas**: These are standard libraries for data manipulation. **Numpy** is used for numerical computations, while **Pandas** is used for data manipulation and analysis in tabular formats (dataframes).
  
- **Matplotlib and Seaborn**: These are visualization libraries. **Matplotlib** is used to create static plots, while **Seaborn** enhances Matplotlib with more intuitive and visually appealing statistical graphics. These will be useful later in visualizing data distributions and model performance.
  
- **Sklearn Libraries**: The **Sklearn** library provides a wide range of tools and algorithms for machine learning. In this case, we import:
  - **RandomForestRegressor**: Used as a potential machine learning model.
  - **train_test_split**: This utility splits the dataset into training and test sets.
  - **RandomizedSearchCV**: Performs hyperparameter tuning to find the best model configuration.
  - **Metrics**: Various performance metrics like accuracy, precision, recall, and AUC (Area Under the Curve) are used to evaluate the models.
  
- **Imbalanced-learn's SMOTE**: This library is used to handle imbalanced datasets, which is common in churn prediction problems. **SMOTE** (Synthetic Minority Over-sampling Technique) helps generate synthetic data for the minority class (customers who churn), making the dataset balanced for better model performance.
  
- **XGBoost**: **XGBoost** is the main machine learning model used for this project. It is an optimized implementation of gradient boosting, known for its high performance and speed.
  
- **SHAP (SHapley Additive exPlanations)**: This library helps interpret model outputs by explaining the impact of each feature on the predictions, which is crucial for understanding why a customer might churn.
  
- **Warnings Filter**: Suppresses irrelevant warnings to keep the output clean.

### 2. Loading Datasets

```python
# Load the data
orders = pd.read_csv("../Cleaned_Datasets/orders_generated.csv", index_col=0)  # order data  
customer = pd.read_csv("../Cleaned_Datasets/customer_SG_only.csv", index_col=0)  # customer data  
products = pd.read_csv("../Cleaned_Datasets/products_cleaned.csv", index_col=0)  # product data  
```

In this project, we use three datasets:

- **Orders Dataset**: This contains the historical transaction data, providing insights into customers’ purchasing behaviors, including order frequency and values.
  
- **Customer Dataset**: This includes customer-specific information such as login frequency, last login date, last checkout date, etc., which help identify whether customers are at risk of churn.
  
- **Products Dataset**: This dataset holds product-related information, such as product categories and values, which helps to analyze which products or categories drive customer retention or churn.

Each dataset is loaded using Pandas `read_csv()` function, which reads CSV files into DataFrames. The `index_col=0` argument ensures that the first column is used as the index.

---

### Conclusion for Step 1:

By completing **Step 1**, we have successfully imported all the necessary libraries and loaded the required datasets for our churn prediction model. These datasets will serve as the foundation for the subsequent data analysis and model building steps.

---

## Step 2: Data Preprocessing

After loading the datasets, the next step is to prepare the customer data for further analysis by performing essential preprocessing tasks.

### 1. Data Cleaning and Preprocessing

```python
# Convert 'last_login_day' and 'last_checkout_day' to numeric
customer['last_login_day'] = pd.to_numeric(customer['last_login_day'], errors='coerce')  
customer['last_checkout_day'] = pd.to_numeric(customer['last_checkout_day'], errors='coerce')  

# Marking at-risk customers based on inactivity (>60 days)
customer['at_risk'] = (customer['last_login_day'] > 60) | (customer['last_checkout_day'] > 60)  
```

- **Converting Columns to Numeric**: The columns `last_login_day` and `last_checkout_day` are converted to numeric types using `pd.to_numeric()` to ensure that the data is in the correct format for analysis.
  
- **At-Risk Label**: Customers who have been inactive for more than 60 days (no login or checkout activity) are flagged as "at-risk." This column will serve as the target variable (label) for our classification model.

### 2. Merging Datasets

```python
# Merge customer data with order data to add order history information
merged_data = pd.merge(orders, customer, on='customer_id', how='left')  
```

- The **Customer Dataset** is merged with the **Orders Dataset** based on the `customer_id` key. This allows us to combine customer engagement information (logins, checkouts) with order history. The merged dataset will later be used to extract features for training the churn prediction model.

### 3. Feature Selection

```python
# Feature selection for churn prediction (input features used to predict churn)
features = ['open_count_last_30_days', 'login_count_last_30_days', 'checkout_count_last_30_days']  
X = customer[features]  # Features for model input  
y = customer['at_risk']  # Target variable (churn risk)  
```

In this section, we define the features and the target variable:

- **Selected Features**: We focus on customer engagement metrics (e.g., how often they log in, checkout, or open the platform within the last 30 days). These features serve as input to the churn prediction model.
  
- **Target Variable (y)**: The target variable (`y`) is the `at_risk` column, which identifies customers at risk of churn based on their inactivity (flagged earlier during data preprocessing).

---

### Conclusion for Step 2:

In **Step 2**, we successfully preprocessed the customer data by cleaning, merging, and selecting the relevant features for the churn prediction model. These steps ensure that the dataset is in the correct format for model training and that we have identified meaningful features and target labels to accurately predict customer churn.
