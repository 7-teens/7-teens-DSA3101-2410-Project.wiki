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

## Why XGBoost Classifier?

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

### Conclusion:
- The **RandomForestRegressor** model demonstrates strong predictive power for CLV with high R-squared and low error metrics on both training and test sets.
- Features such as **avg_checkout** and **login_count_last_30_days** are the most significant in predicting CLV, while **open_count_last_30_days** has minimal influence.
- High-risk customers, identified based on predicted CLV, represent an important segment for targeted retention strategies. SHAP analysis further clarifies the contributions of each feature to model predictions, offering actionable insights for enhancing customer engagement and maximizing lifetime value.

---