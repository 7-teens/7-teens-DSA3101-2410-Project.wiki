# Table of Contents

1. [What Is the Project Overview?](#what-is-the-project-overview)
- This section provides a summary of the project's purpose, key phases, and overall approach to improving customer retention and lifetime value through data science and machine learning.

2. [What Are the Project Objectives?](#what-are-the-project-objectives)
- Project objectives are broken down into both business and machine learning goals to align with the needs of e-commerce retention strategies.

3. [How Was the Code Implemented?](#how-was-the-code-implemented)
- This section outlines the code implementation, including data processing, feature engineering, and model development steps.

4. [How Can We Improve Customer Retention and Lifetime Value?](#how-can-we-improve-customer-retention-and-lifetime-value)
- An analysis of potential strategies and insights derived from data to enhance retention and boost lifetime value.

5. [How Do We Meet the Business and ML Objectives?](#how-do-we-meet-the-business-and-ml-objectives)
- Explanation of how the project's approach fulfills the defined objectives, including model metrics and success indicators.

6. [What Are the Recommendations for Further Action?](#what-are-the-recommendations-for-further-action)
- Detailed recommendations on implementing and refining retention strategies based on project findings.

7. [What Are the Pathways for Further Research and Model Enhancement?](#what-are-the-pathways-for-further-research-and-model-enhancement)  
- This section explores future directions to enhance feature engineering, improve model algorithms, integrate real-time data, refine retention strategies, expand dataset scope, boost interpretability, and establish continuous monitoring, ensuring the model’s long-term effectiveness.

8. [What Were the Key Challenges and Lessons Learned?](#what-were-the-key-challenges-and-lessons-learned)
- This section reflects on the challenges faced during the project, including data collection, model selection, feature engineering, and interpretability, along with the solutions and insights gained from overcoming these obstacles.

---

<a name="what-is-the-project-overview"></a>
# Project Overview

In today's competitive e-commerce landscape, customer retention has become as critical as customer acquisition. As companies invest heavily in acquiring new users, retaining these customers has proven to be a more cost-effective way of sustaining profitability and driving long-term growth. This project focuses on the strategic use of data science and machine learning to improve customer retention, predict customer lifetime value (CLV), and guide business interventions that enhance user loyalty.

The project is structured around key phases:
1. **Data Collection and Preprocessing**: Collecting and preparing customer data for modeling, including feature engineering and outlier handling.
2. **Predictive Modeling**: Building and tuning a machine learning model to predict churn, using historical customer behavior and engagement patterns.
3. **CLV Prediction**: Developing a model to estimate the lifetime value of each customer, enabling targeted retention strategies for high-value segments.
4. **Retention Strategy Evaluation**: Evaluating current retention strategies based on engagement metrics and making data-driven recommendations to further reduce churn.

---
<a name="what-are-the-project-objectives"></a>
# Defining Project Objectives

### 1. Business Objective: Reduce customer churn rate by 15% within the next 6 months.

The objective to reduce customer churn by **15%** over the next **6 months** is specifically designed to align with **real industry standards in e-commerce** and to create a tangible business impact. In the highly competitive e-commerce environment, customer retention is crucial to maintaining profitability and reducing customer acquisition costs.

- **Why 15%?** Aiming for a **15% reduction in churn** is both ambitious and realistic for e-commerce businesses. Industry benchmarks suggest that typical churn reduction targets range from **10-20%** over a 6-12 month period. A **15% reduction** places the project firmly within these standards, offering the business the opportunity to make a significant difference in customer retention and revenue. This is especially true for companies like **Amazon** and **eBay**, which leverage retention strategies to maintain their market position. Achieving a 15% reduction in churn will not only improve customer loyalty but also enhance long-term customer lifetime value (CLV), helping the business retain its most profitable customers.

- **Why 6 months?** A **6-month period** is an appropriate timeframe for tracking and achieving this goal in the e-commerce industry. It gives enough time for implementing retention strategies (e.g., targeted marketing, re-engagement campaigns) and measuring their effectiveness. Large e-commerce companies like **Shopify** or **Walmart** typically run retention programs on a quarterly or semi-annual basis to monitor the impact of their churn reduction efforts. This time period allows for strategic planning and execution while still providing sufficient feedback to adjust and refine campaigns. A 6-month window ensures the churn reduction effort is aggressive yet achievable.

---

### 2. ML Objective: Develop a machine learning model to accurately predict customers at risk of churn and provide actionable insights for retention strategies.

E-commerce companies process vast amounts of customer data, from purchase history to user engagement patterns (e.g., clicks, views, cart activity). The use of **machine learning** to analyze this data and predict churn has become a crucial tool in the e-commerce sector, where businesses rely on data-driven decisions to optimize their customer retention strategies.

- **Why use machine learning for churn prediction?** The adoption of machine learning is standard practice in modern e-commerce companies like **ASOS**, **Zappos**, and **Etsy**. These companies leverage machine learning models to predict which customers are at risk of churning and use these insights to guide their retention strategies. By using machine learning, we go beyond simple rule-based systems and instead rely on complex patterns in the data that provide accurate and actionable insights.

- **Actionable insights for retention strategies:** One of the key goals of the model is to deliver **actionable insights** for retention. By identifying specific behaviors that lead to churn (e.g., low login or checkout counts), the business can take targeted actions to prevent customer churn. Companies like **Chewy** and **Wayfair** use similar models to inform their retention tactics, offering personalized discounts or loyalty incentives based on customer behavior. These tailored interventions, guided by data, allow businesses to maximize the effectiveness of their retention efforts.

---

### 3. Success Metrics:

The success metrics set for this model are based on what is typically expected from predictive models in the **e-commerce industry**. These metrics ensure that the model not only performs well but also drives business outcomes by effectively identifying at-risk customers.

1. **Model accuracy**: > 80%  
   - **Why this metric?** In e-commerce, a churn prediction model must be highly accurate to justify the costs associated with retention campaigns. An **80% accuracy rate** is considered a minimum benchmark in **real industry standards**, ensuring that most predictions are correct. Companies like **Target** and **Zalando** use accuracy metrics to assess their models' reliability in guiding customer retention initiatives.

2. **Precision**: > 70%  
   - **Why this metric?** Precision is critical to ensure that resources are spent on customers who are actually at risk of churning. By maintaining a precision rate of over **70%**, the business avoids offering retention efforts (e.g., discounts, free shipping) to customers who were not likely to churn in the first place. Many **e-commerce platforms** use similar thresholds to optimize their marketing spend, ensuring that **false positives** don’t drain valuable resources.

3. **Recall**: > 75%  
   - **Why this metric?** Recall is essential for capturing as many at-risk customers as possible. In **e-commerce**, where even a small portion of churned customers can lead to large revenue losses, it’s crucial to capture a high percentage of the at-risk population. A recall rate of **>75%** aligns with **industry benchmarks**, ensuring that the model is capable of identifying most of the customers at risk of churn, allowing for effective interventions.

4. **Reduction in churn rate**: 15%  
   - **Why this metric?** A **15% reduction in churn** is not only realistic but also aligns with **real industry standards** in e-commerce. Studies show that reducing churn by even **5-10%** can lead to significant profitability gains, and a **15% reduction** positions the company for major improvements in customer retention. Platforms like **Etsy** and **Zappos** set similar reduction goals to ensure that they maintain a loyal customer base and long-term profitability.

---

### 4. Baseline: Current churn rate is 51.15%.

This baseline highlights a significant churn problem—more than **half of the customer base** is currently at risk of churning. For an e-commerce company, a churn rate above **50%** indicates a pressing need to implement data-driven retention strategies to avoid further revenue loss. Reducing churn at this level is essential to improve customer retention and long-term profitability, especially in industries where customer acquisition is expensive.

---

### 5. Target: Reduce churn rate to 36.15%.

The target of reducing the churn rate to **36.15%** is set based on the potential for measurable business impact. In e-commerce, retaining even **10-15% more customers** can significantly improve the company’s overall revenue and customer lifetime value (CLV). Leading e-commerce brands use similar benchmarks to reduce churn and increase profitability. By reaching this target, the business can sustain higher revenue while ensuring customer loyalty, which is essential for long-term growth in a highly competitive environment.

---

### Why These Objectives Align with Industry Practices

In the **e-commerce industry**, companies face continuous pressure to retain customers due to the low barriers for switching between platforms. The objectives set for this project are aligned with **real-world industry practices** and are designed to ensure that the model achieves both technical performance and business impact. By focusing on the right success metrics (accuracy, precision, recall, and churn reduction), the project guarantees that resources are used efficiently, and actionable insights are derived from customer data. These objectives place the business in a strong position to retain customers, increase profitability, and maintain long-term customer loyalty.

---

<a name="how-was-the-code-implemented"></a>
# Code Implementation Breakdown

For further code implementation, please refer to the [Churn Prediction Model Notebook](https://github.com/7-teens/7-teens-DSA3101-2410-Project/blob/main/Churn%20Prediction%20Model/churnmodel.ipynb) in the GitHub repository.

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

---

## Step 3: Handling Class Imbalance Using SMOTE

In this step, we address the issue of class imbalance in the dataset by using the SMOTE (Synthetic Minority Over-sampling Technique) method. Class imbalance occurs when there are significantly more instances of one class (e.g., non-at-risk customers) compared to the other (at-risk customers). To ensure that the churn prediction model performs well on both classes, we apply SMOTE to balance the dataset, followed by standardizing the features for effective model training.

### 1. Handling Class Imbalance Using SMOTE

```python
smote = SMOTE(random_state=42)  
X_resampled, y_resampled = smote.fit_resample(X, y)  
```

- **SMOTE**: We apply SMOTE to generate synthetic samples for the minority class (at-risk customers). By balancing the dataset, SMOTE helps prevent the model from becoming biased toward the majority class (non-at-risk customers), thus improving the model's ability to accurately detect at-risk customers. This is particularly important in churn prediction, where it is crucial to capture as many at-risk customers as possible.

### 2. Splitting the Data

```python
# Split the data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(X_resampled, y_resampled, test_size=0.3, random_state=42)  
```

- **Data Split**: After balancing the classes with SMOTE, we split the data into training and testing sets, using a 70/30 split (70% for training and 30% for testing). This split ensures that the model is trained on a large portion of the data and is evaluated on a separate test set to prevent overfitting. Using a separate test set also provides a measure of the model's generalization ability.

### 3. Standardizing the Features

```python
# Standardize the features
scaler = StandardScaler()  
X_train_scaled = scaler.fit_transform(X_train)  
X_test_scaled = scaler.transform(X_test)  
```

- **Standardization**: We standardize the features using `StandardScaler`, which transforms the data to have a mean of 0 and a standard deviation of 1. Standardization is essential for many machine learning models, especially those that rely on distance measures, as it ensures that each feature contributes equally to the model’s predictions. This step is important for achieving consistent model performance and avoiding feature dominance.

### 4. Tracking the Current Churn Rate

```python
# Track the current churn rate in the dataset
current_churn_rate = customer['at_risk'].mean() * 100  
```

- **Current Churn Rate**: We calculate the current churn rate in the dataset by measuring the proportion of at-risk customers. This provides a baseline for comparison with the predicted churn rate from the model, allowing us to evaluate the model's effectiveness in identifying at-risk customers.

---

### Conclusion for Step 3

In **Step 3**, we successfully handled class imbalance using SMOTE, split the data into training and testing sets, standardized the features, and calculated the current churn rate as a baseline metric. These preprocessing steps ensure that the model is trained on balanced, well-prepared data, which is essential for accurate and reliable churn prediction across different customer segments.

---

## Step 4: Churn Prediction Model (Using XGBoost Classifier)

In this step, we implement an **XGBoost** classifier to predict customer churn. **XGBoost** is chosen due to its efficiency and performance in handling large datasets and its ability to manage complex interactions between features. This model allows us to predict whether a customer is likely to churn based on their recent activity patterns.

### 1. Initialize the XGBoost Classifier

```python
xgb_clf = XGBClassifier(random_state=42)
```

### 2. Hyperparameter Tuning Using RandomizedSearchCV

We use `RandomizedSearchCV` to find the best hyperparameters for the XGBoost model, tuning parameters such as the number of estimators, learning rate, max depth, and class weight to achieve optimal model performance. Hyperparameter tuning is essential for enhancing model accuracy and generalizability.

```python
param_dist = {
    'n_estimators': [50, 100, 200],
    'learning_rate': [0.01, 0.1, 0.3],
    'max_depth': [3, 5, 7],
    'scale_pos_weight': [1, 2, 3]
}

# RandomizedSearchCV to find the best hyperparameters
random_search = RandomizedSearchCV(
    estimator=xgb_clf, 
    param_distributions=param_dist, 
    cv=5, 
    n_jobs=-1, 
    verbose=0, 
    scoring='accuracy', 
    n_iter=10, 
    random_state=42
)
random_search.fit(X_train_scaled, y_train)

# Get the best model from RandomizedSearchCV
best_xgb_clf = random_search.best_estimator_
```

### 3. Train the XGBoost Model Using the Best Hyperparameters

After selecting the best hyperparameters through RandomizedSearchCV, we train the XGBoost model on the scaled training data. This ensures the model is well-tuned to identify patterns that indicate whether a customer is at risk of churn.

```python
best_xgb_clf.fit(X_train_scaled, y_train)
```

### 4. Make Predictions on the Test Set

Once the model is trained, we make predictions on the test set to evaluate its performance. This will help assess how well the model generalizes to unseen data.

```python
y_pred_xgb = best_xgb_clf.predict(X_test_scaled)
```

### 5. Make Predictions on Training Data and Calculate Evaluation Metrics

To get a comprehensive understanding of the model's performance, we calculate metrics on both the training and test data, including accuracy, precision, recall, F1-score, and AUC. These metrics provide a holistic view of how well the model distinguishes between at-risk and non-at-risk customers.

```python
# Make Predictions on Training Data
y_pred_train_xgb = best_xgb_clf.predict(X_train_scaled)

# Calculate Evaluation Metrics for Training Data
accuracy_train_xgb = accuracy_score(y_train, y_pred_train_xgb)
precision_train_xgb = precision_score(y_train, y_pred_train_xgb)
recall_train_xgb = recall_score(y_train, y_pred_train_xgb)
f1_train_xgb = f1_score(y_train, y_pred_train_xgb)
roc_auc_train_xgb = roc_auc_score(y_train, best_xgb_clf.predict_proba(X_train_scaled)[:, 1])

# Print Training Set Model Performance
print("\nXGBoost Model Performance on Training Data:")
print(f"Accuracy: {accuracy_train_xgb:.2f}")
print(f"Precision: {precision_train_xgb:.2f}, Recall: {recall_train_xgb:.2f}, F1-Score: {f1_train_xgb:.2f}, AUC: {roc_auc_train_xgb:.2f}")

# Make Predictions on Test Data
y_pred_xgb = best_xgb_clf.predict(X_test_scaled)

# Calculate Evaluation Metrics for Test Data
accuracy_xgb = accuracy_score(y_test, y_pred_xgb)
precision_xgb = precision_score(y_test, y_pred_xgb)
recall_xgb = recall_score(y_test, y_pred_xgb)
f1_xgb = f1_score(y_test, y_pred_xgb)
roc_auc_xgb = roc_auc_score(y_test, best_xgb_clf.predict_proba(X_test_scaled)[:, 1])
```

### 6. Predict Churn Rate and Compare Actual vs Predicted Churn Rate

We calculate the predicted churn rate and compare it to the actual churn rate in the dataset. This comparison helps us assess the model's effectiveness in identifying customers at risk of churn.

```python
# Predict Churn Rate and Compare Actual vs Predicted Churn Rate
y_pred_proba = best_xgb_clf.predict_proba(X_test_scaled)[:, 1]
predicted_churn_rate = (y_pred_xgb == True).mean() * 100

# Print Test Set Model Performance
print(f"\nXGBoost Model Performance on Test Data:")
print(f"Accuracy: {accuracy_xgb:.2f}")
print(f"Precision: {precision_xgb:.2f}, Recall: {recall_xgb:.2f}, F1-Score: {f1_xgb:.2f}, AUC: {roc_auc_xgb:.2f}")

# Print Churn Rates and Model Performance
print(f"\nCurrent churn rate in dataset: {current_churn_rate:.2f}%")
print(f"\nPredicted churn rate: {predicted_churn_rate:.2f}%")
```

---

## Model Performance Summary
<img width="461" alt="image" src="https://github.com/user-attachments/assets/c583e33b-710c-46da-9372-3f1dc759862b">

### XGBoost Model Performance on Training Data:
- **Accuracy**: 0.82
- **Precision**: 0.75
- **Recall**: 0.95
- **F1-Score**: 0.84
- **AUC**: 0.89

### XGBoost Model Performance on Test Data:
- **Accuracy**: 0.81
- **Precision**: 0.76
- **Recall**: 0.95
- **F1-Score**: 0.84
- **AUC**: 0.89

### Current Churn Rate in Dataset:
- **Churn Rate**: 51.15%
  - The current churn rate reflects the percentage of customers in the dataset who are classified as 'at risk' based on more than 60 days of inactivity.

### Predicted Churn Rate:
- **Predicted Churn Rate**: 66.57%
  - The predicted churn rate is calculated from the model's predictions, representing the percentage of customers the model identifies as being at risk of churn based on recent activity patterns.

---

## Explanation of Metrics

- **Precision**: Indicates the proportion of customers identified as at-risk who are genuinely at risk.
- **Recall**: Reflects the model's capability to identify all at-risk customers.
- **F1-Score**: Provides a balance between precision and recall.
- **AUC**: Measures the model's ability to distinguish between at-risk and non-at-risk customers.

---

### 7. Feature Importance Analysis Using XGBoost Built-in Feature Importance and SHAP

### 7.1. Feature Importance Using XGBoost’s Built-in Feature Importance

The importance scores generated by XGBoost reveal which features most influence the prediction of churn.
```python
xgb_importance = best_xgb_clf.feature_importances_
importance_df = pd.DataFrame({'feature': features, 'importance': xgb_importance})
importance_df = importance_df.sort_values('importance', ascending=False)
```

#### Top Factors Contributing to Churn:
<img width="872" alt="image" src="https://github.com/user-attachments/assets/6c40fbc9-c708-495a-9d91-7c0e7cbc6240">
<img width="356" alt="image" src="https://github.com/user-attachments/assets/c14cdd69-9dd7-4441-bf62-b1f8dc76505c">

The top three features are as follows:

1. **checkout_count_last_30_days (Importance: 0.937740)**: This feature has the highest importance, indicating that the number of checkouts in the last 30 days is a significant factor in determining whether a customer will churn. Customers with fewer checkouts are more likely to churn, as explained by the SHAP values.

2. **login_count_last_30_days (Importance: 0.059491)**: Although less important than checkout_count, this feature also plays a role in predicting churn. Customers who log in less frequently tend to have a higher churn risk.

3. **open_count_last_30_days (Importance: 0.002769)**: This feature has the least importance among the top three. It suggests that the number of times a customer opened emails or notifications is not a major factor in predicting churn for most cases, though it can be relevant in specific instances.


### 7.2. SHAP Values to Explain Model Predictions

SHAP (SHapley Additive exPlanations) is used to provide interpretability by explaining how each feature contributes to individual predictions. SHAP values offer insights into feature importance at a global level and help identify which behaviors most significantly influence churn risk.

```python
explainer = shap.Explainer(best_xgb_clf)
shap_values = explainer(X_test_scaled)
shap.summary_plot(shap_values, X_test_scaled, feature_names=features)
```

---

## SHAP Interpretation
<img width="775" alt="image" src="https://github.com/user-attachments/assets/40e44555-11bf-4ba4-922c-9d93b29f9e11">

### SHAP Values Explanation:

#### Feature 2 (checkout_count_last_30_days):
- SHAP values indicate that low values of `checkout_count_last_30_days` (shown in blue) are associated with higher churn risk, as reflected by positive SHAP values. Customers with low checkout activity are more likely to churn.
- High values of this feature (in red) correlate with lower churn risk, indicated by negative SHAP values on the left. This suggests that customers who frequently check out are more engaged and less likely to churn.

#### Feature 1 (login_count_last_30_days):
- For `login_count_last_30_days`, low values (blue) also contribute to a higher risk of churn, as indicated by the positive SHAP values.
- Conversely, higher values (red) reduce churn risk, shown by negative SHAP values on the left. This implies that customers who log in frequently are more likely to remain engaged and less likely to churn, while those with infrequent logins are at greater risk.

#### Feature 0 (open_count_last_30_days):
- For `open_count_last_30_days`, many SHAP values are near zero, indicating that for many instances, this feature does not significantly influence the model's prediction.
- However, low values (blue) can increase the churn risk, pushing SHAP values slightly to the right (positive), while high values (red) slightly decrease the churn risk, pushing SHAP values to the left (negative).
- This suggests that while `open_count_last_30_days` may not be a strong predictor overall, low engagement in terms of email opens can indicate a higher likelihood of churn in specific cases.
---

## Why **XGBoost Classifier**?

In this project, several machine learning models were tested, including **Logistic Regression**, **Decision Tree**, **Random Forest**, and **Gradient Boosting**, to assess their effectiveness in predicting customer churn. While each model has its strengths, **XGBoost** was ultimately selected as the best-performing model for several reasons:

#### 1. **XGBoost as a Regularized Ensemble Model**:
- **XGBoost** is an **ensemble method** that builds multiple decision trees sequentially, improving on the errors of the previous trees. This boosting method gives it a clear advantage over simpler models like Logistic Regression and Decision Trees.
- **Regularization**: Unlike standard Gradient Boosting models, XGBoost incorporates **L1 (Lasso)** and **L2 (Ridge)** regularization. This helps prevent overfitting, a common issue with models like Decision Trees or Random Forests that can be too flexible and overfit the training data.
- The combination of boosting and regularization allows XGBoost to produce more **generalized** models, meaning that it performs well on both training and unseen test data. This generalization is critical for real-world applications like predicting customer churn, where the model must handle various customer behaviors without overfitting to training data nuances.

#### 2. **Performance Compared to Other Models**:
- **Logistic Regression**: This model struggled with underfitting due to its simplicity. Logistic Regression assumes a linear relationship between the features and the target variable (churn), which does not capture the complexity of customer behaviors.
- **Decision Tree**: While more flexible than Logistic Regression, Decision Trees are prone to overfitting and may not perform well with large datasets like those found in e-commerce.
- **Random Forest**: Random Forest improves over Decision Trees by averaging multiple trees to reduce variance. However, it still lacked the level of precision and recall we needed for a high-stakes application like churn prediction.
- **Gradient Boosting**: Gradient Boosting models, like Random Forest, aggregate multiple weak learners to improve predictions, but they are not as efficient or regularized as XGBoost. Gradient Boosting performed well but fell short in both training speed and overall accuracy when compared to XGBoost.

#### 3. **XGBoost Outperforms Industry Standards**:
- XGBoost has become a widely used model in industry applications due to its **speed**, **accuracy**, and ability to handle large, complex datasets. Companies like **Amazon** and **Netflix** often use XGBoost for recommendation systems and customer churn prediction.
- In e-commerce, where the typical **accuracy for churn models** ranges between **70% and 80%**, XGBoost exceeded expectations by achieving an accuracy of **81%**, a precision of **76%**, and a recall of **95%**. The high recall is particularly important in churn prediction because it ensures that the majority of customers at risk of churning are correctly identified.
- Furthermore, **SHAP (SHapley Additive exPlanations)** values were used to interpret the model’s predictions, providing transparency about which features had the most significant impact on churn. This feature adds another layer of interpretability that many industry-standard models lack.

#### 4. **Feature Importance and Interpretability**:
- By examining the **feature importance** generated by XGBoost, we can see which features are most influential in predicting customer churn. The top factors contributing to churn in this case were:
  - **checkout_count_last_30_days**: Indicates that customers with fewer checkouts in the last 30 days are more likely to churn.
  - **login_count_last_30_days**: Shows that customers with fewer logins are also at a higher risk of churning.
  - **open_count_last_30_days**: Provides insights into how often a customer engages with the platform by opening it.

- This level of interpretability helps businesses focus on the right strategies. For example, by increasing checkouts or incentivizing logins, companies can proactively engage customers before they churn.

#### 5. **Scalability and Speed**:
- XGBoost is optimized for both **memory usage** and **execution speed**, allowing it to handle large datasets commonly found in e-commerce. It supports **parallel processing**, which significantly speeds up training time compared to traditional Gradient Boosting models. This makes it not only effective but also scalable for businesses with large customer databases.
- Additionally, XGBoost's ability to handle **imbalanced datasets** (such as those common in churn prediction) through techniques like **scale_pos_weight** ensures better performance even when the number of churners is much smaller than non-churners.

### Conclusion:
- The choice of **XGBoost** goes beyond industry standards. Its ability to efficiently handle large datasets, regularize models to avoid overfitting, and provide interpretable results through SHAP analysis positions it as a robust solution for churn prediction.
- XGBoost provides not only excellent accuracy and recall but also actionable insights into which features drive customer churn. This makes it an ideal choice for businesses looking to proactively reduce churn and maximize customer lifetime value.

---

## Step 5: Customer Segmentation (Clustering)

In this step, we apply **KMeans clustering** to group customers based on their engagement behaviors over the last 30 days. Clustering enables us to identify distinct customer segments that differ in terms of activity levels, allowing for targeted retention and marketing strategies. The features used for clustering include:

- **open_count_last_30_days**: Number of times a customer opened the app in the last 30 days.
- **login_count_last_30_days**: Number of times a customer logged into the app in the last 30 days.
- **checkout_count_last_30_days**: Number of checkouts performed by the customer in the last 30 days.

### 1. Define Features and Normalize Data

We start by defining the features used for clustering. To ensure the data is on a similar scale, we standardize it using `StandardScaler`. Standardization is crucial for clustering algorithms like KMeans, as it prevents features with larger ranges from disproportionately influencing the cluster formation.

```python
    # Ensure the necessary features are defined
    features = ['open_count_last_30_days', 'login_count_last_30_days', 'checkout_count_last_30_days']

    # Normalize data for clustering
    scaler_clustering = StandardScaler()
    customer_scaled = scaler_clustering.fit_transform(customer[features])

```

### 2. Apply KMeans Clustering

```python
With the standardized data, we apply KMeans clustering. Here, we specify `n_clusters=3` to create three distinct segments of customers based on their engagement levels. The `random_state` is set for reproducibility.

    # KMeans clustering to group customers based on engagement
    n_clusters = 3 
    kmeans = KMeans(n_clusters=n_clusters, random_state=42)
    customer['cluster'] = kmeans.fit_predict(customer_scaled)
```

### 3. Visualize Customer Clusters and At-Risk Customers

```python
To gain insights into the clustering results, we visualize the customer segments along with their at-risk status. This allows us to identify which clusters may have a higher proportion of at-risk customers, providing a clear view of engagement patterns.

    # Ensure 'at_risk' is a boolean column
    customer['at_risk'] = customer['at_risk'].astype(bool)

    # Visualize customer clusters and at-risk customers
    plt.figure(figsize=(10, 6))
    sns.scatterplot(data=customer, 
                    x='open_count_last_30_days', 
                    y='checkout_count_last_30_days', 
                    hue='cluster', 
                    palette='Set1', 
                    style='at_risk',  
                    markers={True: 'X', False: 'o'},  
                    alpha=0.6)

    # Adding labels and title for better readability
    plt.title('Customer Segmentation with Churn Risk')
    plt.xlabel('Open Count in Last 30 Days')
    plt.ylabel('Checkout Count in Last 30 Days')
    plt.legend(title='Cluster & Churn Risk', loc='upper right')
    plt.grid(True)
    plt.show()
```

### 4. Analyze Cluster Characteristics

By analyzing the characteristics of each cluster, we can understand the behaviors of different customer segments. This analysis provides valuable insights that can inform targeted marketing and retention strategies.

```python
    # Analyze cluster characteristics
    for cluster in range(n_clusters):
        print(f"\nCluster {cluster} Characteristics:")
        print(customer[customer['cluster'] == cluster][features].describe())
```

---
<img width="903" alt="image" src="https://github.com/user-attachments/assets/f78cb98c-252c-457a-aa90-c9c144f1dcb7">
<img width="487" alt="image" src="https://github.com/user-attachments/assets/3934c81d-c97a-4066-bcb9-0caf4e3b2e80">
<img width="493" alt="image" src="https://github.com/user-attachments/assets/af912acb-198a-4c73-aec1-f9f5e764a49e">
<img width="484" alt="image" src="https://github.com/user-attachments/assets/ecb8e6c8-a5bb-4aea-abc7-dadf56912f20">

### Explanation of Customer Segmentation Analysis

The customer segmentation resulted in three distinct clusters, differentiated based on customer activity over the last 30 days. Below is a detailed breakdown of each cluster and the insights derived from their behavioral patterns:

#### Cluster 0: Moderately Engaged Customers
- **Open Count**: Average of 7.86 opens in the last 30 days.
- **Login Count**: Median of 5.5 logins, with a range extending up to 78.
- **Checkout Count**: Relatively low, with a mean of 1.67 checkouts.

**Insight**:  
Customers in this cluster exhibit moderate engagement, with frequent logins but relatively few checkouts. These customers may benefit from personalized recommendations or targeted promotions to increase their conversion rates.

#### Cluster 1: Low-Engagement / At-Risk Customers
- **Open Count**: Very low, with a median of 0 opens in the last 30 days.
- **Login Count**: Median of 2 logins, but a significant portion have logged in less or not at all.
- **Checkout Count**: Low, with a median of 0 and a maximum of 31 checkouts.

**Insight**:  
This segment represents customers who are at risk of churning due to very low engagement. They have minimal interaction with the platform. Reactivation campaigns (e.g., special offers, reminders, or incentives) are needed to re-engage these users before they churn entirely.

#### Cluster 2: Highly Engaged / High-Value Customers
- **Open Count**: Average of 2.24 opens, with some customers reaching as high as 13.
- **Login Count**: High engagement with a median of 70 logins, and some customers logging in as much as 522 times.
- **Checkout Count**: Strong purchasing behavior, with a median of 15.5 checkouts and up to 286 checkouts in the last 30 days.

**Insight**:  
These are the most valuable customers. Their high activity suggests loyalty and regular engagement with the platform. Retention strategies like loyalty programs, exclusive offers, or premium customer service can help maintain and enhance their engagement.

---

### Key Takeaways
- **Clear Segmentation**: The segmentation successfully identifies three distinct groups with varying behaviors, allowing for tailored engagement strategies.
- **Cluster 1 (At-Risk)**: Customers in this group are at risk of churn. Efforts should be focused on re-engaging them through targeted marketing and personalized offers.
- **Cluster 2 (High-Value)**: This cluster comprises loyal and active customers. Retention efforts (e.g., loyalty rewards) should prioritize keeping this group engaged and satisfied.

---

## Recommendations for Future Action

#### 1. **Cluster 0: Moderately Engaged Customers**
   - **Objective**: Increase conversion and purchasing frequency by moving these customers from engagement to transaction.

   **Priority Actions**:
   
   - **Personalized Product Recommendations**:
     - Use browsing and engagement history to suggest products that are highly relevant to individual preferences. Display recommendations on the home page, in email newsletters, or via app notifications.
     - Highlight products that align with their recent interactions but add an element of discovery, such as trending items or new arrivals in their preferred categories.
   
   - **Upsell & Cross-Sell Strategies**:
     - Implement cross-selling recommendations at checkout to introduce additional relevant items based on their cart contents. For example, offer accessory products or related items they might find useful.
     - Use upsell techniques by suggesting premium or higher-value versions of products they have previously purchased or shown interest in.
   
   - **Loyalty Program Enrollment**:
     - Encourage enrollment in a loyalty program by highlighting potential benefits such as rewards points, exclusive discounts, or early access to new products.
     - Emphasize how frequent purchases or engagement can lead to additional rewards, which may motivate them to engage more deeply with the platform.

   - **Dynamic Content and Interactive Features**:
     - Increase engagement by offering dynamic content (e.g., product videos, customer reviews) that enhances the browsing experience. Interactive content like quizzes or product match finders can make the experience more engaging.
     - Promote user-generated content by encouraging reviews or ratings for previously purchased items, fostering a sense of community and enhancing the likelihood of repeat purchases.

---
#### 2. **Cluster 1: Low-Engagement / At-Risk Customers**
   - **Objective**: Prevent churn by re-engaging these customers with targeted incentives and outreach.
   
   **Priority Actions**:
   
   - **Reactivation Campaigns with Time-Sensitive Offers**:
     - Deploy reactivation campaigns with exclusive, time-limited offers such as discounts, free trials, or special promotions. These can create urgency and encourage immediate engagement.
     - Experiment with A/B testing to identify which incentives (e.g., discount percentage, personalized offers) generate the highest re-engagement rates.
   
   - **Personalized Reminders & Notifications**:
     - Set up automated reminders tailored to these customers, such as "We miss you!" emails, app notifications about new or popular products, or low-stock alerts on items they previously viewed.
     - Highlight features or services they haven’t utilized to create new interest and engagement.
   
   - **Customer Feedback Collection**:
     - Send brief surveys to understand why these customers are disengaged. Collecting insights on their pain points or preferences can guide tailored interventions.
     - Consider offering a small incentive for completing the survey (e.g., a discount coupon), which can serve the dual purpose of gathering feedback and driving immediate engagement.

   - **Enhanced Onboarding or Re-Onboarding Experience**:
     - For returning customers who re-engage, implement a “welcome back” experience. This could include an onboarding sequence that introduces them to new features or highlights what’s changed.
     - Include tutorials or guided tours for customers who show minimal engagement, ensuring they understand how to maximize value from the platform.

---

#### 3. **Cluster 2: Highly Engaged / High-Value Customers**
   - **Objective**: Retain and reward loyalty by deepening engagement and creating exclusive experiences.

   **Priority Actions**:
   
   - **Exclusive Loyalty Rewards & VIP Program**:
     - Establish a VIP program for high-value customers, offering exclusive perks such as free shipping, priority customer service, or early access to sales.
     - Provide tailored offers or access to exclusive items as a reward for loyalty, reinforcing their connection to the brand.
   
   - **Personalized Engagement Based on Purchase History**:
     - Utilize advanced recommendation algorithms to offer highly personalized product suggestions that align with their tastes and purchasing behavior.
     - Celebrate milestones (e.g., anniversaries of first purchase, spending thresholds) with unique gifts or discounts, making them feel valued and appreciated.
   
   - **Content-Driven Retention (E.g., Tutorials, Insider Tips)**:
     - For products that require some expertise, offer tutorials, insider tips, or “how-to” guides. For example, if they frequently purchase high-tech gadgets, offer advanced usage tips to increase product satisfaction.
     - Create a content hub or monthly newsletter focused on their product preferences to enhance brand attachment through valuable content.
   
   - **Gather Insights to Enhance Experience**:
     - Conduct in-depth customer interviews or focus groups with a subset of high-value customers to understand what they love most about the brand and identify areas for improvement.
     - Use insights gathered to refine strategies and offerings, ensuring they continue to meet or exceed expectations.

---

### General Recommendations Across All Clusters

1. **Behavioral Segmentation-Driven Marketing**:
   - Use the segmentation model as a foundation for dynamic marketing. Tailor email, push notifications, and in-app messaging based on each customer’s engagement cluster, ensuring they receive content and offers that align with their activity level.

2. **Regularly Update Segmentation Model**:
   - Customer behaviors and preferences evolve, so it's essential to update the segmentation periodically to capture changing patterns. Regular updates to the model ensure marketing strategies remain relevant and effective.

3. **Real-Time Monitoring and Alerts**:
   - Implement real-time monitoring to detect significant behavioral shifts, such as a high-value customer becoming less active. Set up alerts that trigger targeted campaigns when specific changes are detected, allowing proactive engagement.

4. **Continuous A/B Testing of Engagement Strategies**:
   - Regularly test different messaging strategies, discount types, and campaign structures to optimize engagement for each segment. Monitor the impact on key metrics like conversion rates, average order value, and churn reduction.

---

### Summary

These prioritized recommendations allow for targeted, actionable strategies tailored to each customer segment. By implementing these actions, you can enhance engagement, improve retention, and maximize customer lifetime value across different segments:

- **Cluster 0**: Encourage moderate users to increase engagement and purchasing frequency through recommendations, loyalty programs, and interactive features.
- **Cluster 1**: Reactivate at-risk customers with immediate incentives and reminders.
- **Cluster 2**: Reward high-value customers with exclusive offers, VIP treatment, and tailored content to reinforce loyalty and satisfaction.

---

## Step 6: Predicting Customer Lifetime Value (CLV)

In this step, we implement a **RandomForestRegressor** model to predict Customer Lifetime Value (CLV) using a combination of recent customer activity data. CLV prediction helps in identifying high-value customers and understanding potential revenue from different customer segments. This model uses features based on customer engagement and activity frequency.

### 1. Data Preprocessing

To prepare the data for CLV prediction, we conduct feature engineering, handle outliers, and fill missing values.

### Using Total Number of Purchases as a Proxy for CLV
```python
customer['total_checkout'] = (
    customer['checkout_count_last_10_days'] +
    customer['checkout_count_last_30_days'] +
    customer['checkout_count_last_60_days']
)
```

### Outlier Handling Using Isolation Forest
We remove outliers in the `total_checkout` feature to prevent extreme values from skewing the model’s predictions.

```python
iso_forest = IsolationForest(contamination=0.01)  # Set contamination level based on data characteristics
outliers = iso_forest.fit_predict(customer[['total_checkout']])
customer_filtered = customer[outliers == 1]
```

### Feature Engineering
1. **Engagement Rate**: Ratio of logins to opens, capturing customer engagement levels.
2. **Average Checkout**: Average of checkout counts over the last 10, 30, and 60 days, providing a steady measure of recent purchasing behavior.

```python
customer_filtered['engagement_rate'] = (
    customer_filtered['login_count_last_30_days'] / customer_filtered['open_count_last_30_days'].replace(0, np.nan)
)
customer_filtered['avg_checkout'] = customer_filtered['total_checkout'] / 3
```

### Handling Missing Values
To handle customers with no opens, we replace missing values in `engagement_rate` with 0.

```python
customer_filtered['engagement_rate'].fillna(0, inplace=True)
```

### 2. Preparing Features and Target for the Model

We select relevant features and define the target variable `total_checkout` as a proxy for CLV.

```python
X_clv = customer_filtered[['open_count_last_30_days', 'login_count_last_30_days', 'engagement_rate', 'avg_checkout']]
y_clv = customer_filtered['total_checkout']
```

### 3. Train-Test Split

We split the data into training and test sets, with 70% for training and 30% for testing.

```python
X_clv_train, X_clv_test, y_clv_train, y_clv_test = train_test_split(X_clv, y_clv, test_size=0.3, random_state=42)
```

### 4. Hyperparameter Tuning Using RandomizedSearchCV

We perform hyperparameter tuning to optimize the **RandomForestRegressor** model. This includes tuning parameters such as the number of estimators, max depth, min samples split, and max features to improve model accuracy and generalizability.

```python
param_grid = {
    'n_estimators': [100, 200, 300, 400, 500],
    'max_depth': [None, 10, 20, 30, 40, 50],
    'min_samples_split': [2, 5, 10],
    'min_samples_leaf': [1, 2, 4],
    'max_features': ['auto', 'sqrt', 'log2']
}

rf = RandomForestRegressor(random_state=42)
random_search = RandomizedSearchCV(
    estimator=rf, 
    param_distributions=param_grid, 
    n_iter=100, 
    cv=5, 
    verbose=0, 
    random_state=42, 
    n_jobs=-1
)
random_search.fit(X_clv_train, y_clv_train)

# Get the best model from RandomizedSearchCV
best_rf = random_search.best_estimator_
```

### 5. Train the Model Using the Best Hyperparameters

With the optimized hyperparameters, we train the **RandomForestRegressor** on the training set.

```python
best_rf.fit(X_clv_train, y_clv_train)
```

### 6. Model Evaluation

We evaluate the model on both the training and test sets, calculating metrics like R-squared, Mean Absolute Error (MAE), and Root Mean Squared Error (RMSE).

### Cross-Validation for Model Performance

```python
cv_scores = cross_val_score(best_rf, X_clv_train, y_clv_train, cv=5, scoring='neg_mean_absolute_error')
print(f"Cross-Validation MAE: {-cv_scores.mean():.2f}")
``` 

### Training Set Performance
```python
y_clv_train_pred = best_rf.predict(X_clv_train)

r_squared_train = best_rf.score(X_clv_train, y_clv_train)
mae_train = mean_absolute_error(y_clv_train, y_clv_train_pred)
rmse_train = np.sqrt(mean_squared_error(y_clv_train, y_clv_train_pred))

print("\nTraining Set:")
print(f"R-squared: {r_squared_train:.2f}")
print(f"Mean Absolute Error (MAE): {mae_train:.2f}")
print(f"Root Mean Squared Error (RMSE): {rmse_train:.2f}")
```

### Test Set Performance
```python
y_clv_pred = best_rf.predict(X_clv_test)

r_squared_test = best_rf.score(X_clv_test, y_clv_test)
mae_test = mean_absolute_error(y_clv_test, y_clv_pred)
rmse_test = np.sqrt(mean_squared_error(y_clv_test, y_clv_pred))

print("\nTest Set:")
print(f"R-squared: {r_squared_test:.2f}")
print(f"Mean Absolute Error (MAE): {mae_test:.2f}")
print(f"Root Mean Squared Error (RMSE): {rmse_test:.2f}")
```
<img width="316" alt="image" src="https://github.com/user-attachments/assets/72e93749-f3eb-4861-8c90-e8b47c230563">


### 7. Visualization: Predicted vs Actual CLV

To visualize model performance, we plot **Predicted CLV** vs. **Actual CLV**.

```python
plt.figure(figsize=(10, 6))
plt.scatter(y_clv_test, y_clv_pred, alpha=0.5, label='Data points')  
plt.plot([y_clv_test.min(), y_clv_test.max()],
         [y_clv_test.min(), y_clv_test.max()], 'r--', label='Perfect Prediction')  
plt.title('Predicted vs Actual CLV')
plt.xlabel('Actual CLV')
plt.ylabel('Predicted CLV')
plt.grid(True)
plt.legend()
plt.show()
```
<img width="846" alt="image" src="https://github.com/user-attachments/assets/39d050bc-2d4f-483f-a0e4-3196676d93a9">

### 8. Feature Importance Analysis

We examine the importance of each feature in predicting CLV using feature importance scores from the model.

```python
importances = best_rf.feature_importances_
feature_importances = pd.DataFrame({'feature': X_clv.columns, 'importance': importances}).sort_values('importance', ascending=False)

plt.figure(figsize=(10, 6))
sns.barplot(x='importance', y='feature', data=feature_importances)
plt.title('Feature Importance')
plt.show()
```
<img width="1007" alt="image" src="https://github.com/user-attachments/assets/2c1a9e60-b0de-4f28-9aa0-a2cb0aa6567a">

### 9. High-Risk Customer Identification

Define a threshold for high-risk customers based on the predicted CLV, focusing on those with lower lifetime value.

```python
average_predicted_clv = y_clv_pred.mean()
high_risk_threshold = average_predicted_clv * 0.75

X_clv_test_with_ids = pd.DataFrame(X_clv_test, columns=X_clv.columns)
X_clv_test_with_ids['customer_id'] = customer_filtered.loc[X_clv_test.index, 'customer_id'].values
X_clv_test_with_ids['predicted_clv'] = y_clv_pred

X_clv_test_with_ids['high_risk'] = y_clv_pred < high_risk_threshold
high_risk_customers = X_clv_test_with_ids[X_clv_test_with_ids['high_risk'] == True]

print("\nNumber of High-Risk Customers:", high_risk_customers.shape[0])
print(high_risk_customers[['customer_id', 'predicted_clv', 'high_risk']])
```
<img width="366" alt="image" src="https://github.com/user-attachments/assets/702579f0-aef2-4efe-a1a1-7e652ef36625">
<img width="848" alt="image" src="https://github.com/user-attachments/assets/8a503ebe-5079-4f4a-b190-aeba55e994bc">

### 10. SHAP Analysis for Model Interpretability

To interpret feature influence on predictions, we use SHAP values, which provide insights into each feature’s contribution to CLV predictions.

```python
explainer = shap.TreeExplainer(best_rf)
shap_values = explainer.shap_values(X_clv_test)

shap.summary_plot(shap_values, X_clv_test)
```
<img width="771" alt="image" src="https://github.com/user-attachments/assets/e9151076-9d07-4cb0-8bc4-3bf4f7e5163f">

### SHAP Analysis for Model Interpretability

#### SHAP Values Explanation:

- SHAP values are used to interpret the contribution of each feature to the model's predictions. Here’s a breakdown of the SHAP values for the top features:

#### Feature 3 (avg_checkout):
- SHAP values indicate that **avg_checkout** has the most significant impact on CLV predictions.
- Low values of **avg_checkout** (shown in blue) are associated with lower predicted CLV, indicated by negative SHAP values on the left. This suggests that customers with fewer average checkouts are likely to have a lower lifetime value.
- Conversely, higher values of **avg_checkout** (in red) are associated with higher CLV, pushing the SHAP values to the right. These customers tend to generate more purchases and thus contribute more to overall customer lifetime value.

#### Feature 2 (login_count_last_30_days):
- **login_count_last_30_days** also plays an important role in predicting CLV.
- Customers with lower login counts (in blue) are linked to lower CLV, contributing to negative SHAP values on the left. This implies that customers who do not frequently log in are likely to generate less lifetime value.
- Higher login counts (in red) are associated with positive SHAP values, indicating that more active customers (those who log in frequently) are likely to have a higher predicted CLV.

#### Feature 1 (engagement_rate):
- **engagement_rate** influences the model, though less significantly compared to **avg_checkout** and **login_count_last_30_days**.
- Low values of **engagement_rate** (in blue) are linked to lower predicted CLV, suggesting that customers who engage less with the platform (low login-to-open ratio) tend to have lower lifetime value.
- Higher **engagement_rate** (in red) positively affects CLV predictions, as more engaged customers (those who log in frequently compared to how often they open the platform) are more valuable to the business.

#### Feature 0 (open_count_last_30_days):
- **open_count_last_30_days** has the smallest impact on the model’s predictions.
- SHAP values near zero for most instances suggest that this feature has a relatively weak influence on predicting CLV.
- However, customers with very low **open_count_last_30_days** (in blue) still tend to have lower CLV, pushing SHAP values slightly negative. This indicates that a lack of activity in terms of opens can hint at a lower lifetime value in some cases.

---

### Why **RandomForestRegressor**?

1. **Ability to Handle Non-Linearity and Complex Interactions**:
   - **RandomForestRegressor** builds multiple decision trees during training and combines their outputs, effectively capturing non-linear relationships and complex feature interactions.
   - Given that CLV prediction involves features with intricate interdependencies (e.g., engagement patterns and purchase frequency), Random Forest’s ensemble approach makes it suitable for modeling these complexities accurately.

2. **Feature Importance for Interpretability**:
   - Random forests provide feature importance scores, highlighting the impact of each feature on CLV prediction. This interpretability aligns with business needs, helping prioritize the factors that significantly influence CLV, which informs targeted marketing and retention strategies.

3. **Robustness and Flexibility with Hyperparameter Tuning**:
   - Random Forest allows for a variety of tunable parameters, such as the number of trees (`n_estimators`), maximum depth (`max_depth`), and minimum samples per split (`min_samples_split`). These parameters can be optimized to achieve a balance between bias and variance, enhancing model generalizability.
   - Using **RandomizedSearchCV** for hyperparameter tuning, we optimized the model to perform robustly across both training and test sets.

4. **Scalability for Large Datasets**:
   - Random forests are computationally efficient, capable of handling large datasets with parallel processing. This efficiency was essential given the dataset size, ensuring quick predictions without compromising accuracy.

---

### Other Models Considered and Comparison with **RandomForestRegressor**

We evaluated several models before finalizing **RandomForestRegressor**. Here’s a summary of the alternatives and why they were not selected:

1. **Linear Regression**:
   - **Pros**: Simplicity and interpretability. Linear Regression performs well on datasets with linear relationships and is computationally lightweight.
   - **Cons**: The model assumes a linear relationship between features and the target, which limits its ability to capture complex, non-linear relationships in customer data.
   - **Outcome**: Linear Regression exhibited high bias and was unable to capture variability in the data, leading to low predictive accuracy for CLV.

2. **Decision Tree Regressor**:
   - **Pros**: Decision Trees can capture non-linear relationships and complex feature interactions, making them more flexible than Linear Regression.
   - **Cons**: Decision Trees tend to overfit, especially with high-dimensional data, without the stability provided by ensemble methods.
   - **Outcome**: The Decision Tree Regressor overfit the training data, leading to high variance in test set predictions and reducing its suitability for CLV prediction.

3. **Gradient Boosting Regressor**:
   - **Pros**: Gradient Boosting builds trees sequentially, improving upon previous errors, which often yields high accuracy for complex datasets.
   - **Cons**: Although accurate, Gradient Boosting is computationally intensive and prone to overfitting without careful tuning. Its lack of parallel processing also made it less efficient on larger datasets.
   - **Outcome**: Gradient Boosting performed well in terms of accuracy, but the higher computational cost and tuning complexity made Random Forest a more balanced choice.

---

### Final Decision: Choosing **RandomForestRegressor**

After evaluating each model, **RandomForestRegressor** emerged as the best choice for predicting CLV due to its combination of accuracy, interpretability, and computational efficiency. The model’s capability to handle non-linearity, provide feature importance, and perform efficiently on large datasets made it an ideal fit.

- **Performance**: Random Forest achieved high accuracy with minimal overfitting, outperforming Linear Regression in capturing non-linear relationships and offering a faster alternative to Gradient Boosting.
- **Interpretability**: Feature importance outputs allowed us to pinpoint key drivers of CLV, supporting actionable insights for targeted retention and revenue strategies.
- **Efficiency**: Random Forest’s parallel processing enabled efficient handling of the data, providing quick, accurate predictions without the extensive tuning required by Gradient Boosting.

In conclusion, **RandomForestRegressor** was selected as the final model due to its ability to effectively capture complex relationships in the data, offer interpretability, and deliver robust, scalable performance for customer lifetime value prediction.

---
### Conclusion:
- The **RandomForestRegressor** model demonstrates strong predictive power for CLV with high R-squared and low error metrics on both training and test sets.
- Features such as **avg_checkout** and **login_count_last_30_days** are the most significant in predicting CLV, while **open_count_last_30_days** has minimal influence.
- High-risk customers, identified based on predicted CLV, represent an important segment for targeted retention strategies. SHAP analysis further clarifies the contributions of each feature to model predictions, offering actionable insights for enhancing customer engagement and maximizing lifetime value.

---
## Recommendations for Optimizing Customer Lifetime Value (CLV) Based on Predictive Model Insights

In predicting CLV, our analysis identified key features such as **avg_checkout** and **login_count_last_30_days** as strong indicators of customer lifetime value. The recommendations below are designed to optimize customer retention and revenue generation, especially for high-value customers, using insights from the CLV prediction model and feature importance analysis.

1. **Enhance Engagement for High-Value Customers to Increase CLV**:
   - **Personalized Checkout Incentives**: Target high-value customers who engage frequently (as indicated by `login_count_last_30_days`) with personalized discounts or loyalty points on their next purchase. Emphasize the importance of maintaining high engagement by converting frequent logins into purchases, thus boosting average checkout rates and extending CLV.
   - **Regular Purchase Reminders**: For customers with high engagement but declining purchase frequency, send reminders based on historical purchase patterns. By suggesting relevant products and offering checkout discounts, you can capitalize on their tendency to log in, nudging them towards additional purchases and increasing their average checkout.

2. **Focus on At-Risk Customers with High CLV Potential**:
   - **Reactivation Campaigns**: Identify customers with high `total_checkout` and declining `login_count_last_30_days` values. Tailor re-engagement efforts such as exclusive promotions or time-sensitive discounts to encourage these at-risk, high-value customers to return to the platform and maintain their CLV potential.
   - **Loyalty Rewards for Returning Customers**: Offer loyalty points or rewards for each new login or checkout for customers identified as at risk. This approach leverages the value already seen from these customers and incentivizes them to re-engage with the platform.

3. **Drive Higher CLV Through Engagement Rate Optimization**:
   - **Engagement-Based Reward Programs**: Create a points-based loyalty program that rewards customers based on their `engagement_rate` (login frequency relative to opens). Customers with high engagement rates could be incentivized with exclusive benefits, increasing their CLV by maintaining or increasing their engagement over time.
   - **Content Personalization Based on Engagement Patterns**: Tailor product recommendations, updates, and content to match customers' engagement behaviors. For instance, those with high login frequencies could receive more personalized product recommendations or event invites that align with their preferences, thereby sustaining engagement.

4. **Increase Average Checkouts Through Optimized Sales Campaigns**:
   - **Seasonal Promotions with Checkout Incentives**: Target customers with moderately high `avg_checkout` values with checkout incentives during peak periods, such as sales or holidays. By increasing their checkout frequency during these times, you can effectively raise their CLV while capitalizing on the seasonal uptick in engagement.
   - **Abandoned Cart Follow-Up**: Use the `avg_checkout` feature to identify customers who frequently view products but may not complete the purchase. Automated follow-ups with limited-time offers or personalized discounts can convert these visits into checkouts, improving the CLV potential.

5. **Utilize Predictive Insights to Proactively Prevent Churn**:
   - **Targeted Interventions for Low Open Counts**: Identify customers with low `open_count_last_30_days` and offer tailored incentives to improve this metric. Encourage them to explore the platform more frequently, as increased engagement may lead to higher checkout potential.
   - **Predictive Customer Segmentation**: Use the predictive model’s insights to classify customers into segments based on their potential CLV. High-potential segments could receive increased personalization efforts, whereas at-risk segments might benefit from targeted offers designed to reignite their interest in the platform.

6. **Implement Continuous Monitoring and Feedback Loops**:
   - **CLV Monitoring Dashboards**: Develop real-time dashboards that monitor CLV changes over time, broken down by customer segment and individual behavior. This tool would allow for proactive adjustments in retention strategies and faster responses to shifts in engagement patterns.
   - **Customer Feedback for High-Value Retention**: Regularly solicit feedback from high-value customers on what improvements they would like to see. By addressing their preferences and needs, you can keep them engaged and strengthen their loyalty, ultimately enhancing their lifetime value.

7. **Integrate SHAP Analysis for Ongoing Model Optimization**:
   - **Actionable Insights from SHAP**: The SHAP analysis shows how each feature impacts individual predictions, helping identify which behaviors most strongly influence CLV. By focusing on features with positive SHAP values, such as high `avg_checkout` rates, you can enhance retention strategies based on factors that reliably drive value.
   - **Refine and Expand Features**: Incorporate additional features based on SHAP insights, such as spending preferences or demographic data, to further refine the model. By expanding feature analysis, the model can continue to improve in predicting CLV accurately across diverse customer segments.

By following these recommendations, the business can effectively increase customer lifetime value, reduce churn rates for high-value segments, and drive sustained revenue growth by fostering long-term customer engagement.

---

## Step 7: Current Retention Strategy Evaluation

In this step, we evaluate the effectiveness of the current retention strategy by analyzing customer engagement metrics over time, specifically focusing on **opens** and **checkouts**. By examining how these metrics trend over time, we can assess whether recent retention efforts have successfully increased customer interactions and conversions.

### 1. Convert 'order_time' to DateTime Format
To facilitate time-based analysis, the `order_time` column is converted to a datetime format. This conversion allows us to analyze trends based on dates and perform rolling calculations for smoother, longer-term trends.

```python
# Convert 'order_time' to datetime for time-based analysis
merged_data['order_time'] = pd.to_datetime(merged_data['order_time'], errors='coerce')
```

### 2. Analyzing Engagement (Opens and Checkouts) Over Time
We group the data by `order_time` and calculate the **average number of opens** and **checkouts** for each date. This provides insights into the daily average engagement levels.

```python
# Analyzing engagement (opens and checkouts) over time
time_engagement = merged_data.groupby('order_time').agg({
    'open_count_last_30_days': 'mean',
    'checkout_count_last_30_days': 'mean'
}).reset_index()
```

### 3. Apply Rolling Averages
To smooth out short-term fluctuations and highlight longer-term trends, we apply a **60-day rolling average** to both the `open_count_last_30_days` and `checkout_count_last_30_days` columns. This step reveals underlying patterns that are less apparent on a daily basis.

```python
# Apply rolling averages
time_engagement['open_count_last_30_days_rolling'] = time_engagement['open_count_last_30_days'].rolling(window=60).mean()
time_engagement['checkout_count_last_30_days_rolling'] = time_engagement['checkout_count_last_30_days'].rolling(window=60).mean()
```

### 4. Resample Data to Weekly Intervals
To further reduce noise and capture broader trends, we resample the data to weekly intervals. This adjustment provides a clearer view of engagement trends over time, making it easier to evaluate the impact of retention strategies.

```python
# Resample data to weekly intervals to smooth trends
time_engagement.set_index('order_time', inplace=True)
time_engagement_resampled = time_engagement.resample('W').mean().reset_index()
```

### 5. Plotting Engagement Over Time Using Dual Y-Axes
We create a dual-axis plot to visualize the trends in both **opens** and **checkouts** over time. This visualization allows us to see how both metrics behave concurrently, helping identify correlations between opens and checkouts.

```python
# Plotting engagement over time using dual y-axes
fig, ax1 = plt.subplots(figsize=(10, 6))

# First axis for 'Average Opens'
color = 'tab:blue'
ax1.set_xlabel('Time')
ax1.set_ylabel('Average Opens', color=color)
ax1.plot(time_engagement_resampled['order_time'], time_engagement_resampled['open_count_last_30_days_rolling'], 
         label='Average Opens (Rolling Avg)', color=color, linestyle='--', linewidth=2)
ax1.tick_params(axis='y', labelcolor=color)
ax1.set_ylim(0, time_engagement_resampled['open_count_last_30_days'].max() + 5)

# Second axis for 'Average Checkouts'
ax2 = ax1.twinx()
color = 'tab:green'
ax2.set_ylabel('Average Checkouts', color=color)
ax2.fill_between(time_engagement_resampled['order_time'], 
                 time_engagement_resampled['checkout_count_last_30_days_rolling'], color=color, alpha=0.2)
ax2.tick_params(axis='y', labelcolor=color)
ax2.set_ylim(0, time_engagement_resampled['checkout_count_last_30_days'].max() + 50)

plt.xticks(rotation=45)
plt.title('Engagement Over Time (Opens vs Checkouts)')
plt.tight_layout()
plt.show()
```
<img width="988" alt="image" src="https://github.com/user-attachments/assets/99bdd407-2035-4789-85fe-9756c53280b1">

---

### Interpretation of Results:

- **Engagement Over Time Plot**:
   - The plot shows the rolling average of **opens** (dashed blue line) and **checkouts** (green shaded area) over time.
   - The left axis represents the **average number of opens** per customer in the last 30 days, while the right axis shows the **average number of checkouts**.
   - We observe steady engagement throughout most of the period, with a notable **spike in both opens and checkouts** toward the end of the observed time frame.
     - This increase could be attributed to recent retention strategies or promotions that have successfully re-engaged customers.
   - The chart helps visualize whether changes in the business's marketing efforts have impacted customer behavior in terms of opens (interactions) and checkouts (transactions).

---

### Business Insights:

- **Increase in Checkouts**: The noticeable spike in **checkouts** suggests that recent efforts to boost conversion rates (such as targeted promotions or personalized offers) may have been effective.
- **Steady Opens with Checkouts Increasing**: While **opens** have remained relatively stable, the sharp increase in **checkouts** implies that the business has successfully converted engaged customers into paying customers, particularly in the last quarter of the year.
- **Impact on Retention**: This analysis shows how engagement and transaction behaviors are linked. As checkouts increase, it suggests that customers are not only staying engaged but also making more purchases, a key factor in retention and long-term value.

---

## Recommendations for Enhancing Customer Retention Strategy

1. **Optimize High-Conversion Campaigns**:
   - **Leverage Targeted Promotions and Incentives**: The recent spike in checkouts suggests that campaigns offering exclusive discounts, time-limited offers, or loyalty rewards are driving conversions. Prioritize similar campaigns and refine them by targeting customers based on their engagement history, spending patterns, and checkout frequency.
   - **Segment-Based Customization**: Apply customer segmentation to tailor campaigns further. For example, high-engagement customers could be encouraged to increase spending through premium or loyalty offers, while at-risk segments may respond better to re-engagement incentives such as “win-back” discounts or free trials.

2. **Enhance Customer Engagement Beyond Checkouts**:
   - **In-App Notifications and Reminders**: To keep opens steady or growing, implement well-timed notifications that prompt customers to re-engage with the app. These can highlight new arrivals, personalized recommendations, or reminders of abandoned carts. Testing different messaging strategies can help refine which prompts lead to the highest interactions.
   - **Gamification and Loyalty Programs**: Consider introducing gamified elements like rewards for completing specific actions (e.g., opening the app a certain number of times or making consecutive checkouts). A well-structured loyalty program with exclusive benefits can also drive regular engagement and incentivize high-value behaviors.
   
3. **Introduce Proactive Retention Tactics for At-Risk Customers**:
   - **Identify and Preemptively Target Drop-Off Points**: Analyze customer journeys to pinpoint when opens and checkouts begin to decline. Customers nearing these drop-off points could be automatically enrolled in retention programs or receive reminders, exclusive deals, or engagement-driven content to re-engage them.
   - **Personalized Content and Recommendations**: Provide at-risk customers with tailored suggestions based on their previous activity. For example, if their checkout history shows interest in a specific category, offer discounts or personalized recommendations from that category to entice them back.

4. **Deepen Seasonal and Quarterly Analysis**:
   - **Seasonal Trend Analysis**: Trends may reveal specific periods when engagement or checkouts peak. Conduct seasonal analysis on opens and checkouts to identify these periods and preemptively plan high-impact campaigns around them, potentially including holiday promotions, end-of-season sales, or “back-to-school” events, if relevant.
   - **Quarterly Review of Retention Strategy Impact**: Break down customer behavior trends quarterly to evaluate the direct impact of retention initiatives. This allows for an agile approach where strategies are adjusted or intensified based on observed results in each quarter.

5. **Leverage Feedback Loops to Improve Retention Strategy**:
   - **Customer Feedback on Retention Campaigns**: Encourage feedback on recent promotions, app features, and customer service experiences. Use this feedback to identify areas of improvement in the retention strategy and to develop features that directly address customer preferences.
   - **Iterative Campaign Testing**: Regularly test variations of retention campaigns (A/B testing) to learn which approaches yield the best responses in terms of opens and checkouts. Prioritize refining the strategies that perform well and replace underperforming campaigns with new ideas based on customer feedback and behavior analysis.

6. **Invest in Data-Driven Personalization and Analytics**:
   - **Real-Time Behavioral Analytics**: Implement real-time monitoring to track changes in customer engagement and purchase behavior. This allows for immediate action on shifts, such as drops in opens or checkouts, by launching real-time alerts or retention messages.
   - **Refine Customer Segmentation Models**: Update segmentation models regularly to reflect changing behavior patterns. Using engagement trends and customer lifetime value (CLV) insights, group customers by their propensity to churn or their predicted lifetime value to improve the targeting and effectiveness of retention strategies.

7. **Measure the Return on Investment (ROI) for Retention Efforts**:
   - **Calculate CLV Against Acquisition and Retention Costs**: By evaluating the cost of retention campaigns versus the increase in customer lifetime value (CLV), the business can assess the financial effectiveness of each retention strategy. This allows for more resource allocation toward high-ROI campaigns.
   - **Regularly Review and Report Performance Metrics**: Continuously track KPIs like monthly active users, retention rates, conversion rates, and average checkout values. Reviewing these metrics helps to quantify the effectiveness of each retention initiative and provides insights for data-driven adjustments.

8. **Future-Proof the Retention Strategy with Continuous Optimization**:
   - **Monitor Engagement Changes in Real-Time**: Use real-time tracking to immediately spot changes in opens or checkouts and adapt the retention approach accordingly. Real-time monitoring also helps assess the direct impact of retention tactics, allowing for faster strategy refinement.
   - **Benchmark Against Industry Standards**: Compare engagement and retention metrics to industry standards to understand how the business is performing relative to competitors. This can highlight opportunities for improvement or areas where the strategy is excelling.

By implementing these recommendations, the business can create a more targeted, data-driven retention strategy that continually adapts to customer behavior patterns and maximizes engagement, conversion, and long-term customer loyalty.

---

## Step 8: Engagement of High-Value At-Risk Customers Over Time

In this step, we focus on tracking the engagement trends of **high-value at-risk customers**. These customers are crucial for the business because they represent significant revenue potential but are at risk of churn due to inactivity. Identifying and re-engaging this segment is key for any retention strategy.

### 1. Identifying High-Value At-Risk Customers:
   - **High-value customers** are those who have made more purchases than the **average customer** (i.e., their `total_checkout` exceeds the mean `total_checkout`).
   - These customers are marked as **at risk** if they haven't logged in or checked out in the last 60 days, as captured in the `at_risk` feature.
   - Combining these two criteria, we filter for customers who are both valuable and at risk of leaving the platform.

```python
high_value_risk_customers = customer[(customer['total_checkout'] > customer['total_checkout'].mean()) & (customer['at_risk'] == True)]
```

### 2. Aggregating Opens and Checkouts Over Time:
   - After identifying the high-value at-risk customers, we filter the engagement data to focus only on their **opens** and **checkouts** over time. This allows us to track their interaction levels with the platform.
   - We then calculate the **mean** number of opens and checkouts for this customer segment at each time point.

```python
time_engagement_at_risk = merged_data[merged_data['customer_id'].isin(high_value_risk_customers['customer_id'])]

# Aggregate opens and checkouts over time for high-value at-risk customers
time_engagement_risk = time_engagement_at_risk.groupby('order_time').agg({
    'open_count_last_30_days': 'mean',
    'checkout_count_last_30_days': 'mean'
}).reset_index()
```

### 3. Rolling Averages to Smooth Data:
   - To reduce noise and highlight trends, we apply a **60-day rolling average** to both the opens and checkouts data.
   - This provides insight into the long-term engagement patterns of these high-value at-risk customers, smoothing out daily or weekly fluctuations.

```python
# Apply rolling averages
time_engagement_risk['open_count_last_30_days_rolling'] = time_engagement_risk['open_count_last_30_days'].rolling(window=60).mean()
time_engagement_risk['checkout_count_last_30_days_rolling'] = time_engagement_risk['checkout_count_last_30_days'].rolling(window=60).mean()
```

### 4. Visualizing Engagement Trends with Dual Y-Axis Plot:
   - A dual-axis plot is created:
     - The **left y-axis** (in red) shows the **average number of opens** over time for high-value at-risk customers, plotted with a dashed line.
     - The **right y-axis** (in orange) shows the **average number of checkouts**, visualized as a shaded area.
   - This plot allows us to compare the trends of both metrics, revealing whether these valuable customers are continuing to engage or if their behavior indicates a risk of churn.

```python
# Plotting engagement over time using dual y-axes
fig, ax1 = plt.subplots(figsize=(10, 6))

# First axis for 'Average Opens' for high-value at-risk customers
color = 'tab:red'
ax1.set_xlabel('Time')
ax1.set_ylabel('Average Opens', color=color)
ax1.plot(time_engagement_risk['order_time'], time_engagement_risk['open_count_last_30_days_rolling'], 
         label='High-Value At-Risk Opens (Rolling Avg)', color=color, linestyle='--', linewidth=2)
ax1.tick_params(axis='y', labelcolor=color)
ax1.set_ylim(0, time_engagement_risk['open_count_last_30_days'].max() + 5)

# Second axis for 'Average Checkouts' for high-value at-risk customers
ax2 = ax1.twinx()
color = 'tab:orange'
ax2.set_ylabel('Average Checkouts', color=color)
ax2.fill_between(time_engagement_risk['order_time'], 
                 time_engagement_risk['checkout_count_last_30_days_rolling'], color=color, alpha=0.2)
ax2.tick_params(axis='y', labelcolor=color)
ax2.set_ylim(0, time_engagement_risk['checkout_count_last_30_days'].max() + 50)

plt.xticks(rotation=45)
plt.title('Engagement Over Time (High-Value At-Risk Customers)')
plt.tight_layout()
plt.show()
```
<img width="987" alt="image" src="https://github.com/user-attachments/assets/97e70801-9afd-47f5-9789-da92d30c53f5">

---

### Interpretation of Results:

- **Engagement Over Time Plot**:
   - The chart illustrates the engagement of high-value at-risk customers over time, with **opens** represented by a dashed red line and **checkouts** by an orange shaded area.
   - We observe relatively **consistent opens** (around 2-3 opens) throughout most of the period, indicating that these customers are still somewhat engaged with the platform.
   - However, the **checkout activity** (orange shaded area) shows signs of **decreasing over time**, with a more noticeable dip around the middle of the year.
     - This suggests that while customers are interacting with the platform (through opens), they are not converting these interactions into purchases, which is a warning sign for potential churn.
   - Toward the end of the time period, both opens and checkouts show a slight **upward trend**, potentially indicating some success in recent re-engagement efforts, though further monitoring is required.

---

### Business Insights:

- **Drop in Conversions**: The declining number of checkouts among high-value customers, even as opens remain stable, suggests that **conversion** rather than engagement might be the core issue. These customers may need stronger incentives or more personalized offers to drive purchases.
- **Potential Re-Engagement**: The slight increase in opens and checkouts toward the end of the time frame is promising, possibly reflecting the impact of recent retention campaigns. Continued efforts to re-engage these customers through targeted promotions could help further increase conversion rates.
- **Focus on High-Value At-Risk Segment**: This analysis highlights the importance of focusing retention efforts on this critical segment, as they represent both a significant revenue source and a higher risk of churn.

---

## Recommendations for Improving Engagement of High-Value At-Risk Customers:

1. **Strengthen Conversion-Focused Incentives**:
   - **Exclusive Promotions**: Design time-limited offers, personalized discounts, or exclusive product previews specifically for high-value at-risk customers. Leveraging their past purchase history can further tailor these promotions, enhancing the likelihood of conversion.
   - **Abandoned Cart Reminders**: Implement automated notifications that remind these customers of items left in their cart, potentially combined with a small discount to incentivize completion of the checkout process.

2. **Personalize Re-Engagement Campaigns**:
   - **Customized Messaging**: Use engagement history to create messaging that resonates with the customer’s interests or previous purchases, rather than generic re-engagement campaigns. For instance, customers who previously bought tech products might receive updates on new tech items or related accessories.
   - **Interactive Features**: Introduce interactive content, such as surveys, wishlists, or quizzes, that allows customers to engage with products. This tactic can help re-establish their connection with the brand and remind them of their interest in specific products.

3. **Implement Targeted Loyalty Programs for Retention**:
   - **Tier-Based Rewards**: Launch a loyalty program where high-value customers receive points for actions like checkouts, referrals, or even app opens. They could advance to higher tiers with more exclusive benefits, encouraging them to remain active and make purchases.
   - **Reactivation Rewards**: Offer unique perks (such as extra points or exclusive offers) for high-value at-risk customers who re-engage within a defined period. These rewards can be linked to checkouts to directly drive conversions.

4. **Introduce New Features or Content to Boost Engagement**:
   - **Content-Driven Engagement**: Add new features, such as user reviews, product ratings, or interactive product demos, that keep customers engaged and offer value beyond transactions. High-value customers, in particular, may appreciate these added interactions as part of their experience.
   - **Personalized Product Recommendations**: Integrate AI-based recommendations that suggest new arrivals, complementary products, or top-rated items based on their past purchases. This can increase opens and drive conversion through relevant and timely suggestions.

5. **Track and Refine Engagement Strategies Continuously**:
   - **Real-Time Feedback Collection**: Regularly gather feedback from high-value customers on re-engagement offers and their satisfaction with the platform. Use this feedback to refine retention efforts and address potential barriers to checkout completion.
   - **A/B Testing of Retention Strategies**: Test variations in engagement approaches, such as personalized vs. non-personalized offers, and analyze which types of interactions resonate most with the high-value at-risk segment. Prioritize scaling successful tactics and phase out less effective strategies.

6. **Utilize Predictive Analytics for Proactive Retention**:
   - **Predictive Targeting**: Leverage predictive models to identify high-value customers with declining engagement and preemptively target them with incentives or personalized offers before they become at risk. This approach prevents churn rather than merely responding to it.
   - **Behavior-Based Segmentation**: Regularly update segmentation based on engagement patterns, purchase frequency, and checkout values. Group high-value at-risk customers into narrower segments to tailor retention campaigns even more effectively, maximizing each customer’s value.

By following these recommendations, the business can improve the engagement and retention of high-value at-risk customers, ensuring that they continue to contribute to revenue while building a stronger, long-term relationship with this valuable segment.

---
<a name="how-can-we-improve-customer-retention-and-lifetime-value"></a>
# Addressing the Question: How Can We Improve Customer Retention and Lifetime Value?

The model focuses on two primary aspects to address customer retention and lifetime value (CLV):


#### 1. Calculating Customer Churn Rates and Identifying At-Risk Customers
- The model identifies **at-risk customers** by analyzing inactivity, using engagement metrics such as login counts and checkout activity over the last 30 days. 
- Customers who have been inactive for over 60 days are flagged as at-risk of churn, giving a clear understanding of who is likely to leave the platform.
- The **XGBoost Classifier** enhances the ability to predict churn by learning patterns from customer behavior:
  - Features such as login, checkout, and open counts are used to predict whether a customer is likely to churn or remain engaged.
  - **SHAP analysis** explains which features are most important in predicting customer churn, making the model interpretable and actionable.
  - By identifying **key drivers** of churn (such as lower login and checkout counts), businesses can focus retention strategies on improving customer engagement in these areas.
  
- The **cluster analysis** segments customers based on their engagement patterns, allowing for a more targeted approach to retention. Each cluster has unique engagement characteristics that can be addressed through personalized retention strategies.



#### 2. Analyzing the Effectiveness of Current Retention Strategies
- The model evaluates **customer lifetime value (CLV)** using total checkout counts as a proxy. High CLV customers are essential for long-term profitability, and this model predicts which customers are likely to generate high lifetime value.
- **Feature importance analysis** from the CLV prediction model highlights which factors drive CLV, showing that factors such as checkout frequency are most impactful. This informs which behaviors should be incentivized or supported to improve retention.
  
- The model identifies **high-value, at-risk customers**—those who are valuable to the business but are showing signs of disengagement or churn risk. These customers are critical targets for retention strategies.
  
- **Time-based engagement analysis** tracks changes in customer behavior (such as opens and checkouts) over time. This allows businesses to assess the effectiveness of retention strategies by visualizing trends in engagement and identifying where interventions may be needed.
  
- Applying **SHAP analysis** to the CLV prediction provides insight into the factors that most influence lifetime value, allowing for tailored retention strategies to focus on maximizing key areas.

---

### How Does the Model Help Improve Retention and Customer Lifetime Value (CLV)?

#### 1. Personalized Retention Strategies
- The model segments customers based on their engagement behavior and lifetime value, enabling businesses to tailor retention efforts:
  - **For at-risk customers** who show signs of inactivity (e.g., low login or checkout counts), the business can implement targeted campaigns such as:
    - **Personalized offers**: Send exclusive discounts, reminders, or incentives to encourage engagement and bring them back to the platform.
    - **Engagement triggers**: Automate follow-up emails or push notifications based on inactivity thresholds detected by the model, increasing chances of re-engagement.
  - **For high-value customers** (those who have made many purchases but are at risk of churn), loyalty programs, exclusive perks, or premium support can ensure that these customers remain loyal. These strategies focus on building long-term relationships with profitable customers.

- By personalizing strategies for each customer segment, businesses can use their resources more effectively, reducing churn and increasing customer lifetime value (CLV) across different customer groups.


#### 2. Focus on High-Value At-Risk Customers
- The model flags **high-value at-risk customers** who generate significant revenue but show signs of disengagement. Losing these customers would represent a major revenue loss, making them a high-priority segment for retention efforts:
  - **Retention campaigns for high-value customers**: These customers can be offered tailored retention efforts, such as early access to new features, premium customer service, or loyalty rewards, to incentivize them to stay engaged.
  - **Revenue impact awareness**: The model helps quantify how much revenue might be lost if these customers churn, giving the business a clear picture of the urgency of retaining them.
  
- Focusing on **high-value** but **at-risk** customers ensures that the business prevents churn while protecting its most profitable customer base. This minimizes revenue leakage and maximizes customer lifetime value (CLV).


#### 3. Optimizing Engagement
- The model reveals key behaviors—such as the frequency of checkouts, logins, and opens—that are linked to both retention and churn:
  - **Behavior insights**: The model's analysis provides actionable insights. For example, customers with fewer checkouts in the last 30 days are more likely to churn. This insight can prompt the business to:
    - Implement strategies to increase checkout frequency, such as flash sales, free shipping offers, or limited-time discounts.
    - Use engagement triggers like automated reminders for abandoned carts, email campaigns, or app notifications.
    
- **Tracking engagement trends** over time allows the business to evaluate the success of ongoing retention campaigns. If engagement metrics (like logins or checkouts) improve after a campaign, the business can measure the effectiveness and adjust strategies accordingly.
  
- **Ongoing improvement**: The insights gained from the model enable continuous optimization of retention strategies. By identifying the most critical engagement behaviors for retention, the business can refine its engagement and marketing strategies to continually reduce churn and boost long-term customer loyalty.
  
- **Proactive intervention**: The model allows the business to proactively intervene before customers reach a critical stage of disengagement, reducing churn rates and increasing CLV.

---

### Summary
The model equips the business with a **data-driven approach** to improving customer retention and lifetime value. It identifies key engagement patterns, predicts at-risk customers, and highlights high-value customers who need prioritized retention efforts. By acting on these insights, the business can reduce churn, maximize revenue, and foster long-term customer loyalty.

---
<a name="how-do-we-meet-the-business-and-ml-objectives"></a>
# Meeting the Business and ML Objectives

## Business Objective: Reduce customer churn rate by 15% within the next 6 months.

1. **Proactive Identification of At-Risk Customers**: 
    - The model is highly effective at identifying **at-risk customers**, leveraging key engagement metrics such as login counts, checkout activity, and open counts. With a **recall of 95%**, it ensures that the majority of at-risk customers are flagged early, allowing the business to take timely action. 
    - By focusing on **inactivity patterns** (e.g., low login or checkout counts), the model identifies customers showing signs of disengagement. Early identification allows the business to intervene with retention strategies before customers fully churn, potentially reducing customer loss by a substantial margin. 
    - Moreover, the model's **predicted churn rate of 66.57%** provides the business with a comprehensive view of the potential churn risk. This forecast enables the business to reduce churn from the current **51.15%** to a target of **36.15%**, going beyond typical industry standards by proactively addressing churn.

2. **Targeted Retention Strategies for Different Customer Segments**:
    - The model segments customers based on engagement patterns and **Customer Lifetime Value (CLV)**, allowing for tailored retention strategies. For example:
        - **High-Value At-Risk Customers**: These are profitable customers who are showing signs of disengagement. The model helps prioritize these high-value customers for **personalized retention efforts**, such as exclusive offers, loyalty rewards, or premium support, ensuring that high-revenue customers are retained.
        - **Low-Engagement Customers**: Customers with minimal engagement are flagged as high-risk, and the model's insights can trigger **targeted re-engagement campaigns**, such as incentives, reminders, or personalized marketing.
    - Personalized retention strategies help the business increase engagement and meet the 15% churn reduction target. The **76% precision rate** ensures that most of the customers flagged as at-risk are genuinely at risk, enabling **optimized resource allocation** where efforts are most impactful.

3. **Data-Driven Marketing and Retention Campaigns**:
    - The model’s predictions, coupled with **SHAP analysis**, provide actionable insights into customer behavior, such as low checkout frequency or low logins, which contribute to churn. These insights allow marketing teams to design data-driven, targeted campaigns to **improve customer engagement** and reduce churn.
    - For instance, the business can implement **flash sales**, **discount campaigns**, or send **re-engagement emails** to customers who exhibit early signs of disengagement. These campaigns are backed by precise data from the model, ensuring that they target the right customers.
    - The model's continuous monitoring capabilities enable **ongoing intervention**, giving the business multiple opportunities to engage customers before they churn, further contributing to the **churn reduction target**.

4. **Monitoring Engagement Trends Over Time**:
    - By analyzing **engagement trends** over time, the model allows the business to track the success of its retention strategies. If engagement levels, such as logins or checkouts, increase after retention campaigns, this can serve as an indicator of a successful intervention.
    - This real-time monitoring allows the business to **adapt its strategies as needed** to maintain progress toward the 15% churn reduction goal. With continuous feedback from the model, retention efforts can be refined for even better results.

5. **Optimizing Resource Allocation**:
    - The model ensures efficient resource allocation by identifying both **at-risk** and **high-value** customers. This means the business can focus its retention efforts on the most profitable customers, ensuring a high **return on investment (ROI)** for retention campaigns.
    - Rather than expending resources on all customers, the model guides the business toward investing in customers who will deliver the highest long-term value, making it a **cost-effective solution** that meets and surpasses industry expectations for customer retention efforts.

6. **Increasing Customer Lifetime Value (CLV)**:
    - By retaining **high-value customers**, the model not only meets the objective of reducing churn but also increases **Customer Lifetime Value (CLV)**, contributing to long-term business growth. High-CLV customers are key to profitability, and retaining these customers boosts revenue over the long term.
    - Through insights provided by the model’s **Random Forest CLV prediction**, the business gains a deep understanding of the behaviors that drive CLV, allowing for targeted efforts to nurture these behaviors and sustain customer loyalty.
    - By enhancing both churn reduction and CLV, this model goes beyond traditional churn prediction models, positioning the business to achieve **superior customer retention and long-term profitability**.

---

## ML Objective: Develop a machine learning model to accurately predict customers at risk of churn and provide actionable insights for retention strategies.

1. **High Performance in Prediction**:
    - The model achieves **81% accuracy**, exceeding the industry benchmark for e-commerce churn prediction models, which typically range from **70% to 80%**. This high level of accuracy means that the model reliably identifies customers at risk of churning, positioning it above many existing churn prediction solutions in the market.
    - Additionally, **recall of 95%** is critical in churn prediction models, especially for e-commerce. In churn prediction, **recall** is often more important than precision because the primary goal is to capture as many at-risk customers as possible. Missing at-risk customers can result in significant revenue loss. This **high recall rate** ensures that most customers at risk of churning are identified, allowing the business to take timely action to retain them.
    - The model also balances capturing at-risk customers with minimizing false positives, as seen with a **76% precision rate**. This ensures that the business can make **data-driven decisions** while not wasting resources on customers who are not likely to churn.

2. **Why XGBoost is Superior**:
    - The model is built using **XGBoost**, an advanced machine learning algorithm known for its ability to handle complex patterns and large datasets. XGBoost is widely regarded as one of the best algorithms for classification problems like churn prediction because of its ability to:
      - **Handle feature interactions** effectively: In churn prediction, customer behavior patterns are often complex, and XGBoost can capture these intricate relationships between features like login counts, checkouts, and customer value.
      - **Deal with class imbalance**: In e-commerce churn prediction, there is often a class imbalance, where the majority of customers do not churn. XGBoost can effectively handle this imbalance through techniques like class weighting and learning rate adjustments, giving it an edge over traditional models.
      - **Outperform traditional models**: Compared to standard industry models like logistic regression, decision trees, or even random forests, XGBoost is generally more robust and provides higher accuracy and better recall. While logistic regression is simpler and interpretable, it might miss non-linear patterns, and decision trees can overfit. XGBoost’s use of **gradient boosting** addresses these limitations, making it a better choice for **high-stakes churn prediction** in competitive markets like e-commerce.

3. **SHAP Analysis for Interpretability**:
    - **SHAP analysis** offers deep interpretability for the model’s predictions, giving the business visibility into which features (e.g., login counts, checkout activity) are driving customer churn. This makes the model more than just a black box—businesses can trust its predictions and take **targeted, informed actions** to reduce churn.
    - Many models provide limited interpretability, but with SHAP analysis, this model goes beyond typical churn prediction tools by offering insights that support **strategic decision-making**.

4. **Feature Importance and Customer Segmentation**:
    - The model’s use of **feature importance analysis** and **customer clustering** enables the business to not only predict churn but also segment customers based on engagement and value, offering even more actionable insights.
    - This segmentation allows the business to **personalize retention strategies** by group, optimizing retention efforts for maximum impact. Traditional churn models often lack these advanced insights, but this model provides a **holistic view** of customer engagement and retention.

---
## Success Metrics and Achievements

1. **Accuracy**:
    - The model's **81% accuracy** not only exceeds the **70-80%** industry benchmark for e-commerce churn models but also surpasses the initial objective of achieving over 80% accuracy. This indicates that the model is more reliable than standard solutions in predicting at-risk customers and has exceeded the expectations set for this project.

2. **Precision**:
    - With **76% precision**, the model goes beyond the initial objective of 70% precision. This ensures that a significant portion of customers flagged as at-risk are genuinely at risk, minimizing wasted resources on non-churners and ensuring effective, focused retention efforts. The model’s precision rate exceeds the set target, providing even greater efficiency in resource allocation.

3. **Recall**:
    - The **95% recall** rate not only meets but exceeds both the industry standards and the project’s initial target of 75%. By capturing nearly all at-risk customers, the model ensures that the business can intervene early, which is crucial in an industry where customer retention is directly linked to profitability. This high recall enables the business to **exceed** its churn reduction goals set at the beginning of the project.

4. **Churn Rate Reduction**:
    - The model is designed to achieve a **15% reduction** in churn within 6 months, and based on its high performance metrics, it has the potential to **exceed this target**. Continuous monitoring, combined with precise interventions driven by the model's insights, provides the business with the tools to surpass this reduction goal. This exceeds the capabilities of many traditional churn models, making it a **strong competitive advantage** in the e-commerce sector, positioning the business for even greater success in improving customer retention.

---

## Conclusion: Achieving and Exceeding the 15% Churn Reduction Target

This model not only meets but **exceeds the industry standards** for customer churn prediction. With **81% accuracy, 76% precision, and 95% recall**, it provides a robust and reliable framework for identifying at-risk customers early, allowing for **targeted, effective interventions** that reduce churn and increase **customer lifetime value (CLV)**. 

By continuously monitoring customer engagement trends and offering **real-time insights** into customer behavior, the business is well-positioned to meet and **surpass** the **15% churn reduction target within 6 months**. Through personalized retention strategies and optimized resource allocation, the model provides the tools needed to ensure **sustained long-term profitability and growth**.

---

<a name="what-are-the-recommendations-for-further-action"></a>
# Recommendations for Further Action

## Business Strategy Recommendations

### 1. **Prioritize Retention Efforts for High-Value At-Risk Customers**
- **Rationale**: High-value customers contribute the most to the business's revenue, so retaining them should be the top priority. The model has effectively identified these at-risk customers, allowing for targeted intervention.
- **Action**: Implement **personalized retention campaigns** for this group, such as loyalty programs, exclusive offers, and enhanced customer support, to increase their engagement and prevent churn. Studies have shown that retaining high-value customers costs significantly less than acquiring new ones, and personalized strategies increase customer satisfaction, leading to long-term loyalty and advocacy.
- **Evidence**: The model's precision of **76%** ensures that the customers flagged as high-risk are likely to churn, making this a high-impact intervention. Additionally, **SHAP analysis** shows that engagement factors like checkout and login counts directly influence churn risk, providing a clear path for engagement-focused strategies.
- **Priority**: High – Since high-value customers represent a significant portion of revenue, prioritizing them for retention efforts will deliver the most immediate financial benefits, reducing revenue loss while maximizing customer lifetime value (CLV).


### 2. **Enhance Engagement with Low-Engagement Customers**
- **Rationale**: While some customers may not be high-value currently, increasing their engagement can turn them into more loyal, profitable customers.
- **Action**: Develop **re-engagement campaigns** targeting low-engagement customers by offering incentives such as **flash sales**, **discounts**, and **reminders** to encourage more frequent logins and purchases. Research shows that re-engagement campaigns are more effective than generalized promotions because they focus on customer behavior. Personalizing these incentives can lead to a higher return on marketing investments and customer lifetime value growth.
- **Evidence**: The model identifies inactivity (low checkout and login counts) as a strong predictor of churn, as seen in the **SHAP analysis**. By focusing on these metrics, the business can address the core behaviors leading to churn.
- **Priority**: Medium – Targeting low-engagement customers can gradually increase loyalty and purchase frequency, making this a valuable long-term strategy for growing the customer base and boosting revenue.


### 3. **Implement Continuous Monitoring and Intervention**
- **Rationale**: Customer behavior and engagement can change rapidly, so a static retention approach may not be effective in the long run.
- **Action**: Use the model to **continuously monitor customer engagement** trends (e.g., weekly or monthly) and automatically trigger retention actions when signs of disengagement are detected (e.g., inactivity for more than 30 days). Continuous monitoring enables real-time insights, which ensure agility in business strategy and allow the company to respond to customer needs dynamically, further reducing churn and improving customer satisfaction.
- **Evidence**: The model’s ability to predict churn with **95% recall** ensures timely identification of at-risk customers, allowing the business to intervene before churn occurs. By maintaining this continuous monitoring, the business can stay proactive and reduce churn before it spikes.
- **Priority**: High – Continuous monitoring provides early warning signals and reduces churn risks, allowing the business to maintain consistent engagement with customers, thus extending their lifetime value.


### 4. **Resource Optimization Based on Customer Segmentation**
- **Rationale**: Resource allocation can make or break the success of retention strategies. Focusing efforts on the most critical segments ensures the best return on investment.
- **Action**: Allocate marketing and support resources based on customer **segmentation** provided by the model. For example, focus the majority of retention resources on **high-value** customers while implementing automated, low-cost retention strategies (e.g., email reminders) for low-engagement or less profitable customers. Industry research shows that customer segmentation and personalized resource allocation result in a 20-30% increase in marketing efficiency and a higher retention rate.
- **Evidence**: The **cluster analysis** provided by the model gives insight into customer behavior patterns, helping the business focus its efforts more strategically on segments most likely to churn or become more valuable over time.
- **Priority**: High – This ensures that the business allocates resources efficiently and focuses on retaining customers who will generate the highest return on investment.


### 5. **Track and Refine Retention Strategies Based on Data**
- **Rationale**: Retention strategies should evolve based on how well they perform. Using data to assess the effectiveness of retention efforts will help improve outcomes over time.
- **Action**: Regularly review **engagement trends** and adjust retention strategies based on the effectiveness of interventions. If engagement does not increase after a campaign, refine the offers or try different tactics. Continuous refinement based on performance data ensures that campaigns remain relevant and cost-effective. A data-driven approach enables the business to react quickly to market changes, leading to more sustainable growth.
- **Evidence**: The model’s **engagement trend analysis** provides real-time insights into how customer behavior changes over time, allowing the business to track the success of its campaigns and make data-driven adjustments.
- **Priority**: Medium – Regularly refining retention strategies ensures they remain effective over time, leading to continuous improvement in customer retention and reduced churn.

---

## Machine Learning Model Recommendations

### 1. **Implement Ensemble Learning Techniques**
- **Rationale**: While XGBoost is an advanced and robust technique for churn prediction, experimenting with ensemble models can further boost the model's performance.
- **Action**: Combine multiple models such as **Random Forest**, **XGBoost**, and **Logistic Regression** using ensemble methods like **stacking** to improve overall accuracy and recall. Research has shown that ensemble methods outperform individual models in 80% of cases, making this a clear next step for improving model robustness and ensuring reliable predictions in dynamic e-commerce environments. This approach can help reduce the risk of overfitting while capturing a broader range of customer behaviors, ultimately boosting model performance.
- **Priority**: High – Ensemble models are known for improving prediction accuracy and generalizability, making this a high-priority recommendation to achieve even better performance in future iterations.


### 2. **Optimize Hyperparameters Using Bayesian Optimization**
- **Rationale**: Although the current model uses **RandomizedSearchCV** for hyperparameter tuning, switching to **Bayesian Optimization** can yield more precise tuning results while reducing the computational cost.
- **Action**: Implement **Bayesian Optimization** for hyperparameter tuning to refine parameters such as learning rate, number of estimators, and max depth. Bayesian Optimization has been shown to outperform grid and random search in finding optimal hyperparameters faster and more efficiently, especially in complex models like XGBoost.
- **Priority**: Medium – While the current hyperparameters provide solid performance, switching to Bayesian Optimization can lead to incremental performance gains.


### 3. **Address Class Imbalance with Advanced Techniques**
- **Rationale**: Class imbalance, where the majority of customers are not at risk of churn, can bias the model’s predictions.
- **Action**: Implement advanced imbalance handling techniques such as **Synthetic Minority Over-sampling Technique (SMOTE)** combined with **Tomek Links** or **ADASYN** to ensure that the model does not overfit to the majority class. Addressing class imbalance through these advanced techniques has been shown to increase recall by up to 20%, significantly improving the model’s ability to detect at-risk customers and reducing false negatives.
- **Priority**: Medium – Handling class imbalance more effectively can further improve the model's predictive power, particularly for identifying at-risk customers.


### 4. **Incorporate Additional Features for Enhanced Prediction**
- **Rationale**: Currently, the model uses key engagement metrics such as login counts, checkouts, and opens. However, incorporating additional behavioral and demographic features can increase the model’s ability to predict churn.
- **Action**: Add features such as **customer demographics** (e.g., age, location), **purchase history**, and **customer feedback** to the model. Studies show that incorporating customer demographics and behavioral data improves model performance by up to 15%, providing a more accurate prediction of customer behavior and making the retention strategy more effective.
- **Priority**: Medium – Although the model performs well with current features, adding more data can help the business capture deeper insights, particularly for specific customer segments.


### 5. **Explore Time-Series Modeling for Dynamic Churn Prediction**
- **Rationale**: Churn is often a time-sensitive issue, where customer behavior changes over time. Incorporating time-series analysis can enhance the model’s ability to predict churn based on recent trends in customer activity.
- **Action**: Use **time-series models** like **ARIMA** or **LSTM (Long Short-Term Memory)** networks to capture the temporal patterns in customer engagement. Time-series modeling can improve recall and predictive accuracy for time-dependent behaviors, such as customer engagement trends.
- **Priority**: Medium – This recommendation is important for improving the model’s predictive capabilities over time but may require significant computational resources.


### 6. **Deploy A/B Testing for Model-Driven Campaigns**
- **Rationale**: The model’s predictions provide actionable insights, but to evaluate the true effectiveness of retention strategies, A/B testing is necessary.
- **Action**: Implement **A/B testing** to compare the performance of model-driven campaigns versus non-targeted campaigns. A/B testing has been shown to improve campaign performance by up to 30%, ensuring that the model’s insights are translating into tangible business outcomes.
- **Priority**: High – A/B testing provides direct evidence of the model’s effectiveness and ensures that retention strategies are continuously improving.

---

## Conclusion: Prioritizing Business Growth and Model Excellence

By implementing these business and machine learning recommendations, the company can further optimize its retention strategies, improve customer lifetime value, and sustain long-term growth. The business can quickly act on the model’s insights through personalized retention campaigns and continuous monitoring, while the machine learning team can refine the model using advanced techniques like ensemble learning, Bayesian Optimization, and time-series analysis to ensure it stays ahead of industry standards. These recommendations are backed by strong evidence and rationale, making them high-impact interventions for future success.

---

<a name="what-are-the-pathways-for-further-research-and-model-enhancement"></a>
# Future Work (Pathways for Further Research and Model Enhancement)

## 1. Enhanced Feature Engineering  
   ### Rationale:
   Feature engineering is essential for creating meaningful representations of customer behaviors, which in turn can improve model accuracy. By enhancing our feature set, we can capture more complex patterns in customer behavior, enabling the model to better predict customer lifetime value (CLV) and churn.

   ### Proposed Enhancements:
   - **Behavioral Metrics**: Introducing advanced behavioral features such as average session duration, purchase time-of-day distribution, and preferred product categories can provide deeper insights into customer habits. For example, a customer’s tendency to purchase items during promotional periods or specific times of day may correlate with churn or CLV.
   - **Temporal Patterns**: Implementing rolling averages, exponential moving averages, or trend indicators can help capture short- and long-term changes in customer activity. This approach allows the model to better understand how engagement changes over time, which is valuable in dynamic e-commerce environments.
   - **Sentiment Analysis on Reviews**: If customer reviews are available, performing sentiment analysis on these text data points can yield additional insights into satisfaction or dissatisfaction. Sentiment scores or keyword analysis could help identify customers likely to churn due to poor experiences.

   ### Impact on the Current Solution:
   These feature engineering enhancements can enable a more refined prediction model by providing a richer set of data, potentially improving accuracy and allowing for more targeted interventions.

## 2. Modeling Approaches and Algorithms  
   ### Rationale:
   Different modeling techniques capture various aspects of data patterns. Exploring alternative or complementary algorithms can enhance the model’s robustness, especially in complex datasets where certain algorithms excel over others.

   ### Proposed Enhancements:
   - **Deep Learning Models**: Testing neural networks, especially recurrent networks like LSTMs or GRUs, can be beneficial for sequential data such as customer transactions over time. Deep learning models can potentially identify nuanced patterns that traditional models might overlook.
   - **Ensemble Models**: Combining multiple algorithms through ensemble methods (e.g., stacking XGBoost with Random Forest and neural networks) can lead to a more robust solution by leveraging the strengths of different models.
   - **Sequential Modeling**: Leveraging time-series forecasting models (like ARIMA) or sequence-based learning (such as Transformer models) can provide insights into how customer behaviors evolve, which can be valuable for predicting both short-term churn risk and long-term CLV.

   ### Impact on the Current Solution:
   Expanding the modeling toolkit allows for a more comprehensive comparison of approaches, ensuring the most effective model for churn prediction and CLV. This could improve performance metrics and potentially reveal hidden patterns in the data.

## 3. Real-Time Data Integration  
   ### Rationale:
   Real-time data allows for timely, context-aware predictions and interventions, which are especially valuable in scenarios where customer engagement can quickly change.

   ### Proposed Enhancements:
   - **Stream Processing**: Incorporating stream processing frameworks like Apache Kafka and Spark Streaming could allow real-time data ingestion and model updates. This would enable immediate action on recent behaviors (e.g., disengagement or frequent logins), improving retention efforts.
   - **Dynamic Model Retraining**: As new data comes in, dynamic retraining or incremental learning approaches could be applied. This ensures that the model remains accurate and adapts to evolving customer behavior patterns.

   ### Impact on the Current Solution:
   Real-time data integration transforms the model into a proactive tool, allowing the business to intervene before customers churn. This can significantly boost the model's value in operational settings.

## 4. Refinement of Retention Strategies  
   ### Rationale:
   By continuously testing and optimizing retention strategies, the business can ensure that its interventions are both effective and cost-efficient, reducing unnecessary spending and focusing on high-impact tactics.

   ### Proposed Enhancements:
   - **A/B Testing of Retention Campaigns**: Implementing a structured A/B testing framework could help refine which interventions (e.g., loyalty discounts, personalized recommendations) are most effective for different customer segments.
   - **Personalized Engagement**: Developing personalized engagement plans based on predicted CLV and churn risk enables customized customer experiences. For instance, high-value customers with low engagement rates could receive exclusive offers, while new customers might receive engagement-building prompts.

   ### Impact on the Current Solution:
   These strategies provide a mechanism to test the effectiveness of predictive insights in real-world scenarios, optimizing customer retention efforts based on data-driven feedback.

## 5. Improving Interpretability  
   ### Rationale:
   Transparent models increase trust from stakeholders, who need to understand why certain customers are predicted to churn or be high CLV. Interpretability also supports regulatory compliance and ethical considerations in machine learning.

   ### Proposed Enhancements:
   - **LIME (Local Interpretable Model-Agnostic Explanations)**: LIME can supplement SHAP by explaining individual predictions, helping stakeholders understand the rationale behind specific classifications.
   - **Explainable AI Dashboards**: Creating a real-time dashboard for tracking model predictions and explanations can help business teams act more confidently and promptly on model insights.

   ### Impact on the Current Solution:
   Enhanced interpretability ensures that the model is not a “black box” but a transparent tool that stakeholders trust and use effectively. This can facilitate smoother integration into business processes and allow non-technical teams to make informed decisions.

## 6. Expanding the Dataset  
   ### Rationale:
   Including additional data points can increase the model’s comprehensiveness, helping it to understand a wider array of customer behaviors. Expanded datasets can also improve generalization, making the model applicable to more customer segments.

   ### Proposed Enhancements:
   - **Cross-platform Integration**: Integrating data from additional channels (e.g., social media, support interactions) provides a more complete picture of customer behavior. This may reveal cross-channel engagement patterns that correlate with churn or CLV.
   - **Seasonal or Campaign-Specific Data**: Including data from major shopping seasons or specific marketing campaigns can help the model adjust predictions based on known fluctuations, ensuring more accurate predictions year-round.

   ### Impact on the Current Solution:
   A richer dataset improves model accuracy and reliability, especially for seasonal trends. It enables the business to proactively plan around high-risk periods and respond more effectively to customer needs.

## 7. Continuous Model Monitoring and Optimization  
   ### Rationale:
   Over time, customer behaviors change, leading to model drift. Regular monitoring and optimization ensure that the model adapts to new patterns, preserving accuracy and relevance.

   ### Proposed Enhancements:
   - **Model Performance Tracking**: Setting up a system to continuously monitor performance metrics (e.g., accuracy, precision) can help detect drops in model quality due to data drift.
   - **Scheduled Retraining**: Retraining the model periodically with new data ensures it remains aligned with current customer behavior trends. This can be supplemented by automated alerts to notify the team when performance drops below a threshold.

   ### Impact on the Current Solution:
   Continuous monitoring and retraining create a resilient model that adapts to changes, preventing degradation over time and maintaining the model’s value for long-term strategic use.

---

<a name="what-were-the-key-challenges-and-lessons-learned"></a>
# Reflection on Project Challenges and Solutions

### 1. Challenges Faced in Data Collection and Processing
Collecting, cleaning, and processing large e-commerce datasets proved challenging due to the high volume and complexity of data. Issues such as missing values, data imbalance between churned and retained customers, and diverse engagement metrics required careful preprocessing. To overcome these challenges, the team applied techniques like **SMOTE (Synthetic Minority Over-sampling Technique)** to address class imbalance, ensuring a balanced dataset that improved the model's ability to detect churn risks effectively.

### 2. Technical Difficulties with Model Selection and Tuning
Choosing the right machine learning models and tuning them posed a challenge. The team initially tested multiple models, including **Logistic Regression**, **Decision Trees**, and **RandomForestRegressor**, before selecting **XGBoost** due to its superior accuracy and efficiency in handling large datasets. Hyperparameter tuning using **RandomizedSearchCV** allowed for the best configuration of parameters, enhancing model performance without excessive computational cost.

### 3. Insights Gained During Feature Engineering
Through feature engineering, the team gained valuable insights into customer behavior. Features like **engagement rate** and **average checkout** became key indicators of **Customer Lifetime Value (CLV)** and **churn**. Calculating engagement rates and average checkouts across various time periods helped capture behavioral trends, making the model more predictive of future customer actions. These insights guided the development of actionable metrics, aligning model outputs closely with business goals.

### 4. Interpretability with SHAP Values
Explaining model predictions is crucial for actionable business decisions. The team utilized **SHAP (SHapley Additive exPlanations)** to interpret feature importance, offering transparency into which factors most influenced churn and CLV predictions. SHAP values highlighted significant features, such as login and checkout frequencies, which provided the business with targeted strategies for re-engagement and loyalty programs.

### 5. Comprehensive Team Approach to Problem Solving
Collaboration and division of tasks were essential in addressing challenges. The team leveraged individual strengths, assigning data preprocessing, feature engineering, and model tuning to different members. Regular meetings and feedback loops ensured alignment on project goals, while shared documentation and code reviews helped maintain quality and consistency across phases. The collaborative approach allowed for faster troubleshooting and the pooling of diverse perspectives on complex problems, ultimately enhancing the project’s outcomes.

### 6. Adaptability and Continuous Learning
Adapting to new insights and learning from trial-and-error were central to the team's success. Initial models exhibited high accuracy but faced issues with recall, leading the team to explore additional techniques like **SMOTE** for class imbalance and **SHAP** for interpretability. This iterative process of refinement and the willingness to experiment enabled the team to overcome technical obstacles and enhance model reliability.

---
# References

1. **Khandelwal, N.** (2020, July 16). *A Brief Introduction to XGBoost*. Medium. Retrieved from [https://towardsdatascience.com/a-brief-introduction-to-xgboost-3eaee2e3e5d6](https://towardsdatascience.com/a-brief-introduction-to-xgboost-3eaee2e3e5d6)

2. **Peng, K., Peng, Y., & Li, W.** (2023). Research on customer churn prediction and model interpretability analysis. *PLOS ONE, 18*(12), e0289724. Retrieved from [https://doi.org/10.1371/journal.pone.0289724](https://doi.org/10.1371/journal.pone.0289724)

3. **Wagh, S. K., Andhale, A. A., Wagh, K. S., Pansare, J. R., Ambadekar, S. P., & Gawande, S. H.** (2023). Customer Churn Prediction in Telecom Sector using Machine Learning Techniques. *Results in Control and Optimization, 14*, 100342. Retrieved from [https://doi.org/10.1016/j.rico.2023.100342](https://doi.org/10.1016/j.rico.2023.100342)

4. **Telang, A.** (n.d.). *How can machine learning help in Churn prediction for DeJong and Laan?* University of Twente. Retrieved November 2, 2024, from [http://essay.utwente.nl/92822/1/Telang_BA_BMS.pdf](http://essay.utwente.nl/92822/1/Telang_BA_BMS.pdf)

5. **Tseng, G.** (2018, November 29). *Gradient Boosting and XGBoost*. Medium. Retrieved from [https://medium.com/@gabrieltseng/gradient-boosting-and-xgboost-c306c1bcfaf5](https://medium.com/@gabrieltseng/gradient-boosting-and-xgboost-c306c1bcfaf5)

6. **Ashtari, H.** (2024, February 21). XGBoost vs. Random Forest vs. Gradient Boosting: Differences. *Spiceworks*. Retrieved from [https://www.spiceworks.com/tech/artificial-intelligence/articles/xgboost-vs-random-forest-vs-gradient-boosting/](https://www.spiceworks.com/tech/artificial-intelligence/articles/xgboost-vs-random-forest-vs-gradient-boosting/)

7. **AnalytixLabs.** (2023, December 26). *Random Forest Regression — How it Helps in Predictive Analytics?* Medium. Retrieved from [https://medium.com/@byanalytixlabs/random-forest-regression-how-it-helps-in-predictive-analytics-01c31897c1d4](https://medium.com/@byanalytixlabs/random-forest-regression-how-it-helps-in-predictive-analytics-01c31897c1d4)

8. **Dutta, A.** (2019, June 14). *Random Forest Regression in Python*. GeeksforGeeks. Retrieved from [https://www.geeksforgeeks.org/random-forest-regression-in-python/](https://www.geeksforgeeks.org/random-forest-regression-in-python/)

9. **Scikit-Learn Documentation**. (2024). *RandomForestRegressor*. Retrieved from [https://scikit-learn.org/dev/modules/generated/sklearn.ensemble.RandomForestRegressor.html](https://scikit-learn.org/dev/modules/generated/sklearn.ensemble.RandomForestRegressor.html)

10. **Beheshti, N.** (2022, March 2). *Random Forest Regression*. Medium. Retrieved from [https://towardsdatascience.com/random-forest-regression-5f605132d19d](https://towardsdatascience.com/random-forest-regression-5f605132d19d)

11. **IBM**. (2023). *What Is Random Forest?* IBM. Retrieved from [https://www.ibm.com/topics/random-forest](https://www.ibm.com/topics/random-forest)

12. **Explainable Machine Learning, Game Theory, and Shapley Values: A technical review**. (n.d.). Statistics Canada. Retrieved from [https://www.statcan.gc.ca/en/data-science/network/explainable-learning](https://www.statcan.gc.ca/en/data-science/network/explainable-learning)

13. **Caelen, O.** (2022, December 20). *What is the Shapley value?* The Modern Scientist. Retrieved from [https://medium.com/the-modern-scientist/what-is-the-shapley-value-8ca624274d5a](https://medium.com/the-modern-scientist/what-is-the-shapley-value-8ca624274d5a)

14. **Louhichi, M., Nesmaoui, R., Mbarek, M., & Lazaar, M.** (2023). Shapley Values for Explaining the Black Box Nature of Machine Learning Model Clustering. *Procedia Computer Science, 220*, 806–811. Retrieved from [https://doi.org/10.1016/j.procs.2023.03.107](https://doi.org/10.1016/j.procs.2023.03.107)

15. **Ikotun, A. M., Ezugwu, A. E., Abualigah, L., Abuhaija, B., & Heming, J.** (2022). K-means Clustering Algorithms: a Comprehensive Review, Variants Analysis, and Advances in the Era of Big Data. *Information Sciences, 622*, 622–635. Retrieved from [https://doi.org/10.1016/j.ins.2022.11.139](https://doi.org/10.1016/j.ins.2022.11.139)

16. **Sharma, P.** (2019, August 19). *The Most Comprehensive Guide to K-Means Clustering You’ll Ever Need*. Analytics Vidhya. Retrieved from [https://www.analyticsvidhya.com/blog/2019/08/comprehensive-guide-k-means-clustering/](https://www.analyticsvidhya.com/blog/2019/08/comprehensive-guide-k-means-clustering/)

17. **KMeans**. (2024). Scikit-Learn Documentation. Retrieved from [https://scikit-learn.org/1.5/modules/generated/sklearn.cluster.KMeans.html](https://scikit-learn.org/1.5/modules/generated/sklearn.cluster.KMeans.html)

18. **W3Schools**. (n.d.). *Python Machine Learning - K-means*. Retrieved from [https://www.w3schools.com/python/python_ml_k-means.asp](https://www.w3schools.com/python/python_ml_k-means.asp)

19. **Garbade, M.** (2018, September 12). *Understanding K-means Clustering in Machine Learning*. Towards Data Science. Retrieved from [https://towardsdatascience.com/understanding-k-means-clustering-in-machine-learning-6a6e67336aa1](https://towardsdatascience.com/understanding-k-means-clustering-in-machine-learning-6a6e67336aa1)

---

# Appendices

## Appendix A: Data Dictionary
**customer_SG_only.csv**

| Column Name                  | Description                                                                                       | Type       | Range/Values                                 |
|------------------------------|---------------------------------------------------------------------------------------------------|------------|----------------------------------------------|
| **customer_id**              | Unique identifier for each customer                                                              | String     | Alphanumeric                                |
| **subject_line_length**      | Length of email subject lines sent to the customer                                               | Integer    | 0 - 100                                     |
| **last_open_day**            | Days since last email open                                                                       | Integer    | 0 - 365                                     |
| **last_login_day**           | Days since last login                                                                           | Integer    | 0 - 365                                     |
| **last_checkout_day**        | Days since last checkout                                                                        | Integer    | 0 - 365                                     |
| **open_count_last_10_days**  | Number of opens in the last 10 days                                                              | Integer    | 0 - 50                                      |
| **open_count_last_30_days**  | Number of opens in the last 30 days                                                              | Integer    | 0 - 150                                     |
| **open_count_last_60_days**  | Number of opens in the last 60 days                                                              | Integer    | 0 - 300                                     |
| **login_count_last_10_days** | Number of logins in the last 10 days                                                             | Integer    | 0 - 50                                      |
| **login_count_last_30_days** | Number of logins in the last 30 days                                                             | Integer    | 0 - 150                                     |
| **login_count_last_60_days** | Number of logins in the last 60 days                                                             | Integer    | 0 - 300                                     |
| **checkout_count_last_10_days** | Number of checkouts in the last 10 days                                                     | Integer    | 0 - 50                                      |
| **checkout_count_last_30_days** | Number of checkouts in the last 30 days                                                     | Integer    | 0 - 150                                     |
| **checkout_count_last_60_days** | Number of checkouts in the last 60 days                                                     | Integer    | 0 - 300                                     |
| **open_flag**                | Indicator if the customer has opened any emails recently                                         | Boolean    | 0 (No), 1 (Yes)                             |
| **row_id**                   | Unique row identifier                                                                           | Integer    | Unique for each record                      |
| **attr_1, attr_2, attr_3**   | Custom attributes for segmentation                                                               | String     | Variable (e.g., loyalty tier)               |
| **age**                      | Customer age                                                                                    | Integer    | 18 - 99                                     |
| **domain**                   | Email domain of the customer                                                                     | String     | Various email providers                     |
| **checkout_count_last_1_year** | Number of checkouts in the last 1 year                                                       | Integer    | 0 - 500                                     |


**orders_generated.csv**
| Column Name        | Description                                 | Type       | Range/Values              |
|--------------------|---------------------------------------------|------------|---------------------------|
| **order_id**       | Unique identifier for each order            | String     | Alphanumeric              |
| **order_time**     | Date and time of the order                  | DateTime   | YYYY-MM-DD HH:MM          |
| **product_id**     | Unique identifier for each product          | String     | Alphanumeric              |
| **customer_id**    | Unique identifier for each customer         | String     | Alphanumeric              |


**products_cleaned.csv**

| Column Name             | Description                                                      | Type       | Range/Values                                 |
|-------------------------|------------------------------------------------------------------|------------|----------------------------------------------|
| **price_ori**           | Original price of the product                                   | Float      | 0.00 - 1000.00                              |
| **item_category_detail**| Detailed category of the product                                | String     | Variable (e.g., "Electronics")              |
| **title**               | Product title                                                   | String     | Variable                                    |
| **item_rating**         | Average rating of the product                                   | Float      | 0.0 - 5.0                                   |
| **seller_name**         | Name of the seller/vendor                                       | String     | Variable                                    |
| **price_actual**        | Discounted or current price                                     | Float      | 0.00 - 1000.00                              |
| **total_rating**        | Total number of ratings received                                | Integer    | 0 - 10,000                                  |
| **total_sold**          | Total units sold                                                | Integer    | 0 - 100,000                                 |
| **favorite**            | Number of times the product was marked as a favorite            | Integer    | 0 - 10,000                                  |
| **desc**                | Description of the product                                      | String     | Variable                                    |
| **Stock**               | Current stock level of the product                              | Integer    | 0 - 10,000                                  |
| **Ships_From**          | Location from where the product ships                           | String     | Variable (e.g., "Singapore")                |
| **product_id**          | Unique identifier for each product                              | String     | Alphanumeric                                |
| **main_category**       | Main category of the product                                    | String     | Variable (e.g., "Fashion")                  |
| **mid_category**        | Mid-level category of the product                               | String     | Variable (e.g., "Men's Clothing")           |
| **sub_category**        | Sub-category of the product                                     | String     | Variable (e.g., "T-Shirts")                 |

---

## Appendix B: Technical Explanations

### 1. Handling Class Imbalance with SMOTE
In classification tasks, particularly churn prediction, class imbalance is a common issue where one class (e.g., non-churned customers) significantly outnumbers the other (e.g., churned or at-risk customers). This imbalance can cause the model to be biased toward the majority class, resulting in poor detection of the minority class.

The Synthetic Minority Over-sampling Technique (SMOTE) was applied to address this imbalance. SMOTE works by:

- Identifying the minority class (in this case, at-risk customers).
- Generating synthetic data points by interpolating between existing minority samples.
- Creating these synthetic samples by selecting two or more similar data points in the feature space, drawing a line between them, and generating new points along this line.

Using SMOTE helps create a more balanced dataset, improving the model's ability to learn patterns associated with at-risk customers. This technique enhances recall for the minority class by increasing its representation, ensuring that the model can better identify customers likely to churn.

---

### 2. Feature Engineering for CLV Prediction
To effectively predict Customer Lifetime Value (CLV), we engineered features that capture customer engagement and purchasing behavior:

#### Engagement Rate:
- Calculated as the ratio of logins to opens over a 30-day period.
- This feature represents the customer’s level of interaction with the platform, reflecting how often they log in relative to how many times they engage with marketing emails.
- An increased engagement rate may indicate a high level of interest, making it a potential predictor of CLV since engaged customers are more likely to make purchases.

#### Average Checkout:
- Defined as the mean number of checkouts across the last 10, 30, and 60 days.
- This rolling average smooths out short-term fluctuations and provides a consistent measure of the customer’s purchasing activity over time.
- Using an average across multiple time periods helps capture recent behavioral patterns while reducing the effect of outliers, making this feature a reliable indicator of CLV.

These engineered features serve as proxies for customer engagement and purchasing intent, enabling the model to capture nuanced behaviors that correlate with lifetime value.

---

### 3. Hyperparameter Tuning Using RandomizedSearchCV
Hyperparameters are critical settings that influence the performance and behavior of machine learning models. Unlike model parameters learned from the data, hyperparameters are set before training and require tuning to find the optimal values. For this project, RandomizedSearchCV was used for hyperparameter tuning, a method that:

- Randomly samples a specified number of combinations from the hyperparameter grid, as opposed to testing every possible combination (as in GridSearchCV).
- Allows for faster optimization, especially in cases where the search space is large, and exhaustive search would be computationally expensive.

#### Key hyperparameters tuned included:
- **n_estimators**: The number of trees in the forest for models like RandomForestRegressor. Increasing the number of trees generally improves accuracy but also increases training time.
- **max_depth**: The maximum depth of each decision tree, controlling model complexity. Higher depth allows more complex patterns but risks overfitting.
- **scale_pos_weight** (specific to XGBoost): Balances the positive and negative classes to handle class imbalance, particularly useful when dealing with rare events like churn.

RandomizedSearchCV ensured that each model was optimally configured, achieving a balance between computational efficiency and model accuracy by narrowing down the best hyperparameter settings.

---

### 4. SHAP (SHapley Additive exPlanations) for Interpretability
Understanding model predictions is crucial for actionable insights, particularly in customer retention strategies. SHAP (SHapley Additive exPlanations) was employed to interpret the contributions of individual features to each prediction. SHAP values:

- Are based on game theory and calculate the “contribution” of each feature to the final prediction, helping explain why the model classified a customer as high or low CLV.
- Allow for both global (overall model behavior) and local (individual prediction) interpretability.

#### Using SHAP in this project revealed:
- **Top Predictors**: Features such as avg_checkout and login_count_last_30_days emerged as key predictors for CLV and churn, showing that frequent purchases and consistent logins are highly associated with valuable, engaged customers.
- **Feature Impact Visualization**: SHAP summary plots provided a clear visualization of feature impacts, where positive SHAP values indicated a high likelihood of customer retention or high CLV, and negative values indicated churn risk or low CLV.

The SHAP analysis guided the refinement of retention strategies, allowing the business to focus on features with the most significant impact. For example, knowing that login frequency is a strong predictor can encourage retention campaigns targeting low-login customers with re-engagement emails or personalized offers.

---

## Appendix C: Technical Glossary

| Term                      | Definition                                                                                                                   | Type                        | Range/Values                                                                                                           |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------|-----------------------------|------------------------------------------------------------------------------------------------------------------------|
| **Accuracy**              | The proportion of true results (both true positives and true negatives) in total predictions.                               | Float                       | 0-1                                                                                                                    |
| **AUC-ROC**               | Area Under the Receiver Operating Characteristic Curve - measures the model’s ability to distinguish between classes.       | Float                       | 0-1                                                                                                                    |
| **Churn**                 | The rate at which customers discontinue their relationship with a business.                                                  | Percentage                  | 0-100%                                                                                                                 |
| **CLV**                   | Customer Lifetime Value - the projected revenue a customer will generate during their relationship with the business.        | Float                       | Continuous                                                                                                             |
| **Cross-Validation**      | Method for assessing model performance by splitting data into multiple training and testing sets.                           | Model Validation Technique   | Common methods: k-fold, leave-one-out                                                                                 |
| **Engagement Rate**       | Calculated as the ratio of logins to opens, representing customer interaction levels.                                       | Ratio                       | Continuous                                                                                                             |
| **F1 Score**              | The harmonic mean of precision and recall, used as a single metric to balance both.                                         | Float                       | 0-1                                                                                                                    |
| **Hyperparameter Tuning** | The process of selecting the best parameters for a model to optimize its performance.                                       | Model Optimization Technique | Common methods: GridSearchCV, RandomizedSearchCV                                                                       |
| **KMeans Clustering**     | A clustering algorithm that partitions data into a specified number of clusters by minimizing variance within each cluster. | Clustering Algorithm         | Parameters: n_clusters, max_iter, random_state                                                                         |
| **Mean Absolute Error (MAE)** | Average of the absolute errors between predicted and actual values.                                                  | Float                       | Continuous                                                                                                             |
| **Precision**             | The ratio of true positive predictions to all positive predictions made by the model.                                        | Float                       | 0-1                                                                                                                    |
| **RandomForestRegressor** | An ensemble learning method that builds multiple decision trees for regression tasks.                                       | Model                       | Parameters: n_estimators, max_depth, min_samples_split                                                                 |
| **Recall**                | The ratio of true positive predictions to all actual positives in the data.                                                  | Float                       | 0-1                                                                                                                    |
| **Root Mean Squared Error (RMSE)** | The square root of the average of squared differences between predicted and observed values.               | Float                       | Continuous                                                                                                             |
| **SHAP Values**           | SHapley Additive exPlanations - interpretable metrics to identify the influence of each feature on model predictions.       | Interpretability Technique  | -                                                                                                                      |
| **SMOTE**                 | Synthetic Minority Over-sampling Technique for addressing class imbalance by creating synthetic samples for minority class. | Oversampling Technique      | -                                                                                                                      |
| **Variance**              | A measure of the spread between numbers in a dataset, indicating how much the values differ from the mean.                   | Statistical Metric          | Continuous                                                                                                             |
| **XGBoost**               | Optimized gradient-boosting algorithm known for high performance in classification and regression.                          | Model                       | Parameters: learning_rate, max_depth, scale_pos_weight                                                                 |

---
