# Table of Contents

1. [Project Overview, Objectives, and Success Criteria for Enhancing Customer Retention and CLV in E-Commerce](#project-overview-objectives-and-success-criteria-for-enhancing-customer-retention-and-clv-in-e-commerce)
   - This section provides a summary of the project's purpose, key objectives, and success criteria focused on improving customer retention and lifetime value through data analysis for an e-commerce business.

2. [Code Implementation Breakdown](#code-implementation-breakdown)
   - Details of the code implementation, including analysis methods, segmentation strategies, and the recommendations generated from the analysis.

3. [Evaluation of Analysis Performance Against Business Objectives](#evaluation-of-analysis-performance-against-business-objectives)
   - Comprehensive evaluation of how well the analysis aligns with business objectives, performance metrics, and areas for improvement.

4. [Recommendations for Enhancing Customer Retention and Lifetime Value](#recommendations-for-enhancing-customer-retention-and-lifetime-value)
   - A summary of the effectiveness of the current retention strategy and targeted recommendations to improve customer retention and maximize lifetime value.

5. [Identification of Areas for Further Research](#identification-of-areas-for-further-research)
   - Suggestions for future research directions and potential enhancements to refine retention strategies and improve model performance.

6. [Project Reflection: Challenges, Insights, and Team Approach](#project-reflection-challenges-insights-and-team-approach)
   - Reflections on the challenges faced during the project, insights gained from the analysis, and a discussion of the team's collaborative approach.

7. [References](#references)
   - A list of references used throughout the project, including relevant studies, articles, and resources.

8. [Appendices](#appendices)
   - Supplementary material including data dictionary, analytical methods, calculations, and a technical glossary to assist non-technical stakeholders.

   - [Appendix A: Data Dictionary](#appendix-a-data-dictionary)
     - A glossary of the dataset used, detailing each variable and its purpose in the analysis.

   - [Appendix B: Analytical Methods and Calculations](#appendix-b-analytical-methods-and-calculations)
     - Documentation of the analytical formulas and calculations, including churn rate, retention rate, CLV, and segmentation metrics.

   - [Appendix C: Technical Glossary](#appendix-c-technical-glossary)
     - Definitions and explanations of technical terms to ensure accessibility for non-technical stakeholders.

---
<a name="project-overview-objectives-and-success-criteria-for-enhancing-customer-retention-and-clv-in-e-commerce"></a>
## Project Overview

# Project Overview, Objectives, and Success Criteria for Enhancing Customer Retention and CLV in E-Commerce

This project seeks to empower an e-commerce business with the insights needed to enhance customer retention and optimize Customer Lifetime Value (CLV), driving long-term profitability and competitive advantage. Given the fast-paced and highly competitive nature of e-commerce, understanding customer behavior, identifying at-risk customers, and deploying strategies to engage these customers effectively over time are crucial to sustained growth and maximizing revenue.

To achieve these goals, the project will focus on analyzing customer churn rates and retention patterns across diverse customer segments. Specifically, we aim to identify periods and segments with heightened risk of customer disengagement and to evaluate the impact of existing retention strategies on customer loyalty and long-term value. By segmenting customer data by demographics, engagement levels, and campaign types, we will provide a holistic view of customer retention and CLV, allowing the business to tailor retention initiatives and build a data-driven approach for customer loyalty.

## Stakeholders and Success Criteria

1. **Marketing and Retention Teams**  
   - **Needs**: Insights into customer behavior and segment-specific retention trends to tailor engagement campaigns that target at-risk customer groups.
   - **Success Criteria**: Identification of high-risk segments, optimized campaigns to reduce churn, and targeted recommendations for increasing CLV through strategic engagement efforts.
   
2. **Data and Analytics Teams**  
   - **Needs**: Comprehensive data on customer lifetime value and churn metrics for analysis, enabling accurate tracking of retention initiatives' effectiveness.
   - **Success Criteria**: Implementation of reliable churn and CLV calculations segmented by customer demographics, engagement, and campaign type, allowing precise monitoring and evaluation.

3. **Product and Customer Experience Teams**  
   - **Needs**: Understanding of key drivers behind customer loyalty to improve the overall user experience and ensure alignment with customer needs.
   - **Success Criteria**: Insights into customer preferences and behaviors, translating to actionable recommendations that enhance the value provided by products and services.

4. **Executive Leadership**  
   - **Needs**: High-level understanding of retention and CLV trends to assess business performance and prioritize investments that maximize customer profitability.
   - **Success Criteria**: Strategic recommendations on high-value segments, along with quantified benefits of proposed retention strategies, demonstrating clear impact on long-term profitability.

---

## Key Objectives: Improving Customer Retention and Lifetime Value

### Primary Goal
**Enhance customer retention and lifetime value (CLV)** by identifying high-risk segments, evaluating the effectiveness of current retention strategies, and refining approaches to maximize long-term profitability. This project focuses on uncovering actionable insights through the analysis of churn, retention, and CLV across critical dimensions, enabling the business to craft targeted, data-driven strategies for optimized customer engagement and profitability.

### Key Success Criteria
1. **Accurate Identification of High-Risk Customer Segments**  
   - **Metric**: Precise monthly churn rates across customer segments.
   - **Success Measure**: Identification of demographic groups, engagement levels, or campaign participants with above-average churn, guiding targeted retention actions.

2. **Measurable Increase in Customer Retention and CLV**  
   - **Metric**: Retention and CLV improvements following new initiatives.
   - **Success Measure**: 10-15% increase in retention rates or CLV among identified segments, reflecting the efficacy of revised retention strategies.

3. **Campaign Performance Analysis and Recommendations**  
   - **Metric**: Retention and CLV by campaign type.
   - **Success Measure**: Comprehensive insights into campaign effectiveness, highlighting high-impact campaigns that drive long-term customer engagement and profitability.

---

## Project Scope

1. **Calculate Monthly Customer Churn Rate**  
   - **Objective**: Detect patterns of customer attrition to uncover periods with heightened churn risk, enabling proactive retention strategies.
   - **Approach**: Perform month-to-month churn calculations to observe disengagement trends, facilitating timely intervention.

2. **Comprehensive Analysis of Customer Retention Rates**  
   - **Objective**: Understand retention dynamics across demographic and behavioral segments, identifying groups that are more or less engaged and loyal.
   - **Approach**:
      - **Monthly Retention Trends**: Track month-by-month retention rates to identify seasonal or time-based fluctuations impacting customer loyalty.
      - **Retention by Demographics (Age and Gender)**: Compare retention rates across age and gender, identifying groups with low engagement for targeted intervention.
      - **Retention by Engagement Level**: Analyze differences between highly engaged and less engaged customers, emphasizing the role of engagement in customer loyalty.
      - **Retention by Promotional Campaign Type**: Evaluate campaign effectiveness in fostering long-term customer loyalty.

3. **In-Depth Analysis of Customer Lifetime Value (CLV)**  
   - **Objective**: Identify customer segments that generate the most long-term revenue, informing retention strategies focused on high-value customers.
   - **Approach**:
      - **CLV by Month**: Monitor monthly CLV to detect peak value periods, guiding engagement initiatives.
      - **CLV by Demographics (Age and Gender)**: Identify the highest-value demographics, aiding prioritization in retention strategies.
      - **CLV by Engagement Level**: Emphasize engagement's role in driving customer value over time.
      - **CLV by Promotional Campaign Type**: Assess the impact of campaign strategies on CLV to refine marketing efforts.

### Conclusion
By systematically examining churn, retention, and CLV across these dimensions, this project aims to provide actionable insights that support long-term customer engagement, reduced churn, and sustainable growth, thereby aligning business initiatives with customer needs and maximizing profitability.

---

<a name="code-implementation-breakdown"></a>
# Code Implementation Breakdown

For further code implementation, please refer to the [Analysis of Customer Retention and Lifetime Value Notebook](https://github.com/7-teens/7-teens-DSA3101-2410-Project/blob/main/Subgroup%20A/Question%202_Analysis%20of%20Customer%20Retention%20and%20Lifetime%20Value.ipynb) in the GitHub repository.

# 1. Exploratory Data Analysis (EDA)

## Step 1.1 Import Libraries
We begin by importing the essential Python libraries that will be used for data manipulation, visualization, and data analysis. Each library has a unique purpose:
- **pandas**: A powerful data manipulation library that helps in loading, transforming, and analyzing datasets.
- **matplotlib.pyplot**: A foundational plotting library for creating static, interactive, and animated visualizations.
- **seaborn**: A high-level data visualization library based on `matplotlib`, useful for creating aesthetically pleasing and informative statistical graphics.
- **warnings**: This library allows us to handle or suppress warning messages that might appear, especially helpful in making the output cleaner.

```python
import pandas as pd  # Import pandas library for data manipulation  
import matplotlib.pyplot as plt  # Import matplotlib library for data visualization  
import seaborn as sns  # Import seaborn library for statistical data visualization  
import warnings  # Import warnings library to manage warning messages  
warnings.filterwarnings('ignore')  # Suppress any warning messages for clean output  
```

---

## Step 1.2 Loading Datasets
In this section, we load multiple datasets into **pandas DataFrames**. Each dataset represents a unique component of our data analysis.
- **customer_data**: Contains customer information specifically for Singapore-based customers.
- **orders_data**: Records the details of each order placed, including timestamps and product/customer information.
- **products_data**: Contains product-related information such as price, category, and rating.
- **shopee_sales_data**: Holds Shopee sales transactions data, with additional details on campaigns.
- **campaign_data**: Provides information on various marketing campaigns, including target audience and promotional details.
- **marketing_data**: Includes metrics on the performance of different marketing channels.

We read each dataset from a `.csv` file using `pd.read_csv()` and assign each to a variable for further analysis.

```python
customer_data = pd.read_csv('../Cleaned_Datasets/customers_sg.csv')  # contains customer information for SG-based customers  
orders_data = pd.read_csv('../Cleaned_Datasets/orders.csv')  # records details of each order placed  
products_data = pd.read_csv('../Cleaned_Datasets/products.csv')  # includes product attributes like category and price  
shopee_sales_data = pd.read_csv('../Cleaned_Datasets/shopee_sales_df.csv')  # contains Shopee sales transactions data with order and campaign details  
campaign_data = pd.read_csv('../Cleaned_Datasets/synthetic_campaign_data.csv')  # stores information about campaigns targeting different customer segments  
marketing_data = pd.read_csv('../Cleaned_Datasets/synthetic_marketing_data.csv')  # details the performance metrics of various marketing channels  
```

---

## Step 1.3 Exploratory Data Analysis (EDA) Function
To gain a preliminary understanding of each dataset, we define a function called `basic_eda()` that performs basic EDA steps on any input dataset.

This function performs the following actions for each dataset:
- **Displays the dataset's shape** (rows and columns) for understanding data dimensions.
- **Lists column names** to understand data fields and structure.
- **Displays the first few rows** of data to check the structure and content.
- **Shows data types** for each column, which helps identify columns that might need type adjustments.
- **Checks for missing values** in each column, identifying data quality issues.
- **Displays summary statistics** for numerical columns, giving insights into data distribution, ranges, and potential outliers.
- **Displays the number of unique values** in each categorical column to understand category diversity.

```python
def basic_eda(data, dataset_name):
    """
    Function to perform basic Exploratory Data Analysis (EDA) on the input dataset.
    The function displays key details for understanding the dataset's structure and quality.

    Parameters:
    - data (DataFrame): The dataset to analyze.
    - dataset_name (str): The name of the dataset for display purposes.

    Outputs:
    - Print statements summarizing data shape, columns, sample rows, data types, missing values,
      statistical summary for numerical columns, and unique values for categorical columns.
    """
    print(f"Dataset: {dataset_name}")  # Display the name of the dataset
    print("Shape:", data.shape)  # Display the dataset's shape as (rows, columns)
    print("Columns:", data.columns.tolist())  # List all column names in the dataset

    # Display the first few rows of the dataset to understand its structure
    print("First few rows:")
    print(data.head())
    
    # Display the data type of each column to check for potential type adjustments needed
    print("\nData Types:")
    print(data.dtypes)
    
    # Show the count of missing values in each column to identify data quality issues
    print("\nMissing Values:")
    print(data.isnull().sum())
    
    # Show summary statistics for numerical columns to understand the data distribution and potential outliers
    print("\nStatistical Summary (Numerical Columns):")
    print(data.describe())
    
    # Display the number of unique values in each categorical column to understand category diversity
    print("\nUnique Values in Categorical Columns:")
    for col in data.select_dtypes(include='object').columns:
        print(f"{col}: {data[col].nunique()} unique values")
    
    # Divider for visual clarity between datasets
    print("\n" + "-"*50 + "\n")
```
---

## Step 1.4 Running EDA on Each Dataset
Finally, we apply the `basic_eda()` function to each dataset to get an overview of its structure, quality, and initial insights. This step is essential to understand each dataset individually before diving deeper into analysis.

```python
# Run EDA on each dataset to gain an overview of the data quality, structure, and initial insights  
basic_eda(customer_data, "Customer Data")  
basic_eda(orders_data, "Orders Data")  
basic_eda(products_data, "Products Data")  
basic_eda(shopee_sales_data, "Shopee Sales Data")  
basic_eda(campaign_data, "Campaign Data")  
basic_eda(marketing_data, "Marketing Data")  
```
---

# 2. Data Preprocessing

## Import Additional Libraries
We import `re` to handle regular expressions, which will help in extracting specific patterns within text columns, such as numbers in parentheses.

```python
import re  
```

---

## Step 2.1 Handle Missing Values

### Customer Data
- **Replace Special Values**: We replace "Never open" and "Never checkout" in relevant columns with 0 to signify that these customers haven't opened or checked out in recent time periods.
- **Convert Columns to Numeric**: We convert `last_open_day`, `last_login_day`, and `last_checkout_day` to numeric. Non-numeric values are converted to NaN, which can be handled subsequently.
- **Fill Missing Values**: 
  - Fill remaining NaN values in `last_checkout_day` with 0.
  - For `attr_1` and `attr_2`, fill NaN values with the median to avoid skewing the data distribution.
  - For `last_login_day`, fill NaN values with the median to reduce skew caused by outliers.

```python
customer_data['last_open_day'].replace("Never open", 0, inplace=True)  
customer_data['last_checkout_day'].replace("Never checkout", 0, inplace=True)  
customer_data['last_open_day'] = pd.to_numeric(customer_data['last_open_day'], errors='coerce')  
customer_data['last_login_day'] = pd.to_numeric(customer_data['last_login_day'], errors='coerce')  
customer_data['last_checkout_day'] = pd.to_numeric(customer_data['last_checkout_day'], errors='coerce')  
customer_data['last_checkout_day'].fillna(0, inplace=True)  

if 'attr_1' in customer_data.columns:  
    customer_data['attr_1'].fillna(customer_data['attr_1'].median(), inplace=True)  
if 'attr_2' in customer_data.columns:  
    customer_data['attr_2'].fillna(customer_data['attr_2'].median(), inplace=True)  

customer_data['last_login_day'].fillna(customer_data['last_login_day'].median(), inplace=True)  
```
---

### Products Data
- **Fill Missing Values in Numeric Columns**: 
  - `price_ori` and `price_actual` are filled with the median, which minimizes the effect of outliers.
  - Fill NaN in `item_rating` and `seller_name` with the mode, appropriate for categorical data.
- **Extract Numeric Data from 'favorite' Column**: Use regex to extract numbers in parentheses from values like "Favorite (20)". Fill NaNs in `favorite` with the median.
- **Clean 'total_rating' and 'total_sold' Columns**: Remove "k" notation (e.g., "8.1k" to 8100) and commas. Convert values to numeric; non-numeric values are replaced with NaN, filled later with the median.

```python
if 'price_ori' in products_data.columns:  
    products_data['price_ori'].fillna(products_data['price_ori'].median(), inplace=True)  
if 'price_actual' in products_data.columns:  
    products_data['price_actual'].fillna(products_data['price_actual'].median(), inplace=True)  

if 'item_rating' in products_data.columns:  
    products_data['item_rating'].fillna(products_data['item_rating'].mode()[0], inplace=True)  
if 'seller_name' in products_data.columns:  
    products_data['seller_name'].fillna(products_data['seller_name'].mode()[0], inplace=True)  

def extract_numeric(value):  
    match = re.search(r'\((\d+(\.\d+)?)\)', str(value))  
    return float(match.group(1)) if match else None  
products_data['favorite'] = products_data['favorite'].apply(extract_numeric)  
products_data['favorite'].fillna(products_data['favorite'].median(), inplace=True)  

def clean_numeric_column(value):  
    value = str(value).lower().replace(',', '')  
    if 'k' in value:  
        return float(value.replace('k', '')) * 1000  
    elif value.isdigit():  
        return float(value)  
    else:  
        return None  

if 'total_rating' in products_data.columns:  
    products_data['total_rating'] = products_data['total_rating'].apply(clean_numeric_column)  
    products_data['total_rating'].fillna(products_data['total_rating'].median(), inplace=True)  

if 'total_sold' in products_data.columns:  
    products_data['total_sold'] = products_data['total_sold'].apply(clean_numeric_column)  
    products_data['total_sold'].fillna(products_data['total_sold'].median(), inplace=True)  

products_data.fillna(0, inplace=True)  
```
---

### Orders Data
Replace missing values in the `campaign_name` column with "No Campaign" if the column exists.

```
if 'campaign_name' in orders_data.columns:  
    orders_data['campaign_name'].fillna("No Campaign", inplace=True)  
```

---

### Shopee Sales Data
Fill NaN values in `price_actual` and `price_range` with the median and mode, respectively, to ensure balanced imputations.

```python
if 'price_actual' in shopee_sales_data.columns:  
    shopee_sales_data['price_actual'].fillna(shopee_sales_data['price_actual'].median(), inplace=True)  
if 'price_range' in shopee_sales_data.columns:  
    shopee_sales_data['price_range'].fillna(shopee_sales_data['price_range'].mode()[0], inplace=True)  
```

---

## Step 2.2 Convert Data Types

Convert date columns in `orders`, `campaign`, and `sales` datasets to datetime format. Invalid dates are coerced to NaT (Not a Time) to ensure that only valid dates are retained.

```python
orders_data['order_time'] = pd.to_datetime(orders_data['order_time'], errors='coerce')  
campaign_data['start_date'] = pd.to_datetime(campaign_data['start_date'], errors='coerce')  
campaign_data['end_date'] = pd.to_datetime(campaign_data['end_date'], errors='coerce')  
shopee_sales_data['order_time'] = pd.to_datetime(shopee_sales_data['order_time'], errors='coerce')  
```

---

## Step 2.3 Feature Engineering

### Customer Data: Calculate Total Engagement Counts
We sum the engagement counts for each time period (last 10, 30, and 60 days) to create cumulative engagement metrics for open, login, and checkout counts.

```python
customer_data['total_open_count'] = (customer_data['open_count_last_10_days'] +  
                                     customer_data['open_count_last_30_days'] +  
                                     customer_data['open_count_last_60_days'])  
customer_data['total_login_count'] = (customer_data['login_count_last_10_days'] +  
                                      customer_data['login_count_last_30_days'] +  
                                      customer_data['login_count_last_60_days'])  
customer_data['total_checkout_count'] = (customer_data['checkout_count_last_10_days'] +  
                                         customer_data['checkout_count_last_30_days'] +  
                                         customer_data['checkout_count_last_60_days'])  
```

---

### Orders Data: Extract Date-Based Features
Generate additional date-based features (`year`, `month`, `day`, and `weekday`) from `order_time` to support time-based analysis.

```python
orders_data['order_year'] = orders_data['order_time'].dt.year  
orders_data['order_month'] = orders_data['order_time'].dt.month  
orders_data['order_day'] = orders_data['order_time'].dt.day  
orders_data['order_weekday'] = orders_data['order_time'].dt.day_name()  
```

---

### Campaign Data: Calculate Campaign Duration
Calculate campaign duration in days based on `start_date` and `end_date`.

```python
campaign_data['campaign_duration'] = (campaign_data['end_date'] - campaign_data['start_date']).dt.days  
```
---

### Shopee Sales Data: Calculate Discount Percentage
Calculate discount percentage as `discount / price_actual`, using a small constant (1e-6) to avoid division by zero errors.

```python
if 'discount' in shopee_sales_data.columns and 'price_actual' in shopee_sales_data.columns:  
    shopee_sales_data['discount_percentage'] = (shopee_sales_data['discount'] /  
                                                (shopee_sales_data['price_actual'] + 1e-6)) * 100  
```

---

### Marketing Data: Ensure Numeric Columns are Correctly Formatted
Convert specific columns to numeric format to facilitate calculations.

```python
for col in ['channel_expenditure', 'channel_visitors', 'channel_sales',  
            'conversion_rate', 'average_order_value', 'total_revenue',  
            'click_through_rate', 'bounce_rate', 'customer_retention_rate']:  
    if col in marketing_data.columns:  
        marketing_data[col] = pd.to_numeric(marketing_data[col], errors='coerce')  
```

---

## Step 2.4 Verify Data Cleaning and Preparation

### Check for Remaining Missing Values
Display the count of missing values in each dataset to confirm successful cleaning.

```python
print("Remaining Missing Values After Cleaning:\n")  
print("Customer Data Missing Values:\n", customer_data.isnull().sum())  
print("\nProducts Data Missing Values:\n", products_data.isnull().sum())  
print("\nShopee Sales Data Missing Values:\n", shopee_sales_data.isnull().sum())  
print("\nCampaign Data Missing Values:\n", campaign_data.isnull().sum())  
print("\nOrders Data Missing Values:\n", orders_data.isnull().sum())  
print("\nMarketing Data Missing Values:\n", marketing_data.isnull().sum())  
```

### Preview Cleaned Datasets
Print samples of the cleaned datasets to verify that the preprocessing steps have been applied correctly.

```python
print("\nCleaned Customer Data Sample:\n", customer_data.head())  
print("\nCleaned Orders Data Sample:\n", orders_data.head())  
print("\nCleaned Products Data Sample:\n", products_data.head())  
print("\nCleaned Shopee Sales Data Sample:\n", shopee_sales_data.head())  
print("\nCleaned Campaign Data Sample:\n", campaign_data.head())  
print("\nCleaned Marketing Data Sample:\n", marketing_data.head())  
```

# 3. Calculating Customer Monthly Churn Rate

## Load and Prepare Data
- We load the `orders.csv` data and parse the `order_time` column as a datetime object for accurate date manipulations.
- We extract the month from `order_time` as a period (Year-Month) to facilitate monthly analyses.

```python
import pandas as pd  
import matplotlib.pyplot as plt  
from datetime import datetime  
import seaborn as sns  

orders = pd.read_csv('../Cleaned_Datasets/orders.csv')  
orders['order_time'] = pd.to_datetime(orders['order_time'], errors='coerce')  
orders['order_month'] = orders['order_time'].dt.to_period('M')  
```

---

## Step 3.1 Identify the First Purchase Month for Each Customer
- **First Purchase Month**: We calculate the first purchase month for each customer by grouping the orders data by `customer_id` and finding the minimum order date (`order_time`).
- The result is a series where each customer ID maps to their first purchase month.

```python
first_purchase = orders.groupby('customer_id')['order_time'].min().dt.to_period('M')  
orders['first_purchase_month'] = orders['customer_id'].map(first_purchase)  
```

---

## Step 3.2 Define a Function to Check Customer Activity in a Given Month
- **Function `is_active_in_month`**: This function checks if a customer was active (i.e., placed an order) within a specific month, considering a cutoff period of 60 days.
  - **Parameters**: Takes in `customer_id`, `month`, `orders` dataset, and `cutoff_days`.
  - **Cutoff Date**: Calculated by subtracting `cutoff_days` from the month.
  - The function returns `'Active'` if the customer has placed an order within the cutoff period and `'Not Yet Customer'` if no orders were found.

```python
def is_active_in_month(customer_id, month, orders, cutoff_days=60):  
    cutoff_date = month.to_timestamp() - pd.Timedelta(days=cutoff_days)  
    start_of_next_month = (month + 1).to_timestamp()  

    customer_orders = orders[  
        (orders['customer_id'] == customer_id) &  
        (orders['order_time'] >= cutoff_date) &  
        (orders['order_time'] < start_of_next_month)  
    ]  

    return 'Not Yet Customer' if customer_orders.empty else 'Active'  
```
---

## Step 3.3 Initialize Monthly Churn Rate Calculation
- **Dictionary `monthly_churn_rates`**: Stores churn rates for each month in a dictionary format, where keys are months, and values are churn rates.
- We extract a sorted list of unique months in `order_month` to iterate over each month in chronological order.

```python
monthly_churn_rates = {}  
months = sorted(orders['order_month'].unique())  
```

---

## Step 3.4 Calculate Churn Rate for Each Month
- For each month (starting from the second month):
  - **Previous and Current Month**: Define the previous and current months for comparison.
  - **Active Customers in Previous and Current Month**:
    - Track customers who were active in the previous and current months.
    - For each `customer_id`, check if the customer was active in both the previous and current month using the `is_active_in_month` function.
  - **Churn Calculation**:
    - Calculate churn rate as the percentage of customers who were active in the previous month but not in the current month.
    - Store the churn rate for the current month in `monthly_churn_rates`.

```python
for i in range(1, len(months)):  
    prev_month = months[i - 1]  
    current_month = months[i]  

    active_prev_month = set()  
    active_current_month = set()  

    for customer_id, cohort_month in first_purchase.items():  
        if cohort_month <= prev_month:  
            if is_active_in_month(customer_id, prev_month, orders) == 'Active':  
                active_prev_month.add(customer_id)  
            if is_active_in_month(customer_id, current_month, orders) == 'Active':  
                active_current_month.add(customer_id)  

    lost_customers = len(active_prev_month - active_current_month)  
    churn_rate = (lost_customers / len(active_prev_month) * 100) if len(active_prev_month) > 0 else 0  
    monthly_churn_rates[current_month.strftime('%Y-%m')] = churn_rate  

    if prev_month.strftime('%Y-%m') == '2023-02' or current_month.strftime('%Y-%m') == '2023-02':  
        print(f"February Check - Active in February: {active_prev_month}, Active in March: {active_current_month}")  
    if prev_month.strftime('%Y-%m') == '2023-03' or current_month.strftime('%Y-%m') == '2023-03':  
        print(f"March Check - Active in March: {active_prev_month}, Active in April: {active_current_month}")  
```

---

## Step 3.5 Display and Visualize Monthly Churn Rates
- **Display Churn Rates**: Print the dictionary `monthly_churn_rates` to view calculated churn rates for each month.
- **Visualization**: Plot a bar chart of monthly churn rates using a viridis color palette, with labels on each bar for clarity.

```python
print("Monthly Churn Rates:", monthly_churn_rates)  

colors = sns.color_palette("viridis", len(monthly_churn_rates))  

plt.figure(figsize=(12, 6))  
bars = plt.bar(monthly_churn_rates.keys(), monthly_churn_rates.values(), color=colors)  
plt.xlabel('Month')  
plt.ylabel('Churn Rate (%)')  
plt.title('Monthly Customer Churn Rates', fontsize=16, fontweight='bold')  
plt.xticks(rotation=45)  

for bar in bars:  
    yval = bar.get_height()  
    plt.text(bar.get_x() + bar.get_width() / 2, yval + 0.1, f'{yval:.2f}%', ha='center', va='bottom')  

plt.tight_layout()  
plt.title("Monthly Customer Churn Rates", fontsize=18, fontweight='bold')  
plt.show()  
```
<img width="909" alt="image" src="https://github.com/user-attachments/assets/f780d187-16be-47a5-8d93-60c559253d40">

![image](https://github.com/user-attachments/assets/14096445-f3f3-45f0-8dfd-403caea180da)

---

## Step 3.6 Verification Code to Identify and Analyze Months with 0% Customer Churn Rate

In this step, we add verification code to identify months with a 0% churn rate and analyze possible reasons for it. This allows us to understand customer retention patterns more effectively.

### Purpose:
- Identify months where the churn rate is exactly 0%.
- Display a limited list of active customers in both the previous and current months (up to 10 customers) for a concise view.
- Determine and explain why the churn rate is 0%:
  - If there were no active customers in the previous month, the churn rate is naturally 0%.
  - If all previously active customers remained active in the current month, this also results in a 0% churn rate.

### Code Explanation:

- **Initialize the Verification List**: `months_to_verify` contains all unique months from the `orders` dataset, sorted chronologically.
- **Loop Through Months**: We start from the second month in the list to allow comparison with the previous month.
  - For each month:
    - Track customers who were active in both the previous and current months.
    - Calculate churn rate by checking the number of customers lost from the previous to the current month.
    - If churn rate is 0%, limit the output to display only the first 10 customer IDs for clarity.
    - Display the reason for 0% churn rate based on whether any customers were active in the previous month or if all were retained.

```python
months_to_verify = sorted(orders['order_month'].unique())  

for i in range(1, len(months_to_verify)):  
    prev_month = months_to_verify[i - 1]  
    current_month = months_to_verify[i]  

    active_prev_month = set()  
    active_current_month = set()  
    
    for customer_id in orders['customer_id'].unique():  
        if is_active_in_month(customer_id, prev_month, orders) == 'Active':  
            active_prev_month.add(customer_id)  
        if is_active_in_month(customer_id, current_month, orders) == 'Active':  
            active_current_month.add(customer_id)  
    
    lost_customers = active_prev_month - active_current_month  
    churn_rate = (len(lost_customers) / len(active_prev_month) * 100) if len(active_prev_month) > 0 else 0
    
    if churn_rate == 0:  
        active_prev_month_limited = sorted([int(x) for x in active_prev_month])[:10]  
        active_current_month_limited = sorted([int(x) for x in active_current_month])[:10]  

        print(f"Month: {current_month} has a churn rate of 0.0%")  
        print(f"Active in Previous Month ({prev_month}): {active_prev_month_limited}...")  
        print(f"Active in Current Month ({current_month}): {active_current_month_limited}...")  
        
        if len(active_prev_month) == 0:  
            print("Reason: No active customers in the previous month.")  
        else:  
            print("Reason: All previously active customers remained active in the current month.")  
        
        print()  
```

<img width="757" alt="image" src="https://github.com/user-attachments/assets/ba36f44a-bc88-44df-8b91-40851b61c975">

---

## Analysis of Monthly Customer Churn Rates

### How to Calculate Monthly Customer Churn Rates?

The code calculates the **monthly churn rate** by following a structured approach that defines customer activity and measures the loss of monthly retention. Here’s a breakdown of the logic used:

1. **Identify Each Customer's First Purchase Month**:
   - The code begins by determining the first purchase month for each customer. This is essential as it defines the starting point (or cohort month) for tracking a customer's future activity.
   - The `first_purchase_month` for each customer is identified by grouping the dataset by `customer_id` and finding the minimum order date.

2. **Define Customer Activity Status by Month**:
   - To calculate the churn rate, it's important to determine if a customer is "Active" in each month. A customer is considered **active** in a given month if they made at least one purchase within a certain period defined by the **cutoff days**.
   - The `is_active_in_month` function checks whether each customer has made a purchase within a backtracked cutoff period (60 days) leading up to the end of the month. This accounts for recent purchases that indicate engagement.
   - If a customer made a purchase in this cutoff period, they are marked as "Active"; otherwise, they are labeled as "Not Yet Customer" if they have no prior purchases.

3. **Calculate Monthly Churn Rate**:
   - The code calculates churn by iterating through each month, tracking customers who were active in the previous month but did not make any purchases in the current month.
   - The churn rate for each month is calculated with the formula:
   
     Churn Rate = (Lost Customers / Active Customers in Previous Month) * 100
     
     where "Lost Customers" represents the customers who were active in the previous month but did not remain active in the current month.

4. **Verification for Months with 0% Churn**:
   - The code includes specific checks for months with a 0% churn rate. In these cases, it prints a confirmation message with the list of active customers in the previous and current months.
   - For February and March, the 0% churn rate is due to the fact that **all previously active customers remained active in the following month**, showing complete retention.

5. **Visualization**:
   - Monthly churn rates are stored in a dictionary and visualized as a bar chart, where each bar represents a month’s churn rate.

---

### General Observations

The churn rates across months reveal patterns of customer retention and disengagement, providing insights into periods of strong retention and higher customer loss.

1. **Stable Retention in Early Months**:
   - From February to June 2019, churn rates are relatively low, fluctuating between 0% and 6%. This suggests stable retention and effective initial engagement strategies that keep customers active in the early months.

2. **High Churn in August and September**:
   - August and September show a significant spike in churn rates, reaching 10.04% in August and 27.88% in September. This indicates a period of increased customer disengagement, which could be due to seasonal factors, a drop in promotions, or unmet customer expectations.

3. **Improved Retention in October and November**:
   - Churn rates drop sharply in October (2.41%) and remain stable in November (5.12%), indicating successful re-engagement efforts or an increase in customer engagement activities that have managed to retain customers effectively.

4. **Churn Increase in December**:
   - In December, churn rises to 8.66%, possibly due to the holiday season, where spending behaviors and engagement patterns shift. This end-of-year churn increase highlights a seasonal challenge that may require specific strategies to retain customers.

---

### Key Insights

1. **Effective Early Retention**:
   - Low churn rates in the first half of the year (February-June) demonstrate effective engagement, indicating that the company’s initial retention strategies are performing well in maintaining customer activity.

2. **Churn Spikes in Late Summer/Early Fall**:
   - The sharp increase in churn during August and September signals a potential issue with mid-year engagement. This period likely requires targeted strategies to sustain customer interest after the initial acquisition period.

3. **Re-Engagement Success in Fall**:
   - The reduction in churn in October and November suggests effective re-engagement tactics, which could include timely promotions or improved retention efforts that draw previously inactive customers back.

4. **Seasonal Churn Challenges in December**:
   - December’s increased churn rate indicates a potential impact from seasonal factors, underscoring the need for holiday-specific strategies to counteract seasonal disengagement.

---

## Recommendations for Further Action

To address the observed patterns and improve retention, here are targeted recommendations prioritized for maximum impact:

1. **Launch Mid-Year Engagement Campaigns (High Priority)**:
   - **Objective**: Reduce the high churn rates observed in August and September by re-engaging customers who may lose interest mid-year.
   - **Action**: Implement engagement campaigns with personalized discounts, loyalty points, or exclusive offers during this period. For instance, a "Back-to-School" or "End of Summer" sale could stimulate interest and maintain engagement.
   - **Priority**: High — focusing on high-churn months is essential to stabilize retention and prevent significant customer drop-offs.

2. **Develop a Loyalty Program (High Priority)**:
   - **Objective**: Encourage continuous engagement and reward loyal customers.
   - **Action**: Establish a structured loyalty program that rewards consistent activity, offering points, discounts, or early access to sales based on the frequency and duration of customer engagement.
   - **Priority**: High — a loyalty program fosters long-term engagement and builds brand loyalty, reducing the likelihood of customers disengaging.

3. **Collect Customer Feedback Post-Purchase (Medium Priority)**:
   - **Objective**: Gain insights into customer motivations and identify reasons for disengagement during high-churn periods.
   - **Action**: Conduct post-purchase surveys to gather feedback on product satisfaction, engagement, and retention. Use this data to refine retention strategies and address specific customer pain points.
   - **Priority**: Medium — understanding customer needs and preferences will help the company tailor its offerings, improving retention.

4. **Implement Personalized Re-Engagement Campaigns (Medium Priority)**:
   - **Objective**: Target inactive customers with personalized offers to prevent churn.
   - **Action**: Based on customer purchase history, implement re-engagement campaigns to offer relevant products or exclusive discounts to inactive customers. For example, if a customer hasn’t purchased in 30 days, send personalized recommendations or a special promotion to bring them back.
   - **Priority**: Medium — personalization enhances relevance, increasing the likelihood of re-engaging inactive customers.

5. **Optimize Communication Channels for Retention (Foundational)**:
   - **Objective**: Ensure effective customer engagement across various platforms.
   - **Action**: Experiment with different communication channels (email, SMS, push notifications) and messaging frequencies to identify the most effective means of maintaining customer interest without overwhelming them.
   - **Priority**: Foundational — optimizing communication ensures timely and relevant updates, reinforcing engagement and reducing churn.

6. **Adapt Retention Strategy for Seasonal Patterns (Foundational)**:
   - **Objective**: Address seasonal churn challenges, especially during the holiday season.
   - **Action**: Analyze seasonal trends and implement tailored promotions or exclusive holiday offers during high-churn periods (e.g., December). By aligning campaigns with seasonal demand, the company can retain customers during critical times.
   - **Priority**: Foundational — addressing seasonal shifts helps sustain engagement, reducing churn during known high-risk periods.

Implementing these recommendations will address the specific churn issues highlighted in the analysis. By focusing on personalized engagement, loyalty incentives, and seasonal adjustments, the company can strengthen retention, foster long-term loyalty, and reduce monthly churn rates across customer cohorts.

---

# 4. Comprehensive Analysis of Customer Retention Rates

# 4.1 Analyzing Monthly Customer Retention Rates

In this step, we analyze monthly retention rates using a cohort analysis. This approach helps us understand customer retention trends by tracking each customer's purchase behavior from their first purchase month.

## Step 1: Convert 'order_time' to datetime format
To facilitate date-based analysis, we first ensure that the `order_time` column in `orders_data` is in datetime format. This conversion allows us to extract specific date components like the month for analysis.

```python
orders_data['order_time'] = pd.to_datetime(orders_data['order_time'], errors='coerce')  
```

---

## Step 2: Cohort Analysis for Monthly Retention Rates

### Extract Month for Cohort Analysis
We extract the month from each `order_time` to create a new column, `order_month`. This helps us analyze customer purchases on a monthly basis, grouping all orders within the same month together.

```python
orders_data['order_month'] = orders_data['order_time'].dt.to_period('M')  
```

### Identify the First Purchase Month for Each Customer
To establish the first purchase month, we group `orders_data` by `customer_id` and select the earliest `order_month` for each customer. This month represents the cohort (initial entry point) for each customer.

```python
first_purchase = orders_data.groupby('customer_id')['order_month'].min()  
orders_data = orders_data.join(first_purchase.rename('first_purchase'), on='customer_id')  
```

### Remove Duplicates to Ensure Unique Monthly Counts
To ensure accurate monthly retention rates, we remove duplicates based on `customer_id` and `order_month`. This step ensures each customer is only counted once per month.

```python
orders_data_unique = orders_data.drop_duplicates(subset=['customer_id', 'order_month'])  
```

---

## Step 3: Calculate Monthly Retention by Cohort

### Group by Cohort and Month
We calculate monthly retention by grouping `orders_data_unique` by `first_purchase` (the cohort) and `order_month`. Counting unique customers in each group results in `cohort_counts`, a DataFrame where each row represents a cohort, and each column shows the count of unique customers making purchases in each month.

```python
cohort_counts = orders_data_unique.groupby(['first_purchase', 'order_month']).size().unstack(fill_value=0)  
```

### Calculate Initial Cohort Sizes
To calculate retention rates, we first need the initial size of each cohort. We compute this by selecting the first non-zero value in each row of `cohort_counts`, which represents the number of unique customers in each cohort’s first purchase month.

```python
cohort_sizes = cohort_counts.apply(lambda x: x[x > 0].iloc[0] if x[x > 0].any() else 0, axis=1)  
```

### Calculate Retention Rates
Retention rates are calculated by dividing each month’s customer count by the cohort's initial size. This provides a monthly retention rate indicating the percentage of customers from each cohort who made repeat purchases over time.

```python
retention = cohort_counts.divide(cohort_sizes, axis=0).fillna(0)  
```

---

## Step 4: Visualize Retention Rates Using a Heatmap

### Heatmap Visualization
We visualize retention rates with a heatmap to show how each cohort (first purchase month) retains customers in subsequent months. The heatmap represents retention rates as percentages, where warmer colors (e.g., yellow) indicate higher retention rates and cooler colors (e.g., blue) represent lower retention rates.

```python
plt.figure(figsize=(12, 8))  
sns.heatmap(retention, annot=True, fmt=".0%", cmap="YlGnBu")  
plt.title("Monthly Customer Retention Rates", fontsize=14, fontweight='bold')  
plt.xlabel("Month of Repeat Purchase")  
plt.ylabel("Cohort (First Purchase Month)")  
plt.show()  
```
![image](https://github.com/user-attachments/assets/c84d274c-fd25-44bd-a863-86d30ceae77e)

---

## Analysis of Monthly Customer Retention Rates

The heatmap visualization displays the monthly retention rates for different customer cohorts, defined by the month of their first purchase. Each row represents a unique cohort based on the first purchase month (from January 2019 to December 2019), and each column represents subsequent months in which these customers made repeat purchases. The retention rates, expressed as percentages, indicate the proportion of customers from each cohort who returned in subsequent months.

### Why Analyzing First Purchase Cohorts is Important

Analyzing first purchase cohorts provides valuable insights into customer retention trends over time. By grouping customers based on the month of their first purchase, we can track how effectively the retention strategy encourages repeat engagement in subsequent months. Cohort analysis helps identify patterns in customer behavior, uncover issues with long-term loyalty, and evaluate the effectiveness of retention efforts. Additionally, this approach highlights whether specific months or marketing campaigns are more successful at attracting and retaining customers, allowing for targeted improvements in retention strategies.

### General Observations
1. **Initial Cohort Engagement**: The first month after the initial purchase typically shows a strong retention rate only in specific cohorts, such as January 2019 (72%), July 2019 (85%), and August 2019 (100%). However, even in these cohorts, the retention rate tends to decrease over time, indicating diminishing engagement as the months progress.
2. **Cohort Retention Decay**: As time progresses, there is a clear decay in retention rates across cohorts. For example, the January 2019 cohort starts with a 72% retention rate in February 2019, which gradually declines to 44% by December 2019.
3. **Low Retention for Later Cohorts**: Later cohorts (e.g., from September 2019 onward) display lower retention rates. For instance, the retention rate for the September 2019 cohort drops to 0% in October and remains at 0% in both November and December 2019.

### Key Insights
1. **Early Cohorts Show Strong Initial Retention**: Cohorts such as January, February, and March 2019 maintain relatively higher retention rates over a few months. For instance, the March 2019 cohort maintains a reasonable retention rate of 51% even three months after the initial purchase. Similarly, the February 2019 cohort maintains a reasonable rate of 55% even four months after the initial purchase.
2. **Retention Drops Rapidly Over Time**: Across all cohorts, there is a noticeable decline in retention rates within a few months. This suggests that while customers initially engage with repeat purchases, maintaining engagement becomes challenging over longer periods.
3. **Retention Stability for August 2019 Cohort**: The August 2019 cohort demonstrates unique retention patterns, maintaining an exceptionally high retention rate of 100% in both the first and second months following initial purchase. By year-end, the cohort still sustains a retention rate of 33-44%. These trends suggest that specific factors associated with August 2019 may have positively influenced customer retention during these months, possibly due to targeted marketing efforts, seasonal effects, or unique product offerings. Further analysis could uncover the key drivers of this enhanced retention performance.
4. **Challenges in Retaining Later Cohorts**: The retention rates for cohorts starting from September 2019 are particularly low, with most rates falling to 0% within a few months. This drop could imply seasonal trends, diminishing customer interest, or issues with the retention strategy.

---

## Summary of Effectiveness of Current Retention Strategy

The current retention strategy appears **partially effective** but lacks long-term engagement capabilities. While initial retention rates for some early cohorts are relatively strong, there is a significant decline within a few months, with some cohorts showing retention rates as low as 0% just a few months after their initial purchase. This trend indicates that the retention strategy may successfully attract customers initially but struggles to maintain their interest over time.

- **Effective Elements**: The strategy is effective in engaging customers initially, as seen with high retention rates within the first few months (e.g., 72% -73% for January 2019). This suggests that initial promotions, onboarding, or first-purchase incentives are working well.
- **Ineffective Elements**: The rapid decline in retention across most cohorts implies that the strategy is not fostering long-term loyalty or repeat purchases beyond a few months. Additionally, the very low retention rates for later cohorts indicate that the strategy may not be adapting effectively to changing customer needs or seasonal demands.

---

## Recommendations for Further Action

To improve long-term retention and address the observed issues, the following recommendations are proposed, with each strategy prioritized to maximize impact:

1. **Implement a Personalized Engagement Strategy (High Priority)**:
   - **Objective**: Enhance customer experience by tailoring engagement to individual preferences, behaviors, and demographics.
   - **Approach**:
     - Analyze characteristics of cohorts with higher retention rates (e.g., January 2019, July 2019, August 2019) to identify factors contributing to repeat purchases.
     - Segment customers based on factors such as purchasing frequency, product preferences, age group, and demographics, and create customized marketing messages that resonate with each segment.
     - Offer personalized recommendations, reminders, and exclusive promotions based on customer history. For instance, send tailored follow-up messages featuring complementary products or recommend items based on past purchases to increase relevance and engagement.
   - **Implementation**:
     - Use a customer relationship management (CRM) system or data analytics platform to track and segment customer data. Automated workflows can then deliver personalized content and offers to each segment.
     - Regularly monitor the engagement rates of each personalized campaign to assess its impact on retention and make iterative improvements.

2. **Introduce a Loyalty Program (High Priority)**:
   - **Objective**: Encourage repeat purchases by rewarding customers for their continued engagement and loyalty.
   - **Approach**:
     - Design a tiered loyalty program that offers points for each purchase, allowing customers to accumulate rewards over time. Points can be redeemed for discounts, exclusive offers, or other benefits.
     - Structure the program to incentivize monthly engagement, with additional benefits for milestones such as the third, sixth, or twelfth month of repeat purchases.
     - Consider offering exclusive early access to new products, special discounts on birthdays, or VIP benefits for higher-tier customers to foster a sense of exclusivity.
   - **Implementation**:
     - Launch the loyalty program with a targeted email and social media campaign to create awareness among existing customers. Include a clear explanation of the benefits and how customers can participate.
     - Track key performance indicators (KPIs) such as loyalty program enrollment, average order frequency, and retention rates within loyalty program tiers to evaluate effectiveness. Periodically adjust rewards based on customer preferences and feedback.

3. **Conduct Post-Purchase Follow-Ups (Medium Priority)**:
   - **Objective**: Reinforce customer relationships and encourage repeat purchases by engaging customers after each transaction.
   - **Approach**:
     - Set up automated post-purchase emails to thank customers, request feedback, and offer recommendations for related products. Personalize these messages with the customer’s name and relevant purchase details to add a personal touch.
     - Schedule follow-up emails at regular intervals after a purchase (e.g., two weeks and one month later) to maintain engagement. Include discount codes or loyalty points in these follow-ups as an incentive for additional purchases.
     - Consider using SMS or in-app notifications for more immediate engagement, especially for high-value customers or those who haven’t returned within a specified time.
   - **Implementation**:
     - Integrate post-purchase follow-up workflows into the CRM or email marketing platform, ensuring that each touchpoint is automated for efficiency.
     - Monitor open and click-through rates on post-purchase communications to identify which messages are most effective at driving retention. Use this data to refine follow-up content and optimize timing.

4. **Experiment with Customer Reactivation Campaigns (Medium Priority)**:
   - **Objective**: Win back inactive customers by offering incentives that encourage them to make repeat purchases.
   - **Approach**:
     - Create targeted reactivation campaigns for customers who have not engaged within a specified period, such as three or six months. Offer discounts, exclusive promotions, or bundled deals as incentives to return.
     - Segment inactive customers based on previous purchase history, last engagement date, or total lifetime value. Tailor the messaging to reflect the customer's previous relationship with the brand.
     - Use language that emphasizes a sense of missed opportunity, such as “We miss you!” or “Come back for exclusive offers,” to make the message more compelling.
   - **Implementation**:
     - Schedule reactivation campaigns periodically and test different incentives (e.g., percentage discounts versus free shipping) to determine which offer yields the highest re-engagement rate.
     - Track the success of reactivation efforts by measuring conversion rates, revenue from reactivated customers, and subsequent retention rates. Use these insights to continuously refine reactivation strategies.

5. **Analyze Seasonality and Adjust Marketing for Later Cohorts (Medium Priority)**:
   - **Objective**: Enhance retention strategies by aligning marketing efforts with seasonal trends and customer behaviors specific to certain times of the year.
   - **Approach**:
     - Examine retention trends across cohorts to identify potential seasonal variations. For example, lower retention in cohorts starting from September 2019 may indicate a need for holiday-specific engagement strategies in later months.
     - Develop seasonal marketing campaigns tailored to each cohort’s unique characteristics and the time of year. For instance, holiday promotions or back-to-school offers may resonate more with certain cohorts.
     - Consider implementing a proactive marketing strategy that begins before anticipated drop-off periods, with special discounts, holiday bundles, or exclusive offers timed to coincide with known retention declines.
   - **Implementation**:
     - Set up seasonal campaigns in advance to ensure they are timely and relevant to customer needs. Utilize data from previous seasonal trends to optimize campaign timing and messaging.
     - Evaluate each seasonal campaign’s impact on retention rates and use the findings to improve future seasonal marketing efforts. Continuously adjust campaigns based on customer feedback and engagement data.

6. **Invest in Product Quality and Customer Service (Foundational)**:
   - **Objective**: Ensure that every customer interaction is positive, as excellent product quality and customer support can indirectly contribute to retention.
   - **Approach**:
     - Conduct regular quality checks and customer satisfaction surveys to identify any issues with product quality or delivery. Address negative feedback promptly to demonstrate a commitment to customer satisfaction.
     - Offer responsive and accessible customer support options, such as live chat, email support, and self-service resources, to assist customers throughout their purchasing journey.
     - Train customer support teams to prioritize customer retention by following up on resolved issues, offering discounts or apologies as necessary, and maintaining a professional, helpful demeanor.
   - **Implementation**:
     - Establish a feedback loop between customer service and the product team to address frequently reported issues and make improvements.
     - Monitor customer satisfaction metrics, such as Net Promoter Score (NPS) and customer reviews, to assess how product quality and customer service impact retention. Aim to maintain high satisfaction scores, as this contributes to long-term customer loyalty.

These recommendations aim to address both short-term and long-term retention challenges. By prioritizing personalized engagement and loyalty incentives, the business can foster sustained customer interest and improve monthly retention rates across cohorts.

---

# 4.2 Analyzing Customer Retention Rates by Age

In this step, we examine customer retention rates across different age groups. By grouping customers by age and calculating retention rates for each group, we can gain insights into how customer loyalty varies by age demographics.

## Step 1: Load Customer Data
First, we load the `customer_data` dataset, which includes details about each customer, including their age. This data will be used to assign each customer to an age group.

```python
import pandas as pd  
import matplotlib.pyplot as plt  
import seaborn as sns  
import math  

customer_data = pd.read_csv('../Cleaned_Datasets/customers_sg.csv')  
```

---

## Step 2: Define Age Groups
We define age bins and labels to categorize customers into different age groups. This helps segment customers by age for cohort analysis.

```python
age_bins = [0, 18, 24, 34, 44, 54, 64, 100]  
age_labels = ['Under 18', '18-24', '25-34', '35-44', '45-54', '55-64', '65+']  

customer_data['age_group'] = pd.cut(customer_data['age'], bins=age_bins, labels=age_labels, right=False)  
```
---

## Step 3: Merge Age Group Data with Orders Data
We merge the age group data from `customer_data` into `orders_data` using `customer_id` as the key. This adds the `age_group` column to `orders_data`, enabling us to analyze retention rates by age group.

```python
orders_data = pd.merge(orders_data, customer_data[['customer_id', 'age_group']], on='customer_id', how='left')  
```

---

## Step 4: Prepare Data for Visualization
To ensure a consistent order in the visualization, we set `age_group` as a categorical variable in the desired order. We also filter `age_labels` to include only age groups present in `orders_data`.

```python
orders_data['age_group'] = pd.Categorical(orders_data['age_group'], categories=age_labels, ordered=True)  
orders_data = orders_data.sort_values(by='age_group')  
unique_age_groups = [group for group in age_labels if group in orders_data['age_group'].unique()]  
```

---

## Step 5: Set Up Subplots for Retention Rate Heatmaps
To display retention rates for each age group, we set up a subplot grid with two columns per row. The number of rows is determined based on the number of unique age groups, and we flatten the grid for easy indexing.

```python
num_groups = len(unique_age_groups)  
rows = math.ceil(num_groups / 2)  

fig, axes = plt.subplots(rows, 2, figsize=(20, rows * 6))  
axes = axes.flatten()  
```

---

## Step 6: Calculate and Plot Retention Rates for Each Age Group
For each age group:
- Filter orders to include only customers within the current age group.
- Calculate retention rates by cohort by grouping data by `first_purchase` and `order_month`.
- Calculate cohort sizes to establish initial customer counts for each cohort.
- Calculate retention rates as the percentage of customers in each cohort who made repeat purchases in subsequent months.
- Plot a heatmap showing retention rates for the current age group.

```python
for i, group in enumerate(unique_age_groups):  
    group_orders = orders_data[orders_data['age_group'] == group]  

    cohort_counts = group_orders.drop_duplicates(subset=['customer_id', 'order_month']).groupby(['first_purchase', 'order_month']).size().unstack(fill_value=0)  
    cohort_sizes = cohort_counts.apply(lambda x: x[x > 0].iloc[0] if x[x > 0].any() else 0, axis=1)  
    retention = cohort_counts.divide(cohort_sizes, axis=0).fillna(0)  

    sns.heatmap(retention, annot=True, fmt=".0%", cmap="coolwarm", ax=axes[i])  
    axes[i].set_title(f"Retention Rates by Age Group: {group}", fontsize=14, fontweight='bold')  
    axes[i].set_xlabel("Month of Repeat Purchase")  
    axes[i].set_ylabel("Cohort (First Purchase Month)")  
```

---

## Step 7: Hide Unused Subplots and Add Title
If there is an odd number of age groups, some subplots may remain unused. We hide these unused subplots and add a main title for the entire plot.

```python
for j in range(i + 1, len(axes)):  
    fig.delaxes(axes[j])  

plt.suptitle("Retention Rates by Age", fontsize=25, fontweight='bold', y=1)  
plt.subplots_adjust(top=0.3)  
plt.tight_layout()  
plt.show()  
```

![image](https://github.com/user-attachments/assets/cd528b9c-5b3f-4e61-b3a3-5f3cc2776dc7)

---

## Analysis of Retention Rates Based on Age

The heatmaps represent retention rates segmented by age group, illustrating the likelihood of repeat purchases for each cohort over time. The x-axis represents the months after the first purchase, while the y-axis shows the initial purchase month for each cohort. The color intensity highlights the retention rate, with darker colors representing higher retention. This visualization reveals age-specific trends, providing insights into each age group's engagement patterns.

---

### General Observations

1. **Under 18 Age Group**:
   - **Retention Patterns**: There is a strong initial retention rates for each cohort in the first month. This indicates that new customers in this age group are initially engaged and likely to make repeat purchases in the month following their first purchase.  However, there is a notable decline in retention rates as months progress. For example, for the March 2019 cohort, retention drops from 100% in the first month after their initial purchase to 50% in the second month and continues to decline rapidly, reaching 0% by September 2019 and remaining at that level through the end of the year. Additionally, retention varies significantly across cohorts. Some cohorts, like January 2019 and February 2019, maintain relatively higher retention rates, while others, such as March 2019 and May 2019, drop quickly to 0%, indicating a lack of long-term engagement in certain groups.
   - **Long-Term Retention**: There is a general trend of diminishing retention rates over time. For several cohorts, retention falls to 0% after a few months, especially for those starting later in the year, like March 2019 and May 2019. This suggests that customers in this age group struggle with long-term engagement and are less likely to make repeat purchases after a few months. Additionally, the cohorts from the beginning of the year (e.g., January 2019) exhibit slightly better long-term retention than later cohorts, though this still declines significantly over time. This could indicate seasonal purchasing behaviors or marketing campaigns that were more effective earlier in the year.
   - **Interpretation**: Since the initial retention of this age group is high but declines sharply, the business might benefit from implementing strategies to maintain engagement beyond the first few months. Loyalty programs, personalized offers, or reminder notifications could encourage repeat purchases. Besides, considering the varying retention rates across cohorts, it would be useful to analyze the effectiveness of any campaigns or engagement strategies employed at different times of the year. Identifying successful practices from high-retention cohorts like January 2019 could provide insights to replicate in future campaigns.

2. **18-24 Age Group**:
   - **Retention Patterns**: Retention for this age group is relatively strong in the initial months, particularly for cohorts that made their first purchase early in the year. The January 2019 cohort begins with 73% retention after in the first month after initial purchase, maintaining around 70% for the next few months, showing a steady but gradual decline. Similar patterns are observed in the February and March cohorts, though they decline slightly faster.
   - **Long-Term Retention**: By June to October 2019, retention rates continue to decrease gradually, with most cohorts stabilizing at around 30-45%. For example, the March cohort reaches 32% by October 2019, indicating a consistent drop-off over time. Retention rates decline even further toward the end of the year, with most cohorts dropping to around 0-20% in November and December.
   - **Interpretation**: This age group likely needs a mix of engaging content and value-driven incentives to sustain interest beyond the first few months, as engagement drops off without substantial long-term reinforcement.

3. **25-34 Age Group**:
   - **Retention Patterns**: The January 2019 cohort shows high retention in the initial months, with retention rates starting at 77% and remaining around 75-79% through March, April, and May. This reflects strong initial engagement. Other cohorts show a gradual decrease in retention over time, but still maintain moderate rates for a few months after the first purchase. For instance, the May 2019 cohort retains around 39-44% in the following months of June and July.
   - **Long-Term Retention**: Retention rates tend to decrease gradually over time. For instance, the January cohort stabilizes around 57% by **July and August**, while later cohorts have lower long-term retention, often between 30-40%. This indicates that customers in this age group may initially engage well but gradually reduce repeat purchases over time.
   - **Interpretation**: Customers in this age group appear to find value in the offerings, suggesting that a tailored long-term retention strategy could leverage their initial interest to foster loyalty and repeat engagement. 

4. **35-44 Age Group**:
   - **Retention Patterns**: Across multiple cohorts, initial retention remains high in the initial month of each cohort's purchase. However, by the second and third months, retention rates start declining noticeably. For example, The February 2019 cohort drops to 55% in March and further declines to 49% in April, while the March 2019 cohort retains 47% in April before continuing to decrease. This trend shows a consistent pattern of high engagement initially, followed by a gradual but steady decline over time.
   - **Long-Term Retention**: Retention rates remain relatively low in the long term, with some months showing 0% retention in later stages. The occasional increase (such as the October 2019 cohort) suggests possible seasonal or campaign-driven engagement.
   - **Interpretation**: This age group demonstrates an initial willingness to re-engage but experiences a significant drop-off after the first few months. Loyalty-building efforts might be effective if applied soon after the initial purchase to maintain engagement, as long-term retention tends to be lower without ongoing initiatives.

5. **45-54 Age Group**:
   - **Retention Patterns**: This age group displays a strong initial retention rate, with retention beginning to drop off around the three after the first initial purchase. However, the decline is less steep, with several cohorts retaining around 35-50% by later months.
   - **Long-Term Retention**: Long-term retention rates taper off, with most cohorts, like June 2019, dropping to around 17% by October 2019. However, a few cohorts, such as July 2019 and August 2019, continue to maintain higher retention rates, ranging from 60% to 100% in the later months. The August 2019 cohorts show notably high retention (100%) through several months, suggesting specific factors—such as campaigns or seasonal trends—that may have influenced their engagement.
   - **Interpretation**: The retention pattern indicates that the this age group has moderate loyalty, with consistent engagement in the early months. However, retention gradually declines over time. This demographic may respond well to targeted loyalty initiatives, especially as engagement levels start to stabilize. Offering exclusive content, loyalty rewards, or periodic re-engagement campaigns could help boost retention in the long term.

6. **55-64 Age Group**:
   - **Retention Patterns**: Initial retention is high but experiences a steady decline over the following months. For example, the January 2019 cohort retains around 70% by the June 2019 and continues to decrease gradually. Other cohorts, like March 2019 and April 2019, also show a significant drop in retention within the first few months, indicating a steady loss of engagement after the initial period.
   - **Long-Term Retention**:  Long-term retention stabilizes at lower rates (typically around 10-20%) for early cohorts, indicating less sustained engagement over time compared to younger groups. Some cohorts, such as May 2019, show retention rates of 8% in later months, while others, like August 2019, briefly maintain high retention (100%) before dropping off completely to 0%.
   - **Interpretation**: While this age group has lower long-term engagement, they demonstrate moderate loyalty in the mid-term. Retention strategies that emphasize personalized experiences or value-based rewards might encourage longer-lasting engagement, especially for cohorts showing initial responsiveness to engagement efforts.

7. **65+ Age Group**:
   - **Retention Patterns**: This group shows high initial retention, particularly for the January cohort, but quickly decreases in subsequent months.
   - **Long-Term Retention**: Retention declines significantly over time for most cohorts, with only a small portion of customers remaining engaged in the long term, often stabilizing at low levels or dropping to 0% for some cohorts.
   - **Interpretation**: The rapid disengagement indicates that current strategies may not resonate well with this age group. This suggests that a more tailored retention strategy, focusing on personalized communication or value-driven engagement, could help retain their interest and encourage repeat purchases among this demographic.

---

### Key Insights

1. **Effective Initial Retention Across All Age Groups**: All age groups display strong initial retention rates, indicating effective initial engagement strategies, likely through targeted advertising or onboarding processes that successfully attract new customers.
   
2. **Age-Specific Retention Decline Patterns**: Younger age groups (Under 18 and 18-24) experience rapid declines in retention, suggesting that the current retention strategy lacks elements to sustain their interest. The middle age groups (25-54) have better retention, suggesting potential for building longer-term loyalty within these age brackets.
   
3. **Middle-Aged Cohorts Show Higher Long-Term Engagement**: The 25-54 age groups exhibit slightly better retention, suggesting a higher likelihood of long-term engagement. These cohorts might benefit from further loyalty-driven strategies to enhance their retention potential.

4. **Older Demographics Show Declining Engagement**: The 55-64 and 65+ age groups display lower long-term retention, indicating that these demographics might require different approaches for effective engagement.

---

## Summary of Effectiveness of Current Retention Strategy

The current retention strategy appears **partially effective** but lacks long-term engagement capabilities. While initial retention rates for some early cohorts are relatively strong, there is a significant decline within a few months, with some cohorts showing retention rates as low as 0% just a few months after their initial purchase. This trend indicates that the retention strategy may successfully attract customers initially but struggles to maintain their interest over time.

- **Effective Elements**: 
   - The strategy is effective in engaging customers initially, as evidenced by high first-month retention rates. For example, the January 2019 cohort shows retention rates around 60-70% across all age groups in the first month after their initial purchase, suggesting that initial promotions, onboarding processes, or first-purchase incentives are effective in capturing customer interest.
   - The middle age groups (25-54) exhibit relatively stable retention over time compared to other groups, indicating that the current strategy has some appeal to this demographic, potentially due to loyalty programs or value-driven offerings.

- **Ineffective Elements**:
   - There is a rapid decline in retention across most cohorts after the first few months, especially among younger (Under 18 and 18-24) and older age groups (55+). This suggests that the strategy lacks elements that foster long-term loyalty and repeat purchases.
   - The retention strategy does not seem to adapt effectively to changing customer needs or preferences across age groups, particularly for the youngest and oldest demographics, which experience the most significant drop-offs. This indicates an opportunity to diversify engagement tactics based on age-specific interests and preferences.

---

## Recommendations for Further Action

1. **Age-Specific Engagement Programs**:
   - **Younger Age Groups (Under 18 and 18-24)**:
     - **Gamification**: Implement gamified elements, such as badges, rewards, and levels for repeat purchases, which may appeal to younger customers' desire for interactive and rewarding experiences.
     - **Influencer Partnerships and Social Media Campaigns**: Collaborate with social media influencers and promote user-generated content that resonates with this age group, encouraging brand affinity and organic engagement.
     - **Targeted Promotions and Limited-Time Offers**: Use time-sensitive promotions to create a sense of urgency, driving repeat purchases among younger customers who may prefer spontaneous shopping.

   - **Middle Age Groups (25-54)**:
     - **Personalized Offers**: Use insights from purchase history and engagement data to create highly personalized recommendations, offers, and content that align with their purchasing preferences.
     - **Exclusive Access and VIP Programs**: Offer this demographic exclusive access to new products, private sales, or members-only events. This age group may appreciate the exclusivity and feel more valued, enhancing loyalty.
     - **Advanced Loyalty Program**: Introduce a points-based loyalty program that offers increasing benefits over time, encouraging long-term commitment to the brand.

   - **Older Age Groups (55+)**:
     - **Customer Care Programs**: Provide additional customer care resources to foster loyalty, such as dedicated support lines or personalized customer service, ensuring they feel supported and valued.
     - **Educational Content**: Offer informational content, such as product guides, tutorials, or "how-to" videos that cater to this demographic’s preferences, helping them make more informed purchase decisions.
     - **Community Engagement and Support Initiatives**: Highlight community and support initiatives that resonate with older age groups, such as sustainability or corporate social responsibility, to increase their brand loyalty.

2. **Implement Comprehensive Feedback Collection**:
   - **Post-Purchase Surveys**: Send surveys after each purchase to understand satisfaction and address any immediate concerns, allowing for continuous improvement.
   - **Regular Engagement Surveys**: Conduct periodic surveys across different age groups to gather insights on how well the company meets their expectations and how to adjust offerings accordingly.

3. **Targeted Re-Engagement Campaigns**:
   - **Win-Back Campaigns**: For cohorts showing sharp declines, deploy win-back campaigns that include personalized offers or incentives, specifically targeting lapsed customers.
   - **Seasonal Promotions and Thematic Campaigns**: Use seasonal events or holidays to re-engage inactive customers, offering themed promotions that appeal to each age group's unique preferences.

4. **Enhanced Retention Analytics and Segmentation**:
   - **Age-Specific Monthly Tracking**: Develop a dashboard to monitor retention rates by age group on a monthly basis, allowing for timely insights into specific trends and potential drop-off points.
   - **Behavioral Segmentation within Age Groups**: Segment each age group further based on purchasing behavior, enabling a more granular understanding of each segment’s engagement and tailoring strategies accordingly.

5. **Expand Loyalty and Referral Programs**:
   - **Tiered Loyalty Programs**: Implement tiered loyalty systems with increasing benefits for repeat purchases, designed to retain high-value customers in the 25-54 age range.
   - **Referral Incentives**: Encourage referrals by offering incentives to customers who bring in friends or family, fostering organic growth, particularly among younger age groups.

6. **Leverage Predictive Analytics for Proactive Engagement**:
   - **Churn Prediction Models**: Utilize machine learning models to predict customer churn by age and behavioral data, allowing proactive engagement.
   - **Automated Re-Engagement Triggers**: Set up automated notifications or email campaigns targeting customers at risk of churn, with content tailored to their engagement patterns.

7. **Offer Exclusive Access and Age-Group-Specific Benefits**:
   - **Exclusive Product Access**: Provide early access to new products or seasonal promotions tailored to different age groups, such as trendy items for younger audiences and exclusive VIP access for older age groups.
   - **VIP Customer Support for Older Demographics**: Introduce VIP customer support services or personalized onboarding for the 55+ age groups, which may value convenience and reliability.

8. **Experiment with New Engagement Channels Tailored to Younger Demographics**:
   - **Social Media Expansion**: Build brand presence on platforms popular among younger audiences, like TikTok and Snapchat, with interactive, short-form video content that aligns with current trends.
   - **Interactive Content Creation**: Engage with the Under 18 and 18-24 age groups through interactive content, like polls, challenges, or stories that showcase products in fun and relatable formats.

9. **Build a Community-Driven Approach to Encourage Peer Influence**:
   - **Online Community Forum**: Create an online forum or social platform where customers can interact, share experiences, and offer advice. Introduce incentives for active participation, such as exclusive rewards or access to events.
   - **Incentivize Peer Influence**: Encourage community members to share reviews or refer friends, especially within middle-aged and younger groups, to leverage social influence and foster organic growth.

By implementing these recommendations, the brand can address retention challenges effectively across age groups, enhancing customer satisfaction and fostering long-term loyalty.

---

# 4.3 Analyzing Customer Retention Rates by Gender

In this step, we analyze retention rates by gender to understand how customer loyalty varies between male and female customers. By comparing the retention patterns across genders, we can gain insights into the behaviors of different customer segments.

## Step 1: Load and Prepare Data
We start by loading the `orders_data` and `customer_data` datasets. Then, we:
- Convert the `order_time` column in `orders_data` to datetime format for time-based analysis.
- Extract the month from `order_time` to create an `order_month` column, grouping orders by month.
- Calculate each customer’s first purchase month, stored in the `first_purchase` column, to establish cohorts for each customer based on when they first made a purchase.

```python
import pandas as pd  
import matplotlib.pyplot as plt  
import seaborn as sns  

orders_data = pd.read_csv('../Cleaned_Datasets/orders.csv')  
customer_data = pd.read_csv('../Cleaned_Datasets/customers_sg.csv')  

orders_data['order_time'] = pd.to_datetime(orders_data['order_time'], errors='coerce')  
orders_data['order_month'] = orders_data['order_time'].dt.to_period('M')  

first_purchase = orders_data.groupby('customer_id')['order_month'].min()  
orders_data = orders_data.join(first_purchase.rename('first_purchase'), on='customer_id')  
```

---

## Step 2: Merge Gender Information into Orders Data
To analyze retention rates by gender, we merge gender information from `customer_data` into `orders_data` using `customer_id` as the key. To prevent issues, we drop duplicate `customer_id` entries in `customer_data` before merging.

```python
orders_data = pd.merge(orders_data, customer_data[['customer_id', 'gender']].drop_duplicates(), on='customer_id', how='left')  
```

---

## Step 3: Prepare Subplots for Gender-Based Retention Analysis
We set up a 1x2 grid of subplots, one for each gender, and define color maps for each gender to distinguish between them visually in the retention heatmaps.

```python
genders = orders_data['gender'].dropna().unique()  
fig, axes = plt.subplots(1, 2, figsize=(20, 8))  
color_maps = {'Male': 'YlGnBu', 'Female': 'YlOrBr'}  
```

---

## Step 4: Calculate and Plot Retention Rates by Gender
For each gender:
1. Filter `orders_data` to include only customers of the current gender.
2. Calculate the retention counts by grouping data by `first_purchase` (cohort) and `order_month` (repeat purchase month).
3. Calculate cohort sizes for each cohort’s first purchase month as the denominator in the retention rate calculation.
4. Calculate retention rates for each month by dividing each month’s count by the initial cohort size.
5. Plot the retention rates for the gender group using a heatmap.

```python
for i, gender in enumerate(genders):  
    gender_data = orders_data[orders_data['gender'] == gender]  

    gender_retention = gender_data.groupby(['first_purchase', 'order_month'])['customer_id'].nunique().unstack(fill_value=0)  
    gender_counts = gender_retention.apply(lambda x: x[x > 0].iloc[0] if x[x > 0].any() else 0, axis=1)  
    retention_rates = gender_retention.divide(gender_counts, axis=0).fillna(0)  

    sns.heatmap(retention_rates, annot=True, fmt=".0%", cmap=color_maps.get(gender, 'YlGnBu'), ax=axes[i])  
    axes[i].set_title(f"Retention Rates for {gender} Customers", fontsize=14, fontweight='bold')  
    axes[i].set_xlabel("Month of Repeat Purchase")  
    axes[i].set_ylabel("Cohort (First Purchase Month)")  
```

---

## Step 5: Finalize Plot with Title and Layout Adjustments
We add a main title, adjust the spacing for readability, and ensure all elements fit within the layout.

```python
plt.suptitle("Retention Rates by Gender", fontsize=25, fontweight='bold', y=1)  
plt.subplots_adjust(top=0.3)  
plt.tight_layout()  
plt.show()  
```

![image](https://github.com/user-attachments/assets/ace5d542-be13-4613-8ed5-5f519d1da4f9)

---

## Analysis of Retention Rates by Gender

The heatmaps illustrate retention rates of female and male customers across monthly cohorts, showing how likely customers from each initial purchase month (cohort) are to make repeat purchases in subsequent months. Darker colors represent higher retention rates, with lighter colors indicating lower retention or lack of engagement.

---

### General Observations
1. **Female Customers**:
   - The retention rate starts strong in the first few months for each cohort, but it drops consistently over time.
   - For example, the January 2019 cohort shows a 71% retention rate in the first month after their initial purchase, then fluctuating between 50-73% until reaching 43% by the end of 2019.
   - Later cohorts (e.g., May and June) see retention drop more quickly, with a rapid decline to around 0-15% retention by the end of the year (November and December 2019).

2. **Male Customers**:
   - Similar to females, male customers also show high retention in the first few months but display slightly more stability in certain cohorts (e.g., the August 2019 cohort maintains a higher retention rate through subsequent months).
   - However, like females, retention rates drop over time, with many cohorts reducing to about 0-15% by the end of the year (November and December 2019).

---

### Key Insights
1. **Initial Retention Success**: Both genders show a high initial retention rate, suggesting effective engagement strategies at the beginning of the customer journey.
2. **Rapid Decline Over Time**: Retention rates drop significantly over time for both genders, indicating that the current strategy lacks long-term engagement.
3. **Slight Variability Across Genders**: Male customers appear to have marginally higher retention in some later months, though the overall trend of decline is present for both genders.

---

## Summary of Effectiveness of Current Retention Strategy

The current retention strategy appears **partially effective** but requires enhancements for long-term engagement. While it successfully attracts customers initially, there is a noticeable drop-off in retention rates within a few months, especially among female customers, indicating that the strategy may be limited in maintaining customer interest over time.

- **Effective Elements**:
   - The strategy is effective in driving initial engagement, as seen in the high first-month retention rates across both genders. For example, several female and male cohorts demonstrate retention rates of around 50-100% in the initial months after their first purchase, indicating that early marketing efforts, promotions, or onboarding processes are effectively capturing customer interest.
   - Male customers exhibit slightly more stable retention rates over time compared to female customers, indicating that some aspects of the strategy may resonate better with male customers, particularly during the first few months post-purchase.

- **Ineffective Elements**:
   - Retention rates decline significantly after the first few months for both genders, with female customers experiencing a steeper drop-off in retention rates. This suggests that the current retention strategy does not adequately sustain engagement beyond the initial purchase, leading to a rapid loss of interest.
   - The strategy lacks a gender-specific approach, which may be contributing to the high drop-off rates. There is no evident customization to address the unique preferences and engagement drivers for male and female customers, indicating a gap in tailored long-term engagement efforts.
   - The very low retention rates (as low as 10-20%) within a year imply that the strategy does not effectively foster loyalty or encourage repeat purchases over time. This indicates an opportunity to incorporate personalized and gender-specific engagement tactics to better meet customers’ evolving needs.

Overall, while the current strategy is successful at capturing initial interest, it does not provide sufficient follow-through to retain customers over the long term, particularly for female customers. Addressing these gaps with targeted engagement strategies for each gender could help strengthen retention and build customer loyalty.

---

## Recommendations for Further Action

1. **Enhance Long-Term Engagement Programs**:
   - **Personalized Follow-Up Campaigns**: Implement targeted email or in-app messaging campaigns that cater to the specific interests of cohorts after 2-3 months post-purchase to encourage repeat engagement.
   - **Loyalty Programs**: Introduce loyalty points or rewards systems to incentivize regular purchases. For example, points that accumulate for each purchase can lead to discounts or exclusive offers.

2. **Re-engagement Strategies for At-Risk Cohorts**:
   - **Win-Back Campaigns**: Identify cohorts with sharp declines in retention and deploy win-back campaigns tailored to these groups. Offering incentives or personalized recommendations can help re-engage these customers.
   - **Seasonal Promotions**: Utilize seasonal or holiday-based promotions to re-engage customers who have not made a purchase for a few months.

3. **Optimize Customer Feedback Collection**:
   - **Post-Purchase Surveys**: Send brief, post-purchase surveys to gather feedback on customer satisfaction and potential areas of improvement. Analyzing responses can help identify common drop-off reasons and allow adjustments to the strategy.
   - **Social Listening**: Monitor social media and other platforms for customer feedback to understand sentiment and make timely adjustments.

4. **Gender-Specific Strategies**:
   - **Tailored Content**: Design gender-specific marketing content to cater to the observed differences in retention patterns. For instance, if males respond better to certain types of offers or communication channels, tailor future campaigns to these insights.
   - **Engagement Frequency**: Experiment with the frequency and type of engagements for each gender. For example, try weekly updates for female customers and bi-weekly for male customers, adjusting based on retention responses.

5. **Improve Customer Segmentation for Cohorts**:
   - **Behavioral Segmentation**: Go beyond gender-based segmentation and incorporate behavioral metrics like browsing history, average spend, and preferred product categories. Target customers with content aligned with their purchasing habits.
   - **Predictive Retention Modeling**: Use predictive analytics to identify at-risk customers early. Machine learning models can provide insights on which customers are likely to churn, enabling proactive engagement.

6. **Enhance Retention Analytics and Tracking**:
   - **Monthly Cohort Analysis**: Continue to monitor retention at a monthly cohort level to identify any changes or improvements over time.
   - **Retention Dashboard**: Develop a dynamic dashboard to track real-time retention rates and key performance indicators for various customer segments, ensuring timely insights for decision-making.

By implementing these strategies, the retention rate for both female and male customers can be improved, fostering sustained engagement and potentially increasing customer lifetime value.

---

# 4.4 Analyzing Customer Retention Rates by Engagement Level (High vs. Low Engagement)

In this step, we analyze customer retention rates by engagement level to understand whether higher engagement correlates with better retention. Customers are divided into **high engagement** and **low engagement** groups based on their activity levels.

## Step 1: Calculate Total Engagement and Define High Engagement
We calculate total engagement for each customer based on the sum of their open, login, and checkout counts in the last 30 days. Customers with a total engagement score above the median are flagged as **high engagement** customers.

```python
customer_data['total_engagement'] = (customer_data['open_count_last_30_days'] +  
                                     customer_data['login_count_last_30_days'] +  
                                     customer_data['checkout_count_last_30_days'])  

high_engagement_customers = customer_data[customer_data['total_engagement'] > customer_data['total_engagement'].median()]  
high_engagement_customer_ids = high_engagement_customers['customer_id']  
orders_data['high_engagement'] = orders_data['customer_id'].isin(high_engagement_customer_ids).astype(int)  
```

---

## Step 2: Calculate Retention Rates for High Engagement Customers
To calculate retention rates for high engagement customers:
- Filter `orders_data` to include only high engagement customers.
- Calculate cohort retention counts by grouping data by `first_purchase` (cohort) and `order_month` (repeat purchase month).
- Calculate initial cohort size for each cohort to use as the baseline for calculating retention rates.
- Divide the retention counts by cohort sizes to get retention rates.

```python
high_engagement_retention = orders_data[orders_data['high_engagement'] == 1].groupby(  
    ['first_purchase', 'order_month'])['customer_id'].nunique().unstack(fill_value=0)  

high_engagement_counts = high_engagement_retention.apply(lambda x: x[x > 0].iloc[0] if x[x > 0].any() else 0, axis=1)  
high_engagement_retention = high_engagement_retention.divide(high_engagement_counts, axis=0).fillna(0)  
```

---

## Step 3: Calculate Retention Rates for Low Engagement Customers
Repeat the above steps for low engagement customers:
- Filter `orders_data` for customers who are not flagged as high engagement.
- Calculate cohort retention counts and retention rates for low engagement customers.

```python
low_engagement_retention = orders_data[orders_data['high_engagement'] == 0].groupby(  
    ['first_purchase', 'order_month'])['customer_id'].nunique().unstack(fill_value=0)  

low_engagement_counts = low_engagement_retention.apply(lambda x: x[x > 0].iloc[0] if x[x > 0].any() else 0, axis=1)  
low_engagement_retention = low_engagement_retention.divide(low_engagement_counts, axis=0).fillna(0)  
```

---

## Step 4: Plot Retention Rates for High and Low Engagement Customers
To visually compare retention rates:
1. Set up a 1x2 grid of subplots, with high engagement retention rates on the left and low engagement rates on the right.
2. Use a blue color map for high engagement and a red color map for low engagement, for easy differentiation.

```python
fig, axes = plt.subplots(1, 2, figsize=(20, 8))  

# Plot high engagement retention rates
sns.heatmap(high_engagement_retention, annot=True, fmt=".0%", cmap="Blues", ax=axes[0])  
axes[0].set_title("High Engagement Customer Retention", fontsize=14, fontweight='bold')  
axes[0].set_xlabel("Month of Repeat Purchase")  
axes[0].set_ylabel("Cohort (First Purchase Month)")  

# Plot low engagement retention rates
sns.heatmap(low_engagement_retention, annot=True, fmt=".0%", cmap="Reds", ax=axes[1])  
axes[1].set_title("Low Engagement Customer Retention", fontsize=14, fontweight='bold')  
axes[1].set_xlabel("Month of Repeat Purchase")  
axes[1].set_ylabel("Cohort (First Purchase Month)")  
```

---

### Step 5: Finalize Plot with Title and Layout Adjustments
Add a main title for the entire plot and adjust spacing for readability.

```python
plt.suptitle("Retention Rates by Engagement Level", fontsize=25, fontweight='bold', y=1)  
plt.subplots_adjust(top=0.3)  
plt.tight_layout()  
plt.show()  
```

![image](https://github.com/user-attachments/assets/fb27affd-ccf1-4ac3-ae79-afec884cbff2)

---

## Analysis of Retention Rates Based on Engagement Level

The heatmaps display retention rates segmented by customer engagement level, differentiating between high engagement and low engagement customers. The x-axis represents the months following the initial purchase, while the y-axis shows the cohort's first purchase month. Color intensity indicates retention rates, with darker shades representing higher retention.

---

### General Observations

1. **High Engagement Customers**:
   - **Retention Patterns**: High engagement customers exhibit strong initial retention, with the January 2019 cohort showing a retention rate of 82% in the first month, followed by consistently high rates (e.g., 82-84%) over the next few months.
   - **Long-Term Retention**: Retention gradually decreases over time but stabilizes at a relatively higher rate for high-engagement customers compared to low-engagement ones. For example, most cohorts retain around 40-50% of customers about four months after their initial purchase. However, by November 2019, retention levels for most cohorts drop further, generally stabilizing between 20-30%. Interestingly, retention rates rises again in December 2019, with some cohorts reaching levels of 50-70% and even up to 100%.
   - **Interpretation**: High engagement customers maintain more stable retention, indicating that these customers are more likely to remain loyal and continue engaging with the brand over a longer period.

2. **Low Engagement Customers**:
   - **Retention Patterns**: Retention among low engagement customers drops significantly within the first few months. The March 2019 cohort starts with a 46% retention rate in the first month, but it drops to around 34% within the next two months.
   - **Long-Term Retention**: The retention rate for low engagement customers decreases sharply, stabilizing at low levels. Most cohorts retain around 30% about four months after their initial purchase, and by the end of the year, retention rates fall to 0-10%.
   - **Interpretation**: Low engagement customers show minimal long-term retention, suggesting that these customers are not as invested in the brand and may require additional incentives or engagement to retain their interest.

---

### Key Insights

1. **High Initial Retention for Both Engagement Levels**: Both high and low engagement customers show strong initial retention, suggesting that the initial engagement strategy effectively attracts customers, regardless of their engagement level.
   
2. **Significantly Better Retention Among High Engagement Customers**: High engagement customers retain at a much higher rate over time than low engagement customers, indicating that engagement level is a strong predictor of long-term retention. This highlights the importance of fostering high engagement early in the customer journey.
   
3. **Rapid Decline in Retention for Low Engagement Customers**: Low engagement customers show a quick drop in retention, with most cohorts retaining less than 20% of customers by the middle of the year. This indicates that low engagement customers are more likely to churn, highlighting a potential area for improvement in retention strategies for this segment.

---

## Summary of Effectiveness of Current Retention Strategy

The current retention strategy appears **partially effective** in maintaining engagement for high engagement customers but struggles to retain low engagement customers over the long term. While the initial strategy effectively attracts both high and low engagement customers, there is a significant disparity in long-term retention rates between these two groups.

- **Effective Elements**:
   - The strategy is effective in securing initial purchases across both high and low engagement customers, as evidenced by high first-month retention rates for both segments. This suggests that initial promotions, product offerings, or onboarding strategies are successful in attracting customers initially.
   - High engagement customers exhibit sustained retention over time, indicating that the strategy is effective in building loyalty within this segment. Retention rates for high engagement customers remain relatively high even after several months, suggesting that aspects of the strategy resonate well with this group.

- **Ineffective Elements**:
   - Retention rates for low engagement customers decline sharply within the first few months, stabilizing at very low levels by the end of the year. This indicates that the strategy does not adequately address the needs or interests of low engagement customers, leading to high churn rates in this segment.
   - The lack of differentiation in retention strategies for high and low engagement customers limits the effectiveness of the strategy, particularly for the low engagement group. A one-size-fits-all approach may not be sufficient to maintain long-term interest and loyalty across varying engagement levels.

Overall, while the current retention strategy successfully engages high engagement customers over the long term, it lacks the flexibility and personalization needed to retain low engagement customers effectively.

---

## Recommendations for Further Action

1. **Tailored Engagement Strategies Based on Engagement Levels**:
   - **High Engagement Customers**:
     - **Exclusive Rewards and Recognition**: Offer loyalty rewards, early access to new products, or recognition programs (e.g., "VIP status") to sustain their high level of engagement and loyalty.
     - **Content-Driven Engagement**: Provide these customers with engaging content such as newsletters, blog posts, or product recommendations that align with their interests to keep them connected with the brand.
   - **Low Engagement Customers**:
     - **Targeted Re-Engagement Campaigns**: Implement campaigns to re-engage low engagement customers, including personalized discounts, limited-time offers, or reminders of past purchases.
     - **Incentives for Increased Engagement**: Offer incentives for these customers to increase their engagement level, such as rewards for repeat purchases, loyalty points for interactions, or discounts based on purchase frequency.

2. **Enhanced Personalization and Segmentation**:
   - **Engagement-Level-Based Segmentation**: Segment customers based on their engagement level to better understand each segment’s needs and tailor engagement strategies accordingly.
   - **Personalized Communication**: Use customer data to send personalized messages, offers, and recommendations that align with each engagement level. High engagement customers may appreciate detailed product updates, while low engagement customers may benefit from more practical, incentive-driven messaging.

3. **Introduce a Tiered Loyalty Program to Reward High Engagement**:
   - **Structured Rewards for Consistent Engagement**: Create a tiered loyalty program that offers greater rewards for customers who consistently engage with the brand. High engagement customers can earn points or reach higher tiers with exclusive benefits, while low engagement customers are incentivized to reach these higher tiers through increased activity.
   - **Gamified Elements for Engagement**: Introduce gamified aspects to the loyalty program, such as badges, levels, or progress tracking, to encourage both high and low engagement customers to stay active and engaged.

4. **Regular Feedback Collection to Address Low Engagement Pain Points**:
   - **Customer Satisfaction Surveys**: Implement periodic surveys specifically targeting low engagement customers to understand barriers to increased engagement, identify areas for improvement, and address specific pain points.
   - **Exit Surveys for Churning Customers**: Conduct exit surveys to understand why low engagement customers stop engaging with the brand and use these insights to refine retention strategies.

5. **Behavioral Retargeting and Re-Engagement Advertising**:
   - **Retargeting Ads for Low Engagement Customers**: Use retargeting ads on social media and other platforms to re-engage low engagement customers, reminding them of previous interactions or offering incentives for returning.
   - **Dynamic Email Campaigns**: Send personalized emails with product recommendations, limited-time offers, or incentives targeted at re-engaging low engagement customers.

6. **Content Marketing and Value-Added Experiences**:
   - **Educational Content for Low Engagement Customers**: Provide low engagement customers with informative content, such as tutorials, how-to guides, or product use cases, to help them realize the product's full value.
   - **Experiential Marketing for High Engagement Customers**: Offer exclusive experiences, such as online events, product demonstrations, or virtual meet-and-greet sessions, that are tailored to keep high engagement customers invested in the brand.

7. **Predictive Analytics for Proactive Retention**:
   - **Churn Prediction Models**: Develop churn prediction models based on engagement data to identify at-risk low engagement customers before they churn, allowing for timely intervention.
   - **Automated Re-Engagement Triggers**: Set up automated alerts to send personalized messages to customers identified as at-risk, encouraging re-engagement through targeted offers or content.

8. **Incorporate Social Proof and Community Engagement**:
   - **Peer Reviews and Testimonials**: Use testimonials and reviews from high engagement customers to influence low engagement customers, showcasing the value of the brand.
   - **Community Building Initiatives**: Encourage high engagement customers to participate in community forums or brand social media groups where they can share experiences, which may attract low engagement customers to become more active.

By implementing these tailored recommendations, the brand can improve retention across both high and low engagement customers, fostering long-term loyalty and strengthening customer relationships.

---

# 4.5 Analyzing Customer Retention Rates by Promotional Campaign Type

In this analysis, we examine customer retention rates across different promotional campaign types to understand which campaigns drive repeat purchases effectively.

## Step 1: Load and Prepare Orders Data
We begin by loading the `orders_data` dataset and converting the `order_time` column to datetime format, which allows us to handle date-based analysis. Next, we extract the month from `order_time` to create an `order_month` column representing monthly periods, and we calculate each customer’s first purchase month as their `first_purchase` cohort.

```python
import pandas as pd  
import matplotlib.pyplot as plt  
import seaborn as sns  

orders_data = pd.read_csv('../Cleaned_Datasets/orders.csv')  
orders_data['order_time'] = pd.to_datetime(orders_data['order_time'], errors='coerce')  
orders_data['order_month'] = orders_data['order_time'].dt.to_period('M')  

first_purchase = orders_data.groupby('customer_id')['order_month'].min()  
orders_data = orders_data.join(first_purchase.rename('first_purchase'), on='customer_id')  
```

---

## Step 2: Define Custom Color Maps for Each Campaign Type
To create distinct visuals, we define a color map for each type of promotional campaign. We also set the order of campaigns in `campaign_order` to maintain consistency in subplot arrangement.

```python
# Define custom color maps for each campaign type
color_maps = {
    'Other Seasonal Sales Date': 'YlOrBr',
    'High Priority Mega Sales Date': 'YlGnBu',
    'High Priority Seasonal Sales Date': 'Greens',
    'Additional Mega Sales Date': 'OrRd'
}

# Specify desired order of campaigns for consistent subplot arrangement
campaign_order = [
    'High Priority Mega Sales Date',
    'Additional Mega Sales Date',
    'High Priority Seasonal Sales Date',
    'Other Seasonal Sales Date'
]
```

---

## Step 3: Set Up Subplots for Each Campaign Type
We create a 2x2 grid of subplots, assigning one subplot to each campaign type. The `axes` array is flattened to simplify iteration over the subplots.

```python
fig, axes = plt.subplots(2, 2, figsize=(20, 14))  
axes = axes.flatten()  
```

---

## Step 4: Calculate and Plot Retention Rates by Campaign Type
For each campaign type:
1. **Identify Customers**: Retrieve unique customer IDs for customers who participated in the current campaign.
2. **Filter Orders**: Include only orders from customers involved in the campaign, and drop duplicates to ensure each customer is counted only once per month.
3. **Calculate Cohort Retention**: Calculate cohort retention by grouping by `first_purchase` and `order_month` to count unique customer purchases in each month.
4. **Calculate Retention Rates**: Divide each month’s customer count by the initial cohort size to get the retention rate.
5. **Plot the Retention Rates**: Use a heatmap for each campaign, with the color map corresponding to the campaign type.

```python
# Iterate through each campaign in the specified order to plot retention data
for plot_index, promo_name in enumerate(campaign_order):
    # Identify unique customers for the current campaign
    promo_customers = orders_data[orders_data['campaign_name'] == promo_name]['customer_id'].unique()

    # Filter orders to include only those from customers who participated in this campaign
    promo_orders = orders_data[orders_data['customer_id'].isin(promo_customers)].copy()

    # Drop duplicates to ensure one purchase per customer per month
    promo_orders_unique = promo_orders.drop_duplicates(subset=['customer_id', 'order_month'])

    # Calculate retention by cohort based on first purchase month and order month
    cohort_counts = promo_orders_unique.groupby(['first_purchase', 'order_month']).size().unstack(fill_value=0)
    cohort_sizes = cohort_counts.apply(lambda x: x[x > 0].iloc[0] if x[x > 0].any() else 0, axis=1)
    retention = cohort_counts.divide(cohort_sizes, axis=0).fillna(0)

    # Skip plotting if there is no retention data
    if retention.empty:
        continue

    # Get the color map for this campaign, defaulting to 'YlGnBu' if not specified
    cmap = color_maps.get(promo_name, 'YlGnBu')

    # Plot retention rates for the current campaign in the designated subplot
    sns.heatmap(retention, annot=True, fmt=".0%", cmap=cmap, ax=axes[plot_index], vmin=0, vmax=1)
    axes[plot_index].set_title(f"Retention Rates for {promo_name} Campaign", fontsize=14, fontweight='bold')
    axes[plot_index].set_xlabel("Month of Repeat Purchase")
    axes[plot_index].set_ylabel("Cohort (First Purchase Month)")
```

---

## Step 5: Finalize Plot with Title and Layout Adjustments
We add a main title for the entire figure and adjust spacing to ensure readability.

```python
plt.suptitle("Retention Rates by Promotional Campaign Type", fontsize=25, fontweight='bold', y=1)  
plt.subplots_adjust(top=0.3)  
plt.tight_layout()  
plt.show() 
```

![image](https://github.com/user-attachments/assets/fec2e20f-c8d5-4537-a533-af2a1372aa5b)

---

## Analysis of Retention Rates Based on Promotional Campaign Type

The heatmaps show retention rates across different promotional campaign types, with high priority campaigns and additional mega sales campaigns on the top and high priority seasonal sales dates and other seasonal sales dates on the bottom. The x-axis represents the months following the initial purchase, while the y-axis indicates the cohort's first purchase month. Color intensity represents retention rates, with darker colors signifying higher retention.

---

### General Observations

1. **High Priority Mega Sales Date Campaign**:
   - **Retention Patterns**: High priority mega sales campaigns show strong initial retention rates, with many cohorts maintaining 60-100% retention in the early months. For example, the January 2019 cohort sustains 80-90% for up to nine months.
   - **Long-Term Retention**: Although retention declines over time, it remains relatively high compared to other campaigns, with some cohorts retaining around 50% by the end of the year.
   - **Interpretation**: This campaign type successfully attracts customers and maintains a strong retention rate over time, suggesting that high-priority mega sales dates are effective in driving long-term engagement.

2. **Additional Mega Sales Date Campaign**:
   - **Retention Patterns**: Retention rates for additional mega-sale date campaigns are lower than those for high-priority campaigns, showing a steeper decline after the first few months. For example, the July 2019 cohort begins with a strong retention rate of 78% but quickly drops to 11% three months after their initial purchase.
   - **Long-Term Retention**: Retention stabilizes at a lower rate, with most cohorts retaining approximately 30% or fewer customers by the end of the year. Notably, by April, retention declines further, reaching as low as 8% by year-end.
   - **Interpretation**: While additional mega sales campaigns attract initial interest, they are less effective in retaining customers over the long term compared to high priority campaigns.

3. **High Priority Seasonal Sales Date Campaign**:
   - **Retention Patterns**: High priority seasonal campaigns exhibit excellent retention, with retention rates often exceeding 90% in the early months. The January 2019 cohort, for instance, retains more than 95% for the first few months.
   - **Long-Term Retention**: Retention remains strong, with certain cohorts retaining over 60% of customers in the month following their initial purchase, and some cohorts even sustaining 100% retention rates until November 2019. In December 2019, retention rates decline from November but stabilize around 50-80%, reflecting a high level of customer engagement and loyalty.
   - **Interpretation**: High priority seasonal sales dates are highly effective for customer retention, making this campaign type particularly valuable for long-term engagement.

4. **Other Seasonal Sales Date Campaign**:
   - **Retention Patterns**: Retention rates for other seasonal sales campaigns begin at moderate levels and decline relatively quickly compared to high-priority seasonal campaigns. For example, the January 2019 cohort starts with a retention rate of approximately 85%, which decreases to 72% six months after the initial purchase and further declines to 60% ten months after the initial purchase.
   - **Long-Term Retention**: Retention stabilizes at low levels by the end of the year, with most cohorts retaining less than 30% of customers.
   - **Interpretation**: While these campaigns attract initial interest, they do not retain customers as effectively as high-priority seasonal sales, suggesting they may benefit from additional engagement tactics.

---

### Key Insights

1. **Higher Retention with High Priority Campaigns**: Both high priority mega sales and high priority seasonal sales campaigns demonstrate significantly higher retention rates over time compared to additional mega sales and other seasonal sales dates. This indicates that prioritizing certain campaigns can lead to stronger customer loyalty.
   
2. **Retention Challenges with Additional Campaigns**: Retention rates for additional mega sales and other seasonal sales dates decline rapidly, indicating that these campaigns may lack elements that encourage long-term engagement.

3. **Importance of Campaign Type in Retention Strategy**: The data suggests that campaign type plays a crucial role in retention. High priority campaigns (whether mega or seasonal) are more effective in retaining customers than additional or lower-priority campaigns.

---

## Summary of Effectiveness of Current Retention Strategy

The current retention strategy appears **effective in the short term** for all campaign types but **only sustains long-term retention** for high priority campaigns. While initial retention rates are high across all campaign types, there is a significant disparity in long-term retention between high priority and additional campaigns.

- **Effective Elements**:
   - High priority campaigns (both mega sales and seasonal) show strong retention over time, suggesting that the strategy for these campaigns effectively promotes sustained customer engagement.
   - The initial retention rates across all campaigns are high, indicating that promotional efforts are successful in attracting customers initially, regardless of campaign type.

- **Ineffective Elements**:
   - Retention rates for additional mega sales and other seasonal campaigns decline significantly within a few months, stabilizing at lower levels by the end of the year. This suggests that these campaign types may not be providing enough value or incentives to maintain long-term customer interest.
   - The lack of differentiated retention tactics for high priority versus additional campaigns limits the overall effectiveness of the strategy. A tailored approach may be needed to enhance long-term retention across different campaign types.

Overall, the current retention strategy works well for high priority campaigns but requires additional tactics for sustaining engagement in additional and lower-priority campaigns.

---

## Recommendations for Further Action

1. **Enhance Engagement for Additional and Other Seasonal Campaigns**:
   - **Personalized Post-Campaign Follow-Ups**: Implement follow-up messages or offers after additional and other seasonal campaigns, tailored to customer preferences, to encourage repeat purchases.
   - **Targeted Loyalty Incentives**: Offer loyalty points, exclusive discounts, or early access to future campaigns to customers who participated in these lower-priority campaigns, encouraging them to stay engaged.

2. **Prioritize High-Impact Campaigns with Long-Term Engagement Elements**:
   - **Exclusive Membership Benefits for High Priority Campaigns**: Provide exclusive membership perks for customers participating in high priority campaigns, such as access to special events, additional discounts, or members-only products.
   - **Reward Frequent Participants in High Priority Campaigns**: Create a reward program specifically for customers who consistently shop during high priority mega and seasonal sales, fostering loyalty through consistent incentives.

3. **Introduce Tiered Campaign Strategy Based on Engagement Potential**:
   - **High vs. Additional Campaign Differentiation**: Separate campaign strategies based on potential long-term engagement. High priority campaigns could focus on premium benefits, while additional campaigns could offer accessible, engagement-boosting benefits.
   - **Engagement Tiers within Campaigns**: Offer engagement tiers within each campaign type, where high spenders or repeat customers receive special rewards or recognition, encouraging continued participation across campaigns.

4. **Utilize Data Analytics to Tailor Campaign Offers**:
   - **Predictive Analytics for Customer Segmentation**: Use predictive models to identify customers likely to engage in high priority campaigns and target them with tailored offers that align with their shopping preferences.
   - **Behavioral Targeting**: Apply insights from customer behavior to send personalized campaign reminders, product recommendations, or exclusive previews before each sales event, increasing the likelihood of repeat participation.

5. **Experiment with Campaign-Specific Engagement Tactics**:
   - **Exclusive Content and Previews for High Priority Campaigns**: Share sneak peeks, behind-the-scenes content, or early-bird access to build excitement and reinforce loyalty in the days leading up to high priority campaigns.
   - **Time-Sensitive Offers for Additional Campaigns**: Use time-limited promotions to create urgency in additional campaigns, encouraging faster purchases and repeat participation.

6. **Develop Retention Tracking for Different Campaign Types**:
   - **Monthly Retention Monitoring by Campaign Type**: Implement a monthly retention tracking system for each campaign type to identify trends, compare engagement levels, and make timely adjustments.
   - **Customer Feedback on Campaign Experiences**: Collect customer feedback specific to each campaign type to gain insights into preferences, satisfaction, and areas for improvement, allowing for more targeted enhancements.

By implementing these strategies, the brand can improve retention rates across all promotional campaign types, building a more robust and tailored approach that enhances both short-term and long-term customer loyalty.

---

# 5. Comprehensive Analysis of Customer Lifetime Value (CLV)

# 5.1 Analyzing Monthly Customer Lifetime Value (CLV)

In this analysis, we calculate and visualize key metrics for customer lifetime value (CLV) on a monthly basis. These metrics help us understand the value generated by customers over time.

## Step 1: Load and Prepare Data
We begin by loading `products_cleaned` and `orders_data`, then merging them to create a complete `sales_data` dataset, which includes `price_actual` for each product in the orders.

```python
import pandas as pd  
import matplotlib.pyplot as plt  
import seaborn as sns  
import warnings  
warnings.filterwarnings('ignore')  

products_cleaned = pd.read_csv('../Cleaned_Datasets/products.csv')  
orders_data = pd.read_csv('../Cleaned_Datasets/orders.csv')  

sales_data = pd.merge(orders_data, products_cleaned[['product_id', 'price_actual']], on='product_id', how='left')  

```

To support date-based analysis, we convert the `order_time` column to datetime format and extract the year and month for each order.

```python
sales_data['order_time'] = pd.to_datetime(sales_data['order_time'], errors='coerce')  
sales_data['order_year'] = sales_data['order_time'].dt.year  
sales_data['order_month'] = sales_data['order_time'].dt.month  
```

---

## Step 2: Calculate Average Purchase Value (APV)
We calculate `revenue` by subtracting any `additional_discount` from `price_actual`. Next, we aggregate the data to calculate total revenue and unique purchases per month.

```python
sales_data['revenue'] = sales_data['price_actual'] - sales_data.get('additional_discount', 0)  

monthly_grouped = sales_data.groupby(['order_year', 'order_month']).agg(  
    total_revenue=('revenue', 'sum'),  
    total_purchases=('order_id', 'nunique')  
).reset_index()  
```

We then calculate **Average Purchase Value (APV)** by dividing `total_revenue` by `total_purchases`.

```python
monthly_grouped['average_purchase_value'] = monthly_grouped['total_revenue'] / monthly_grouped['total_purchases']  
```

---

## Step 3: Calculate Average Purchase Frequency (APF)
We calculate the number of purchases per customer each month, then determine the **Average Purchase Frequency (APF)** by calculating the mean of purchases per customer.

```python
purchases_per_customer_monthly = sales_data.groupby(['customer_id', 'order_year', 'order_month'])['order_id'].nunique().reset_index()  

average_purchase_frequency_monthly = purchases_per_customer_monthly.groupby(['order_year', 'order_month'])['order_id'].mean().reset_index()  
average_purchase_frequency_monthly.rename(columns={'order_id': 'average_purchase_frequency'}, inplace=True)  
```

Finally, we merge the `average_purchase_frequency` data into `monthly_grouped`.

```python
monthly_grouped = monthly_grouped.merge(average_purchase_frequency_monthly, on=['order_year', 'order_month'], how='left')  
```

---

## Step 4: Calculate Average Customer Lifespan (ACL)
For each customer, we calculate the lifespan (in days) from their first to last order. We then calculate the average lifespan per month and convert it to years for easier interpretation.

```python
customer_lifespans = sales_data.groupby(['customer_id']).agg(min_date=('order_time', 'min'), max_date=('order_time', 'max')).reset_index()  
customer_lifespans['lifespan_days'] = (customer_lifespans['max_date'] - customer_lifespans['min_date']).dt.days  

monthly_lifespan = sales_data.groupby(['order_year', 'order_month'])['order_time'].apply(  
    lambda x: (x.max() - x.min()).days  
).reset_index(name='average_customer_lifespan_days')  

monthly_lifespan['average_customer_lifespan_years'] = monthly_lifespan['average_customer_lifespan_days'] / 365  
```

We then merge the `average_customer_lifespan_years` data with `monthly_grouped`.

```python
monthly_grouped = monthly_grouped.merge(monthly_lifespan[['order_year', 'order_month', 'average_customer_lifespan_years']], on=['order_year', 'order_month'], how='left')  
```

---

## Step 5: Calculate Customer Lifetime Value (CLV)
We calculate **Customer Lifetime Value (CLV)** for each month using the formula:

CLV = Average Purchase Value × Average Purchase Frequency × Average Customer Lifespan

```python
monthly_grouped['customer_lifetime_value'] = (  
    monthly_grouped['average_purchase_value'] *  
    monthly_grouped['average_purchase_frequency'] *  
    monthly_grouped['average_customer_lifespan_years']  
)  
```

---

## Step 6: Visualize Monthly Metrics
We create a 2x2 grid of bar plots for key metrics: Average Purchase Value, Average Purchase Frequency, Average Customer Lifespan, and Customer Lifetime Value by month.

```python
# Combine Year and Month columns to create a single column for the x-axis  
monthly_grouped['YearMonth'] = monthly_grouped['order_year'].astype(str) + '-' + monthly_grouped['order_month'].astype(str).str.zfill(2)  

# Set a white background style and generate a color palette for the bar plots  
sns.set_style("white")  
palette = sns.color_palette("viridis", len(monthly_grouped['YearMonth']))  

# Create a 2x2 grid of plots  
fig, axes = plt.subplots(2, 2, figsize=(16, 12))  
```

For each subplot, we plot the metric values by month.

```python
plt.suptitle("Monthly Customer Lifetime Value (CLV)", fontsize=25, fontweight='bold', y=1)  
plt.subplots_adjust(top=0.3)  
plt.tight_layout()  
plt.show()  
```

---

## Step 7: Calculate Overall CLV
Finally, we calculate the overall CLV based on average metrics across all months.

```python
overall_average_purchase_value = monthly_grouped['average_purchase_value'].mean()  
overall_average_purchase_frequency = monthly_grouped['average_purchase_frequency'].mean()  
overall_average_customer_lifespan_years = monthly_grouped['average_customer_lifespan_years'].mean()  

overall_clv = (  
    overall_average_purchase_value *  
    overall_average_purchase_frequency *  
    overall_average_customer_lifespan_years  
)  

print("Overall Customer Lifetime Value (CLV):", overall_clv)  
```

<img width="503" alt="image" src="https://github.com/user-attachments/assets/6408eb27-1de4-4ef0-94d6-3562d75ae05c">

![image](https://github.com/user-attachments/assets/ba9b1b1d-cd20-426d-b12d-ea69a2efab74)

<img width="464" alt="image" src="https://github.com/user-attachments/assets/6e484264-7b55-4ce6-802e-034c2cf4a0a4">

---

## Analysis of Monthly Customer Lifetime Value

The Customer Lifetime Value (CLV) metric is a powerful indicator of the total revenue a company can expect from a customer throughout their relationship. Understanding CLV on a month-to-month basis allows businesses to measure the effectiveness of their engagement and retention strategies over time. By examining the trends in average purchase value, purchase frequency, and customer lifespan, we can pinpoint how well current strategies are working to maintain customer engagement and foster long-term loyalty.

### CLV Calculation
To calculate **Customer Lifetime Value (CLV)**, we use three key components:

1. **Average Purchase Value (APV)**: This is the mean revenue generated per purchase each month. It is calculated as:
   - **APV = Total Revenue / Total Purchases**
   - A high APV indicates that customers are making valuable purchases, which can be influenced by factors like product pricing and promotional discounts.

2. **Average Purchase Frequency (APF)**: This metric captures the average number of purchases a customer makes within a month. It is calculated by taking the average of each customer's monthly purchases:
   - **APF = Average Number of Purchases per Customer in a Month**
   - APF is crucial as it indicates how frequently customers are engaging with the brand. High APF values suggest strong brand engagement, with customers returning often.

3. **Average Customer Lifespan**: This represents the average duration (in years) a customer remains actively engaged with the brand. It is calculated by finding the time between a customer’s first and last purchase and averaging across all customers:
   - **Average Lifespan (Years) = Days between First and Last Purchase / 365**
   - A longer lifespan indicates that customers are staying with the brand for an extended period, contributing to sustained revenue.

Using these components, **Customer Lifetime Value (CLV)** is calculated as:
   - **CLV = APV * APF * Average Customer Lifespan (Years)**
   
This formula provides a holistic view of the total value that each customer can bring to the company, considering their spending habits, frequency of purchases, and length of engagement.

---

### Monthly Breakdown of Key Factors

1. **Average Purchase Value by Month**:
   - **Overview**: The APV fluctuates throughout the year, with significant peaks in January, March, and July where values exceed $40. The average purchase value is highest in January at 46.20, which then drops in February to 37.41. March experiences a slight recovery with an average of 40.58. The values fluctuate throughout the year, with another noticeable peak in July (40.82), and a significant low in December at 31.65. This variation in APV could be linked to seasonal promotions, high-priority campaigns, or holiday periods that encourage higher spending per transaction.
   - **Seasonal Patterns**: The high value in January suggests that customers may engage in post-holiday spending. The increase in July might reflect seasonal factors or mid-year promotional events. December’s lower average purchase value is interesting, as it is typically a high-sales month, indicating that purchases might be smaller in value, possibly due to discounts or holiday deals.
   - **Interpretation**: Higher APV months suggest that campaigns targeting these periods are effective in encouraging larger purchases. The drop in APV during other months may signal a need to maintain interest or enhance the appeal of products and services outside peak seasons.

2. **Average Purchase Frequency by Month**:
   - **Overview**: The APF varies, with November and December showing particularly high engagement, reaching up to 9.30 and 8.63, respectively. These values indicate that customers are making more purchases per month during these periods, likely due to seasonal or promotional events.
   - **Engagement Patterns**: Early months, such as January through April, display moderate purchase frequencies, averaging around 5 purchases per customer. This indicates consistent but not intensive engagement during these months.
   - **Interpretation**: The peaks in purchase frequency during November and December align with seasonal sales, which likely play a key role in boosting engagement. However, to create more balanced engagement, strategies to maintain frequency in non-peak months could be explored.

3. **Average Customer Lifespan**:
   - **Overview**: The average customer lifespan remains short and stable at around 0.08 years (approximately one month). This brief lifespan implies that many customers are making purchases only within a limited period before disengaging.
   - **Interpretation**: The short lifespan highlights a potential gap in retention efforts, as customers are not staying with the brand for extended periods. Improving the lifespan could significantly enhance overall CLV by encouraging repeat purchases over a longer timeframe.

4. **Customer Lifetime Value (CLV) by Month**:
   - **Overview**: CLV fluctuates significantly across months, with notable highs in January, July, November, and December ($21.13, $21.35, $27.28 and $22.45, respectively), while other months, such as February and June, show lower values around $15.
   - **Seasonal Impact**: CLV peaks during high-purchase months, indicating that promotions and targeted campaigns effectively increase customer value during these times.
   - **Interpretation**: The high CLV values in certain months show that campaigns can drive short-term engagement and revenue, but the fluctuations suggest that sustained engagement is lacking. A more balanced approach could help maintain a steady CLV across all months.

### Key Insights

1. **Seasonal Campaigns Significantly Boost CLV**: The highest CLV values are observed during peak promotional months (e.g., January and November), indicating that these campaigns effectively increase customer spending and engagement.
2. **Short Customer Lifespan Limits Long-Term CLV Growth**: Despite successful initial engagement, the short average lifespan suggests that customers disengage quickly. Enhancing retention strategies to prolong the lifespan could lead to more consistent revenue streams.
3. **Inconsistent CLV Trends Across the Year**: The sharp peaks and valleys in CLV reveal a reliance on seasonal promotions for customer engagement, suggesting that a more consistent strategy might yield steadier long-term results.

---

## Summary of Effectiveness of Current Retention Strategy

The current retention strategy is **effective in generating short-term engagement** but **falls short in sustaining long-term customer relationships**. While the seasonal campaigns successfully boost purchase frequency and value, the limited customer lifespan indicates that these efforts are not fostering prolonged engagement.

- **Effective Elements**:
   - **High Engagement During Campaigns**: Seasonal sales and targeted promotions are effective in driving repeat purchases, especially in months like January, July, and November. These efforts increase CLV during specific periods.
   - **Initial Attraction**: Promotional tactics successfully attract customers and encourage multiple purchases within the campaign period, indicating effective short-term engagement strategies.

- **Ineffective Elements**:
   - **Lack of Sustained Engagement**: The retention strategy lacks mechanisms to maintain customer interest post-campaign, resulting in a short average lifespan. This suggests that the strategy fails to foster loyalty beyond the initial purchase period.
   - **Inconsistent CLV**: Monthly CLV fluctuations highlight that engagement is not consistent year-round. Customers are not motivated to stay active outside promotional events, which limits long-term revenue potential.

Overall, while the strategy generates strong engagement during targeted campaigns, it lacks the continuity needed for sustained customer relationships, leading to missed opportunities for steady revenue growth.

---

## Recommendations for Further Action

1. **Implement a Tiered Loyalty Program to Foster Long-Term Engagement**:
   - **Objective**: Extend customer lifespan and drive repeat purchases beyond promotional periods.
   - **Action**: Introduce a tiered loyalty program that rewards customers based on their purchase frequency and amount. Offer perks like exclusive discounts, early access to new products, or rewards points that can be redeemed over time.
   - **Priority**: High — A loyalty program could help stabilize engagement, encouraging customers to return regularly and boosting CLV throughout the year.

2. **Personalized Post-Campaign Retention Strategies**:
   - **Objective**: Retain customers who engage during campaigns by encouraging repeat purchases after the event.
   - **Action**: Send personalized emails to customers who made purchases during campaigns, with follow-up offers or product recommendations tailored to their interests.
   - **Priority**: Medium — Personalized follow-ups can leverage the momentum from campaigns to keep customers engaged, extending their lifespan.

3. **Monthly Engagement Events to Normalize CLV**:
   - **Objective**: Reduce reliance on seasonal campaigns by driving regular engagement each month.
   - **Action**: Launch smaller, targeted engagement events each month, such as flash sales or exclusive deals, to encourage continuous customer activity.
   - **Priority**: Medium — Monthly events can prevent sharp drops in engagement and provide a more balanced approach to retaining customers.

4. **Data-Driven Personalization for Improved Retention**:
   - **Objective**: Enhance CLV by tailoring marketing efforts to individual customer preferences.
   - **Action**: Use customer purchase history and engagement data to create personalized offers, product suggestions, and reminders that align with each customer’s preferences.
   - **Priority**: High — Personalized marketing can increase engagement by delivering relevant content, encouraging repeat purchases, and building loyalty.

5. **Introduce a Subscription or Membership Program**:
   - **Objective**: Drive consistent revenue and strengthen customer relationships.
   - **Action**: Offer a membership model with benefits like free shipping, exclusive discounts, or VIP access. A subscription model could also encourage monthly engagement.
   - **Priority**: Low to Medium — While a subscription or membership program requires initial investment and testing, it could provide long-term stability in customer engagement and CLV.

6. **Regularly Monitor and Adjust CLV Metrics**:
   - **Objective**: Identify trends and adjust strategies to optimize CLV growth.
   - **Action**: Develop a dashboard to track monthly metrics, including APV, APF, and CLV. Regularly analyze the data to assess the effectiveness of retention efforts and make adjustments as needed.
   - **Priority**: High — Continuous monitoring allows for data-driven decision-making, enabling timely interventions to improve retention strategies.

7. **Customer Feedback Mechanism for Continuous Improvement**:
   - **Objective**: Gather insights into customer preferences and pain points for ongoing retention optimization.
   - **Action**: Collect feedback through surveys and reviews, focusing on satisfaction with purchasing processes, campaigns, and loyalty programs.
   - **Priority**: Medium — Customer feedback can guide future engagement tactics and highlight areas where retention efforts may need improvement.

---

# 5.1.1: Calculating and Evaluating the Customer Acquisition Cost (CAC) in Relation to Customer Lifetime Value (CLV)

In this step, we calculate the Customer Acquisition Cost (CAC) and compare it to the Customer Lifetime Value (CLV) to evaluate acquisition cost efficiency. A higher CLV-to-CAC ratio generally indicates more efficient customer acquisition.

## Step 1: Load Datasets and Convert Dates
We load the `orders` and `campaign_data` datasets. To ensure accurate comparisons, we convert the date columns (`order_time` in `orders` and `start_date`/`end_date` in `campaign_data`) to datetime format.

```python
import pandas as pd  

orders = pd.read_csv('../Cleaned_Datasets/orders.csv')  
campaign_data = pd.read_csv('../Cleaned_Datasets/synthetic_campaign_data.csv')  

orders['order_time'] = pd.to_datetime(orders['order_time'], errors='coerce')  
campaign_data['start_date'] = pd.to_datetime(campaign_data['start_date'], errors='coerce')  
campaign_data['end_date'] = pd.to_datetime(campaign_data['end_date'], errors='coerce')  
```

---

## Step 2: Calculate First Order Date for Each Customer
To identify new customers acquired during campaigns, we first calculate each customer’s first purchase date by grouping the `orders` data by `customer_id`.

```python
first_order_dates = orders.groupby('customer_id')['order_time'].min().reset_index()  
first_order_dates.columns = ['customer_id', 'first_order_date']  
```

---

## Step 3: Merge Campaign Data with First Order Dates
We merge `campaign_data` with `first_order_dates` on `customer_id` to identify customers who made their first purchase during active campaign periods.

```python
campaign_customers = pd.merge(campaign_data, first_order_dates, on='customer_id', how='inner')  
```

---

## Step 4: Identify New Customers Acquired During Campaigns
We filter the merged data to retain only customers whose first purchase date (`first_order_date`) falls within their campaign's active period (`start_date` to `end_date`). This subset represents new customers acquired during campaigns.

```python
new_customers_during_campaigns = campaign_customers[  
    (campaign_customers['first_order_date'] >= campaign_customers['start_date']) &  
    (campaign_customers['first_order_date'] <= campaign_customers['end_date'])  
]  
```

We then calculate the number of unique new customers acquired during campaigns.

```python
new_customers_count = new_customers_during_campaigns['customer_id'].nunique()  
print("New Customers Acquired during Campaigns:", new_customers_count)  
```

---

## Step 5: Calculate Total Campaign Cost
To calculate CAC, we first determine the total campaign cost by summing up all campaign costs from `campaign_data`.

```python
total_campaign_cost = campaign_data['campaign_cost'].sum()  
print("Total Campaign Cost:", total_campaign_cost)  
```

---

## Step 6: Calculate Customer Acquisition Cost (CAC)
The CAC is calculated by dividing the total campaign cost by the number of new customers acquired during campaigns.

```python
cac = total_campaign_cost / new_customers_count  
print("Customer Acquisition Cost (CAC):", cac)  
```

**Interpretation of CAC**:  
The CAC value calculated here represents the average cost of acquiring one new customer through campaigns. This value can be compared with CLV to assess the efficiency of acquisition costs.

```python
print(f"The calculated CAC is {cac:.2f}, which can now be compared with the CLV to assess acquisition efficiency.")  
```

---

### Step 7: Calculate CLV-to-CAC Ratio
Using the previously calculated **CLV** value (19.63), we calculate the **CLV-to-CAC ratio**:

```python
average_clv = 19.628361061243684  
clv_to_cac_ratio = average_clv / cac  
print("Customer Lifetime Value (CLV):", average_clv)  
print("Customer Acquisition Cost (CAC):", cac)  
print("CLV-to-CAC Ratio:", clv_to_cac_ratio)  
```

**Interpretation of CLV-to-CAC Ratio**:  
The CLV-to-CAC ratio helps evaluate the efficiency of customer acquisition costs. The general benchmark is:
- **≥3**: Favorable, indicating efficient acquisition costs.
- **1–3**: Moderate, indicating room for improvement.
- **<1**: Low, suggesting high acquisition costs relative to customer value.

```python
if clv_to_cac_ratio >= 3:
    print("The CLV-to-CAC ratio is favorable (>=3), indicating efficient acquisition costs.")
elif clv_to_cac_ratio >= 1:
    print("The CLV-to-CAC ratio is moderate. Consider improving CLV or reducing CAC.")
else:
    print("The CLV-to-CAC ratio is low (<1), suggesting that acquisition costs may be too high relative to customer value.")
```

<img width="916" alt="image" src="https://github.com/user-attachments/assets/f6381112-aeb0-4a45-b2e1-4f1c89924166">

---

## Analysis of Customer Acquisition Cost (CAC) and CLV-to-CAC Ratio

The goal of this analysis is to assess the efficiency of acquisition costs during promotional campaigns by comparing the **Customer Acquisition Cost (CAC)** with the **Customer Lifetime Value (CLV)**.

**Customer Acquisition Cost (CAC)** represents the average cost incurred to acquire a new customer through campaign efforts. It is calculated by dividing the total campaign expenses by the number of new customers gained during these promotional periods. A lower CAC means it costs less to acquire each customer, which can be desirable if the acquired customers bring high long-term value to the business.

To evaluate if these acquisition costs are worthwhile, the **CLV-to-CAC Ratio** is used. This ratio compares the expected revenue a customer will bring throughout their relationship with the brand (CLV) against the cost of acquiring them (CAC). It provides insight into whether the company’s marketing spend is being used effectively.

---

### Insights from the Analysis

1. **New Customer Acquisition through Campaigns**:
   The analysis identified the number of unique new customers acquired during the campaigns by filtering for customers whose first purchase occurred within the campaign period. This metric helps to understand how effective the campaigns are in attracting new customers.

2. **Total Campaign Costs**:
   By summing all campaign-related expenses, we gain a clear view of the investment made in customer acquisition efforts. This total cost is an essential factor for calculating CAC.

3. **Calculation of CAC**:
   Dividing the total campaign cost by the number of new customers acquired gives us the average CAC, representing the cost per customer. A high CAC indicates that acquisition is expensive relative to the volume of new customers gained, while a low CAC implies a more cost-effective acquisition strategy.

4. **CLV-to-CAC Ratio**:
   The **CLV-to-CAC Ratio** is a critical metric in evaluating acquisition efficiency. A high CLV-to-CAC ratio (≥3) typically suggests that acquisition costs are justified and that the customers acquired bring substantial long-term value. A moderate ratio (between 1 and 3) may indicate room for improvement in either CLV or CAC. A low ratio (<1), as observed in this analysis, implies that the cost to acquire customers may be too high relative to the revenue they generate.

5. **Interpretation of Findings**:
   In this case, the low CLV-to-CAC ratio (<1) suggests that **current acquisition costs may not be sustainable**, as the lifetime value generated by these customers does not justify the high acquisition costs. This result highlights a potential inefficiency in campaign spending, indicating that the brand is spending more on acquiring customers than they are likely to bring in revenue.

---

### Conclusion:
Since the **CLV-to-CAC Ratio** is low, it is essential to dig deeper into the **Customer Lifetime Value (CLV)** by breaking it down across various customer segments. Analyzing CLV by attributes such as **age**, **gender**, **campaign type**, and **engagement level** allows us to pinpoint specific segments that may be driving profitability or, conversely, adding to acquisition inefficiency. This segmented analysis will highlight which customer groups are bringing the most value to the brand and which may need more focused retention strategies to enhance their lifetime value.

By identifying high-CLV segments, the company can tailor its acquisition and retention strategies to attract and retain these profitable groups, ultimately improving the overall CLV-to-CAC ratio. For low-CLV segments, this analysis will help the company make informed decisions on whether to adjust acquisition spending or implement targeted initiatives to increase engagement and value.

Therefore, in the next step, we will conduct a **detailed CLV analysis segmented by age, gender, campaign type, and engagement level**. This will enable a more precise approach to customer acquisition and retention, ensuring that resources are allocated to strategies that maximize profitability and sustain long-term customer relationships.

---

# 5.2 Analyzing Customer Lifetime Value (CLV) by Age

In this step, we analyze Customer Lifetime Value (CLV) across different age groups. This breakdown helps us understand how customer value varies by age, offering insights into customer behavior and potential targeting strategies for each demographic.

## Step 1: Load Data and Prepare Sales Data
We load the `customer_data`, `orders_data`, and `products_cleaned` datasets. By merging `orders_data` with `products_cleaned`, we obtain the `price_actual` for each product in `sales_data`.

```python
import pandas as pd  
import matplotlib.pyplot as plt  
import seaborn as sns  
import warnings  
warnings.filterwarnings('ignore')  

customer_data = pd.read_csv('../Cleaned_Datasets/customers_sg.csv')  
orders_data = pd.read_csv('../Cleaned_Datasets/orders.csv')  
products_cleaned = pd.read_csv('../Cleaned_Datasets/products.csv')  

sales_data = pd.merge(orders_data, products_cleaned[['product_id', 'price_actual']], on='product_id', how='left')  
sales_data.head()  
```

---

## Step 2: Define Age Groups
We create age groups by defining bins and labels, then assign each customer to an age group based on the `age` column in `customer_data`.

```python
bins = [0, 18, 24, 34, 44, 54, 64, 100]  
labels = ['Under 18', '18-24', '25-34', '35-44', '45-54', '55-64', '65+']  
customer_data['age_group'] = pd.cut(customer_data['age'], bins=bins, labels=labels, right=False)  
```

We merge this age group information with `sales_data` on `customer_id`.

```python
sales_data = sales_data.merge(customer_data[['customer_id', 'age_group']], on='customer_id', how='left')  
```

---

## Step 3: Calculate Revenue Per Order
Revenue per order is calculated by subtracting any `additional_discount` from the `price_actual`.

```python
sales_data['revenue'] = sales_data['price_actual'] - sales_data['additional_discount']  
```

---

## Step 4: Aggregate Data by Age Group
We calculate total revenue and total unique purchases for each age group. From this, we derive the **Average Purchase Value (APV)** by dividing `total_revenue` by `total_purchases`.

```python
age_grouped = sales_data.groupby('age_group').agg(  
    total_revenue=('revenue', 'sum'),  
    total_purchases=('order_id', 'nunique')  
).reset_index()  

age_grouped['average_purchase_value'] = age_grouped['total_revenue'] / age_grouped['total_purchases']  
```

---

## Step 5: Calculate Average Purchase Frequency (APF)
We determine **Average Purchase Frequency (APF)** by calculating the mean number of purchases per customer within each age group.

```python
purchases_per_customer = sales_data.groupby(['customer_id', 'age_group'])['order_id'].nunique().reset_index()  
average_purchase_frequency = purchases_per_customer.groupby('age_group')['order_id'].mean().reset_index()  
average_purchase_frequency.rename(columns={'order_id': 'average_purchase_frequency'}, inplace=True)  
```

This result is merged with `age_grouped`.

```python
age_grouped = age_grouped.merge(average_purchase_frequency, on='age_group', how='left')  
```

---

## Step 6: Calculate Average Customer Lifespan
We calculate each customer’s lifespan (in days) based on their first and last purchase dates and determine the average lifespan in years for each age group.

```python
sales_data['order_time'] = pd.to_datetime(sales_data['order_time'], errors='coerce')  
customer_lifespans = sales_data.groupby(['customer_id', 'age_group'])['order_time'].agg(['min', 'max']).reset_index()  
customer_lifespans['lifespan'] = (customer_lifespans['max'] - customer_lifespans['min']).dt.days  

average_customer_lifespan = customer_lifespans.groupby('age_group')['lifespan'].mean().reset_index()  
average_customer_lifespan['average_customer_lifespan_years'] = average_customer_lifespan['lifespan'] / 365  
```

The result is merged with `age_grouped`.

```python
age_grouped = age_grouped.merge(average_customer_lifespan[['age_group', 'average_customer_lifespan_years']], on='age_group', how='left')  
```

---

## Step 7: Calculate Customer Lifetime Value (CLV) by Age Group
Using **Average Purchase Value (APV)**, **Average Purchase Frequency (APF)**, and **Average Customer Lifespan (ACL)**, we calculate **Customer Lifetime Value (CLV)** for each age group.

```python
age_grouped['customer_lifetime_value'] = (  
    age_grouped['average_purchase_value'] *  
    age_grouped['average_purchase_frequency'] *  
    age_grouped['average_customer_lifespan_years']  
)  
```

We then output the key metrics for each age group.

```python
print(age_grouped[['age_group', 'total_revenue', 'total_purchases', 'average_purchase_value',  
                   'average_purchase_frequency', 'average_customer_lifespan_years',  
                   'customer_lifetime_value']])  
```

---

## Step 8: Visualize Metrics by Age Group
To gain insights, we plot the key metrics by age group using a 2x2 grid layout. Metrics plotted include **Average Purchase Value**, **Average Purchase Frequency**, **Average Customer Lifespan**, and **Customer Lifetime Value**.

```python
fig, axes = plt.subplots(2, 2, figsize=(16, 12))  
fig.patch.set_facecolor('white')  
```

Each metric is plotted using a bar plot, with labeled values for clarity.

```python
plt.suptitle("Customer Lifetime Value (CLV) by Age Group", fontsize=25, fontweight='bold', y=1)  
plt.subplots_adjust(top=0.3)  
plt.tight_layout()  
plt.show()  
```

<img width="563" alt="image" src="https://github.com/user-attachments/assets/a8c13a4c-582f-48f3-8b42-e4718af77458">

![image](https://github.com/user-attachments/assets/d7f68568-7e94-4dc0-b727-9d35ce6da365)

---

## Analysis of Customer Lifetime Value (CLV) Based on Age Group

Analyzing **Customer Lifetime Value (CLV)** based on age group provides insights into which age segments bring the highest value to the company and which may require different engagement strategies. By examining metrics like average purchase value, purchase frequency, customer lifespan, and CLV for each age group, we can identify high-value segments and opportunities for improvement in customer engagement and retention.

---

### General Observations

1. **Average Purchase Value (APV) by Age Group**:
   - The **65+ age group** has the highest average purchase value at $47.85, which suggests they are inclined to make fewer but higher-value purchases.
   - The **Under 18** age group has the lowest APV at $18.33, possibly due to lower spending power or different purchasing preferences.
   - **Interpretation**: High APV in older age groups indicates a potential to enhance engagement among these customers with premium or high-value offerings.

2. **Average Purchase Frequency (APF) by Age Group**:
   - The **25-34** age group shows the highest purchase frequency at 15.79 purchases per year, indicating a highly engaged segment.
   - In contrast, the **Under 18** and **65+** age groups exhibit very low purchase frequencies (0.15 and 0.20, respectively).
   - **Interpretation**: Younger customers may have limited spending frequency, while older customers might benefit from incentives to increase engagement frequency.

3. **Average Customer Lifespan by Age Group**:
   - The **25-34** age group also has the longest customer lifespan at 0.65 years, while the **65+** group has the shortest at 0.54 years.
   - **Interpretation**: The 25-34 age group not only engages frequently but also maintains a longer relationship with the brand, making them a crucial demographic for CLV.

4. **Customer Lifetime Value (CLV) by Age Group**:
   - The **25-34** age group has the highest CLV at $375.94, followed by the 35-44 age group at $272.61.
   - The **Under 18** and **65+** age groups contribute the lowest CLV values at $1.58 and $5.26, respectively.
   - **Interpretation**: The highest CLV in the 25-34 age group indicates this demographic as a prime target for retention strategies, while the lower CLV in older and younger age groups suggests potential areas to enhance value through tailored engagement.

---

### Key Insights

1. **High Value in the 25-34 Age Group**: The 25-34 age group shows strong engagement, high purchase frequency, and the longest customer lifespan, leading to the highest CLV. This segment is highly valuable and should be prioritized for sustained engagement.

2. **Opportunities to Improve CLV for Younger and Older Age Groups**: The Under 18 and 65+ age groups exhibit low engagement levels, short lifespans, and minimal CLV contributions. Targeted strategies are needed to drive engagement and increase their overall value.

3. **Potential to Increase APF in the 65+ Age Group**: While the 65+ group has a high average purchase value, their low purchase frequency limits their CLV. Introducing incentives to increase their purchase frequency could enhance their overall lifetime value.

---

## Summary of Effectiveness of Current Retention Strategy

The current retention strategy appears to be **highly effective for the 25-34 age group** but **less effective for younger and older age segments**. While the brand successfully engages the 25-34 demographic with frequent purchases and longer relationships, it struggles to maintain similar engagement levels among the Under 18 and 65+ age groups.

- **Effective Aspects**:
   - The strategy effectively engages the 25-34 demographic, yielding the highest CLV due to strong purchase frequency and customer lifespan.
   - The 35-44 age group also shows relatively high CLV, benefiting from similar engagement and retention efforts.

- **Ineffective Aspects**:
   - The retention approach does not sufficiently engage the Under 18 and 65+ age groups, leading to low CLV in these segments.
   - Limited focus on incentivizing higher purchase frequency in older customers or enhancing the spending power of younger customers contributes to lower value in these demographics.

Overall, while the strategy demonstrates success in key demographics, addressing gaps in engagement with younger and older customers could enhance overall brand value.

---

## Recommendations for Further Action

1. **Tailor Loyalty Programs for Different Age Segments**:
   - **Goal**: Increase engagement and CLV across all age groups.
   - **Action**: Implement age-specific loyalty programs. For instance, the 25-34 and 35-44 groups could receive tiered benefits that reward frequent purchases, while the 65+ group might benefit from a referral incentive program encouraging family shopping.
   - **Priority**: High — segmenting loyalty programs ensures relevance across diverse demographics, maximizing engagement and value.

2. **Introduce Educational Campaigns for Younger Customers (Under 18)**:
   - **Goal**: Foster early brand affinity and improve engagement with younger customers.
   - **Action**: Run campaigns that emphasize educational content, product tutorials, or loyalty rewards targeting younger customers to build early connections and increase APF.
   - **Priority**: Medium — fostering early brand engagement with young customers can build long-term loyalty.

3. **Incentivize Frequent Purchases in Older Age Groups (65+)**:
   - **Goal**: Increase purchase frequency and CLV in the 65+ age group.
   - **Action**: Offer special incentives or discounts for repeat purchases within a certain period to encourage higher frequency among older customers.
   - **Priority**: Medium — by addressing the low APF in the 65+ group, this action can increase CLV in a segment with high spending potential.

4. **Regularly Track CLV by Age Segment**:
   - **Goal**: Continuously monitor the effectiveness of retention strategies across age groups.
   - **Action**: Develop a dashboard to track CLV metrics segmented by age, allowing timely adjustments to strategies based on real-time insights.
   - **Priority**: High — ongoing tracking supports data-driven adjustments, optimizing retention efforts across all age groups.

5. **Develop Personalized Marketing for High-Value Segments (25-34)**:
   - **Goal**: Sustain high engagement in the 25-34 segment to maintain its strong CLV.
   - **Action**: Use purchase history and engagement data to create personalized offers for the 25-34 demographic, keeping this high-value segment actively engaged with tailored content.
   - **Priority**: High — personalized marketing can reinforce the brand's connection with its most valuable demographic, further enhancing retention.

By implementing these recommendations, the brand can strengthen its retention strategy across all age groups, boosting CLV, especially in segments currently showing lower engagement. This targeted approach will ensure the brand's retention efforts are both efficient and relevant to each demographic.

---

# 5.3: Analyzing Customer Lifetime Value (CLV) by Gender

In this step, we analyze Customer Lifetime Value (CLV) across different genders. This breakdown helps us understand customer value by gender, providing insights into potential gender-based marketing strategies.

## Step 1: Load Data and Prepare Sales Data
We load the `customer_data`, `orders_data`, and `products_cleaned` datasets. By merging `orders_data` with `products_cleaned`, we include `price_actual` for each product in `sales_data`.

```python
import pandas as pd  
import matplotlib.pyplot as plt  
import seaborn as sns  
import warnings  
warnings.filterwarnings('ignore')  

customer_data = pd.read_csv('../Cleaned_Datasets/customers_sg.csv')  
orders_data = pd.read_csv('../Cleaned_Datasets/orders.csv')  
products_cleaned = pd.read_csv('../Cleaned_Datasets/products.csv')  

sales_data = pd.merge(orders_data, products_cleaned[['product_id', 'price_actual']], on='product_id', how='left')  
```

To enable date-based calculations, we convert `order_time` to datetime format, and we add gender information from `customer_data` to `sales_data`.

```python
sales_data['order_time'] = pd.to_datetime(sales_data['order_time'], errors='coerce')  
sales_data = sales_data.merge(customer_data[['customer_id', 'gender']], on='customer_id', how='left')  
```

---

## Step 2: Calculate Revenue per Order
Revenue per order is calculated by subtracting any `additional_discount` from the `price_actual`. We handle cases where `additional_discount` might be missing by setting a default of 0.

```python
sales_data['revenue'] = sales_data['price_actual'] - sales_data.get('additional_discount', 0)  
```

---

## Step 3: Aggregate Data by Gender
To understand spending and purchasing patterns, we calculate total revenue and unique purchases by gender. From this, we derive the **Average Purchase Value (APV)** by dividing `total_revenue` by `total_purchases`.

```python
gender_grouped = sales_data.groupby('gender').agg(  
    total_revenue=('revenue', 'sum'),  
    total_purchases=('order_id', 'nunique')  
).reset_index()  

gender_grouped['average_purchase_value'] = gender_grouped['total_revenue'] / gender_grouped['total_purchases']  
```

---

## Step 4: Calculate Average Purchase Frequency (APF)
We determine **Average Purchase Frequency (APF)** by calculating the mean number of unique purchases per customer within each gender group.

```python
purchases_per_customer = sales_data.groupby(['customer_id', 'gender'])['order_id'].nunique().reset_index()  
average_purchase_frequency = purchases_per_customer.groupby('gender')['order_id'].mean().reset_index()  
average_purchase_frequency.rename(columns={'order_id': 'average_purchase_frequency'}, inplace=True)  
```

This result is merged with `gender_grouped`.

```python
gender_grouped = gender_grouped.merge(average_purchase_frequency, on='gender', how='left')  
```

---

## Step 5: Calculate Average Customer Lifespan (ACL)
We calculate each customer’s lifespan in days based on their first and last purchase dates, and then determine the average lifespan in years for each gender.

```python
customer_lifespans = sales_data.groupby(['customer_id', 'gender'])['order_time'].agg(['min', 'max']).reset_index()  
customer_lifespans['lifespan'] = (customer_lifespans['max'] - customer_lifespans['min']).dt.days  

average_customer_lifespan = customer_lifespans.groupby('gender')['lifespan'].mean().reset_index()  
average_customer_lifespan['average_customer_lifespan_years'] = average_customer_lifespan['lifespan'] / 365  
```

This result is merged with `gender_grouped`.

```python
gender_grouped = gender_grouped.merge(average_customer_lifespan[['gender', 'average_customer_lifespan_years']], on='gender', how='left')  
```

---

## Step 6: Calculate Customer Lifetime Value (CLV) by Gender
Using **Average Purchase Value (APV)**, **Average Purchase Frequency (APF)**, and **Average Customer Lifespan (ACL)**, we calculate **Customer Lifetime Value (CLV)** for each gender.

```python
gender_grouped['customer_lifetime_value'] = (  
    gender_grouped['average_purchase_value'] *  
    gender_grouped['average_purchase_frequency'] *  
    gender_grouped['average_customer_lifespan_years']  
)  
```

We then output the key metrics for each gender.

```python
print(gender_grouped[['gender', 'total_revenue', 'total_purchases', 'average_purchase_value',  
                      'average_purchase_frequency', 'average_customer_lifespan_years',  
                      'customer_lifetime_value']])  
```

---

## Step 7: Visualize Metrics by Gender
We use a 2x2 grid of bar plots to display key metrics: **Average Purchase Value (APV)**, **Average Purchase Frequency (APF)**, **Average Customer Lifespan (ACL)**, and **Customer Lifetime Value (CLV)** by gender.

```python
fig, axes = plt.subplots(2, 2, figsize=(16, 12))  
fig.patch.set_facecolor('white')  
```

Each metric is plotted using a bar plot, with labeled values for clarity. The color palette differentiates genders for visual distinction.

```python
plt.suptitle("Customer Lifetime Value (CLV) by Gender", fontsize=25, fontweight='bold', y=1)  
plt.subplots_adjust(top=0.3)  
plt.tight_layout()  
plt.show()  
```

<img width="558" alt="image" src="https://github.com/user-attachments/assets/50c43a4b-02ff-44ee-b43f-01d13bb9a8c9">

![image](https://github.com/user-attachments/assets/eb91db24-2063-488e-8306-99e474f6482a)

---

## Analysis of Customer Lifetime Value Based on Gender

The analysis of Customer Lifetime Value (CLV) based on gender provides insights into spending behavior, purchase frequency, engagement duration, and overall value contribution of male and female customers. CLV is derived from three key components: average purchase value, average purchase frequency, and average customer lifespan. These components reflect how much, how often, and for how long customers engage with the brand.

### General Observations

1. **Average Purchase Value by Gender**:
   - **Observation**: Female customers have a slightly higher average purchase value of 37.40$ compared to male customers, who have an average purchase value of 36.55$.
   - **Interpretation**: Female customers tend to spend marginally more per transaction. This could be influenced by product preferences, with certain items potentially being more popular among female customers.

2. **Average Purchase Frequency by Gender**:
   - **Observation**: Female customers exhibit a higher average purchase frequency (42.50) than male customers (37.33).
   - **Interpretation**: This suggests that female customers are more engaged with the brand and make purchases more frequently. This pattern could indicate effective targeting of female customers through marketing or product offerings that resonate more with this demographic.

3. **Average Customer Lifespan by Gender**:
   - **Observation**: The average customer lifespan is similar across genders, with female customers showing a slightly longer engagement period (0.62 years) than male customers (0.61 years).
   - **Interpretation**: The minimal difference in customer lifespan suggests that both male and female customers have similar retention rates, with gender not being a strong differentiator in terms of engagement duration.

4. **Customer Lifetime Value (CLV) by Gender**:
   - **Observation**: Female customers have a higher CLV, amounting to 988.10$, compared to male customers, whose CLV is 837.75$. This difference is primarily driven by higher purchase frequency and average purchase value among female customers.
   - **Interpretation**: Female customers are generating more lifetime value due to higher engagement, suggesting that strategies targeting female customers could yield better returns on investment.

### Key Insights

1. **Female Customers Contribute Higher CLV**: Female customers show both a higher purchase frequency and a slightly higher purchase value, resulting in a significantly greater CLV compared to male customers.
2. **Similar Retention Across Genders**: Both male and female customers have a similar lifespan, indicating consistent engagement levels across genders.
3. **Greater Engagement Among Female Customers**: Female customers' higher purchase frequency suggests a stronger relationship with the brand, possibly due to tailored marketing campaigns or product offerings that appeal more to female customers.

---

## Summary of Effectiveness of Current Retention Strategy

The current retention strategy appears more effective with female customers, as reflected by their higher purchase frequency and CLV. While both genders have similar retention durations, female customers show greater engagement and spending behavior, indicating a successful alignment of the brand's offerings with female preferences. However, the strategy may be less effective in maximizing engagement among male customers, as they demonstrate lower purchase frequency and CLV.

- **Effective Aspects**:
   - The strategy successfully drives higher engagement and lifetime value among female customers.
   - Retention rates are comparable across genders, indicating a balanced approach to customer retention.

- **Areas for Improvement**:
   - Lower CLV and purchase frequency among male customers suggest potential untapped opportunities.
   - The current strategy might benefit from a more targeted approach to boost male customer engagement.

---

## Recommendations for Further Action

1. **Develop Gender-Specific Marketing Campaigns**:
   - **Goal**: Increase male customer engagement and boost overall CLV by tailoring marketing efforts.
   - **Action**: Design campaigns that cater to the interests and preferences of male customers, such as promotions on products more frequently purchased by male customers or incentives for repeat purchases.
   - **Priority**: High — Targeted campaigns can potentially elevate male customer CLV to match female engagement levels.

2. **Enhance Product Recommendations and Personalization**:
   - **Goal**: Drive more frequent purchases and increase average purchase value across both genders.
   - **Action**: Utilize customer data to offer personalized recommendations based on past purchases and browsing history, encouraging cross-selling and upselling opportunities.
   - **Priority**: Medium — Personalized experiences can boost both purchase frequency and transaction values, increasing CLV.

3. **Offer Loyalty Rewards to Strengthen Engagement**:
   - **Goal**: Encourage sustained engagement and long-term retention across all customer demographics.
   - **Action**: Implement a loyalty program that rewards customers for repeat purchases, offering exclusive benefits like discounts, early access to sales, or special rewards for milestone purchases.
   - **Priority**: Medium — A well-structured loyalty program can drive higher engagement and extend customer lifespan.

4. **Explore Product Line Expansion for Male Customers**:
   - **Goal**: Attract and retain male customers by diversifying product offerings to better suit their preferences.
   - **Action**: Conduct market research to identify product categories with strong male interest and consider introducing or expanding product lines in these areas.
   - **Priority**: High — Catering to male customers' preferences could increase engagement and drive a balanced CLV across genders.

5. **Monitor and Adjust Campaign Performance by Gender**:
   - **Goal**: Continuously refine marketing strategies based on real-time data to optimize performance.
   - **Action**: Track campaign performance separately for male and female customers, using insights to adjust targeting, messaging, and product promotions.
   - **Priority**: High — Continuous monitoring and adjustments ensure that marketing investments are aligned with customer responses, maximizing returns.

6. **Leverage Female Customer Advocacy**:
   - **Goal**: Capitalize on the higher engagement and CLV among female customers by encouraging word-of-mouth referrals.
   - **Action**: Launch referral programs or social media campaigns that incentivize female customers to refer friends and family, potentially attracting more high-CLV customers.
   - **Priority**: Medium — Leveraging female customers as brand advocates can bring in new customers with similar engagement potential.

By implementing these recommendations, the brand can further optimize its customer retention and engagement strategy, improving CLV across genders and maximizing return on marketing investments.

---

# 5.4 Customer Lifetime Value (CLV) by Engagement Level (High vs Low Engagement)

In this step, we analyze Customer Lifetime Value (CLV) across different engagement levels (High vs. Low Engagement). By examining CLV by engagement, we can identify the impact of customer engagement on lifetime value.

## Step 1: Define Engagement Levels
We define engagement levels based on the sum of key engagement metrics (`open_count_last_30_days`, `login_count_last_30_days`, and `checkout_count_last_30_days`). Customers with a `total_engagement` score above the median are categorized as **High Engagement**; others are categorized as **Low Engagement**.

``` python
customer_data['total_engagement'] = (customer_data['open_count_last_30_days'] +  
                                     customer_data['login_count_last_30_days'] +  
                                     customer_data['checkout_count_last_30_days'])  

median_total_engagement = customer_data['total_engagement'].median()  
customer_data['engagement_level'] = customer_data['total_engagement'].apply(  
    lambda x: 'High Engagement' if x > median_total_engagement else 'Low Engagement'  
)  
```

We merge this engagement level information with `sales_data`.

``` python
sales_data = sales_data.merge(customer_data[['customer_id', 'engagement_level']], on='customer_id', how='left')  
```

---

## Step 2: Calculate Revenue per Order
Revenue per order is calculated by subtracting any `additional_discount` from `price_actual`. We handle cases where `additional_discount` might be missing by setting a default of 0.

``` python
sales_data['revenue'] = sales_data['price_actual'] - sales_data.get('additional_discount', 0)  
```

---

## Step 3: Aggregate Data by Engagement Level
To understand purchasing patterns by engagement level, we calculate total revenue and unique purchases for each engagement level. From this, we derive the **Average Purchase Value (APV)** by dividing `total_revenue` by `total_purchases`.

``` python
engagement_grouped = sales_data.groupby('engagement_level').agg(  
    total_revenue=('revenue', 'sum'),  
    total_purchases=('order_id', 'nunique')  
).reset_index()  

engagement_grouped['average_purchase_value'] = engagement_grouped['total_revenue'] / engagement_grouped['total_purchases']  
```

---

## Step 4: Calculate Average Purchase Frequency (APF)
We determine **Average Purchase Frequency (APF)** by calculating the mean number of purchases per customer within each engagement level.

``` python
purchases_per_customer = sales_data.groupby(['customer_id', 'engagement_level'])['order_id'].nunique().reset_index()  
average_purchase_frequency = purchases_per_customer.groupby('engagement_level')['order_id'].mean().reset_index()  
average_purchase_frequency.rename(columns={'order_id': 'average_purchase_frequency'}, inplace=True)  
```

This result is merged with `engagement_grouped`.

``` python
engagement_grouped = engagement_grouped.merge(average_purchase_frequency, on='engagement_level', how='left')  
```

---

## Step 5: Calculate Average Customer Lifespan (ACL)
We calculate each customer’s lifespan in days based on their first and last purchase dates, and then determine the average lifespan in years for each engagement level.

``` python
customer_lifespans = sales_data.groupby(['customer_id', 'engagement_level'])['order_time'].agg(['min', 'max']).reset_index()  
customer_lifespans['lifespan'] = (customer_lifespans['max'] - customer_lifespans['min']).dt.days  

average_customer_lifespan = customer_lifespans.groupby('engagement_level')['lifespan'].mean().reset_index()  
average_customer_lifespan['average_customer_lifespan_years'] = average_customer_lifespan['lifespan'] / 365  
```

This result is merged with `engagement_grouped`.

``` python
engagement_grouped = engagement_grouped.merge(average_customer_lifespan[['engagement_level', 'average_customer_lifespan_years']], on='engagement_level', how='left')  
```

---

## Step 6: Calculate Customer Lifetime Value (CLV) by Engagement Level
Using **Average Purchase Value (APV)**, **Average Purchase Frequency (APF)**, and **Average Customer Lifespan (ACL)**, we calculate **Customer Lifetime Value (CLV)** for each engagement level.

``` python
engagement_grouped['customer_lifetime_value'] = (  
    engagement_grouped['average_purchase_value'] *  
    engagement_grouped['average_purchase_frequency'] *  
    engagement_grouped['average_customer_lifespan_years']  
)  
```

We then output the key metrics for each engagement level.

``` python
print(engagement_grouped[['engagement_level', 'total_revenue', 'total_purchases', 'average_purchase_value',  
                          'average_purchase_frequency', 'average_customer_lifespan_years',  
                          'customer_lifetime_value']])  
```

---

## Step 7: Visualize Metrics by Engagement Level
We use a 2x2 grid of bar plots to display key metrics: **Average Purchase Value (APV)**, **Average Purchase Frequency (APF)**, **Average Customer Lifespan (ACL)**, and **Customer Lifetime Value (CLV)** by engagement level.

``` python
fig, axes = plt.subplots(2, 2, figsize=(16, 12))  
fig.patch.set_facecolor('white')  
```

Each metric is plotted using a bar plot, with labeled values for clarity. The color palette differentiates engagement levels: green for High Engagement and orange for Low Engagement.

``` python
plt.suptitle("Customer Lifetime Value (CLV) by Engagement Level", fontsize=25, fontweight='bold', y=1)  
plt.subplots_adjust(top=0.3)  
plt.tight_layout()  
plt.show()  
```

<img width="623" alt="image" src="https://github.com/user-attachments/assets/27df367a-59e3-4ed1-86ef-5ef9a2dda70e">

![image](https://github.com/user-attachments/assets/8f044d23-8bad-444d-aab1-1127ac028cf9)

---

## Analysis of Customer Lifetime Value (CLV) Based on Engagement Level (High vs Low Engagement)

This analysis evaluates **Customer Lifetime Value (CLV)** across different engagement levels—**High Engagement** and **Low Engagement**. Engagement level is a significant indicator of how frequently and consistently customers interact with the brand, impacting their purchase frequency, average purchase value, and overall lifespan with the brand.

---

### General Observations

1. **Average Purchase Value by Engagement Level**:
   - **Overview**: Both high and low engagement groups show similar average purchase values, with only a slight difference ($36.85 for high engagement vs. $37.94 for low engagement).
   - **Interpretation**: This similarity suggests that both groups spend comparably per transaction. Therefore, the difference in overall CLV is likely influenced more by frequency and lifespan rather than individual purchase value.

2. **Average Purchase Frequency by Engagement Level**:
   - **Overview**: Customers with high engagement levels have an average purchase frequency of 72.37, while those with low engagement average only 9.19 purchases.
   - **Interpretation**: The stark contrast in purchase frequency indicates that high-engagement customers are significantly more active, which directly enhances their CLV. This suggests that fostering frequent interactions is key to improving lifetime value.

3. **Average Customer Lifespan by Engagement Level**:
   - **Overview**: High-engagement customers have an average lifespan of 0.78 years, compared to 0.47 years for low-engagement customers.
   - **Interpretation**: High engagement not only encourages frequent purchases but also extends the customer's relationship with the brand. This longer lifespan further contributes to higher CLV.

4. **Customer Lifetime Value (CLV) by Engagement Level**:
   - **Overview**: The CLV for high-engagement customers is $2075.01, drastically higher than the $162.74 for low-engagement customers.
   - **Interpretation**: High engagement yields a substantial return in CLV, underscoring the importance of engagement-focused retention strategies. The substantial difference in CLV indicates that customer engagement level is a critical driver of long-term profitability.

---

### Key Insights

1. **Engagement Level Directly Impacts CLV**: Customers with high engagement demonstrate a significantly higher CLV due to increased purchase frequency and longer customer lifespan.
2. **Retention through Frequent Engagement**: The data shows that boosting engagement frequency can lead to substantial improvements in CLV, as high-engagement customers are not only more active but also maintain a longer relationship with the brand.
3. **Sustained Engagement Yields Greater Profitability**: The long lifespan and high purchase frequency of engaged customers underscore the financial benefits of investing in strategies that encourage continuous interaction.

---

## Summary of Effectiveness of Current Retention Strategy

The current retention strategy appears **effective in driving engagement among high-value customers** but may fall short in fostering engagement across the broader customer base. The high CLV for engaged customers demonstrates the value of engagement-focused strategies; however, the low CLV among less engaged customers suggests that more can be done to uplift this group.

- **Effective Aspects**:
   - The strategy effectively maximizes value among already engaged customers, as seen by the high CLV, purchase frequency, and lifespan for this group.
   - High-engagement campaigns and touchpoints seem to be successful for customers who are already interacting frequently with the brand.

- **Ineffective Aspects**:
   - The retention strategy lacks elements to convert low-engagement customers into high-engagement ones. This leads to a wide gap in CLV between the two groups.
   - Limited efforts to boost engagement frequency and lifespan in the low-engagement group result in a significant disparity in lifetime value.

Overall, while the strategy excels with engaged customers, it requires expansion to encompass and uplift the low-engagement segment to achieve more balanced CLV growth across all customer groups.

---

## Recommendations for Further Action

1. **Expand Engagement Programs to Low-Engagement Customers**:
   - **Goal**: Increase CLV among low-engagement customers by encouraging more frequent interactions.
   - **Action**: Introduce personalized engagement campaigns targeted at low-engagement customers, including incentives like discounts on next purchases or loyalty points for more frequent shopping.
   - **Priority**: High — improving engagement among this group could significantly enhance overall CLV.

2. **Develop a Tiered Loyalty Program to Encourage Frequent Purchases**:
   - **Goal**: Increase purchase frequency across both engagement levels, with a focus on boosting CLV.
   - **Action**: Implement a tiered loyalty program that rewards customers based on their purchase frequency and engagement level. Higher engagement levels unlock additional benefits such as free shipping, exclusive access to products, or bonus points.
   - **Priority**: High — a loyalty program tailored to engagement can encourage more frequent shopping and sustain long-term relationships.

3. **Incorporate Personalized Retention Touchpoints Based on Engagement Level**:
   - **Goal**: Tailor retention strategies to the specific behaviors of high and low-engagement customers.
   - **Action**: Use personalized messaging and offers to re-engage low-engagement customers and further incentivize high-engagement customers. For example, send reminders for discounts to low-engagement customers and offer exclusive early access to sales for high-engagement customers.
   - **Priority**: Medium — targeted personalization can improve relevance, encouraging higher interaction rates.

4. **Analyze Customer Feedback and Behavior Patterns for Low-Engagement Customers**:
   - **Goal**: Understand the barriers preventing low-engagement customers from frequent interactions.
   - **Action**: Collect feedback through surveys or analyze behavior patterns to identify why low-engagement customers are less active. Adjust campaigns and engagement efforts based on these insights to better address their needs.
   - **Priority**: Medium — understanding customer challenges can guide more effective engagement strategies.

5. **Launch a Re-Engagement Campaign Targeted at Dormant Customers**:
   - **Goal**: Reactivate low-engagement customers who have made few purchases and increase their purchase frequency.
   - **Action**: Create a re-engagement campaign with attractive offers (e.g., limited-time discounts or rewards for returning customers) to bring dormant customers back into active engagement.
   - **Priority**: Medium — re-engaging inactive customers offers an opportunity to improve CLV without acquiring new customers.

6. **Optimize Communication Channels for Engagement**:
   - **Goal**: Use the most effective channels to reach customers and sustain engagement.
   - **Action**: Experiment with various communication channels (email, SMS, push notifications) to determine which are most effective for different engagement levels. Tailor communication frequency and content to maximize interaction.
   - **Priority**: Medium — optimizing communication can enhance reach and effectiveness, supporting engagement goals.

Implementing these recommendations will enable the brand to bridge the engagement gap, improve retention, and achieve higher overall CLV. By focusing on targeted strategies for different engagement levels, the brand can cultivate stronger, more profitable customer relationships.

---

# 5.5: Customer Lifetime Value (CLV) by Promotional Campaign Type

In this step, we analyze Customer Lifetime Value (CLV) across various promotional campaign types. This breakdown helps identify the value generated by each campaign type, providing insights for optimizing promotional strategies.

## Step 1: Load and Merge Datasets
We load `customer_data`, `orders_data`, and `products_cleaned`. After merging `orders_data` with `products_cleaned`, we create `sales_data`, which includes `price_actual` information for each product.

```python
import pandas as pd  
import matplotlib.pyplot as plt  
import seaborn as sns  
import warnings  
warnings.filterwarnings('ignore')  

customer_data = pd.read_csv('../Cleaned_Datasets/customers_sg.csv')  
orders_data = pd.read_csv('../Cleaned_Datasets/orders.csv')  
products_cleaned = pd.read_csv('../Cleaned_Datasets/products.csv')  

sales_data = pd.merge(orders_data, products_cleaned[['product_id', 'price_actual']], on='product_id', how='left')  

```

To enable date-based operations, we convert `order_time` to datetime format.

```python
sales_data['order_time'] = pd.to_datetime(sales_data['order_time'])  
```

We also remove rows with missing values in `campaign_name` to focus on campaign-specific analysis.

```python
sales_data = sales_data.dropna(subset=['campaign_name'])  
```

---

## Step 2: Adjust Additional Discount and Calculate Revenue per Order
To prevent `additional_discount` from exceeding `price_actual`, we clip it at the maximum of `price_actual`. Then, we calculate revenue per order by subtracting `additional_discount` from `price_actual`, filtering out any negative revenue values.

```python
sales_data['additional_discount'] = sales_data['additional_discount'].clip(upper=sales_data['price_actual'])  
sales_data['revenue'] = sales_data['price_actual'] - sales_data['additional_discount']  
sales_data = sales_data[sales_data['revenue'] >= 0]  
```

---

## Step 3: Aggregate Data by Campaign Type
To understand purchasing behavior by campaign type, we calculate total revenue and unique purchases for each campaign type. From this, we derive the **Average Purchase Value (APV)**.

```python
campaign_grouped = sales_data.groupby('campaign_name').agg(  
    total_revenue=('revenue', 'sum'),  
    total_purchases=('order_id', 'nunique')  
).reset_index()  

campaign_grouped['average_purchase_value'] = campaign_grouped['total_revenue'] / campaign_grouped['total_purchases']  
```

---

## Step 4: Calculate Average Purchase Frequency (APF)
We determine **Average Purchase Frequency (APF)** by calculating the mean number of purchases per customer within each campaign type.

```python
purchases_per_customer = sales_data.groupby(['customer_id', 'campaign_name'])['order_id'].nunique().reset_index()  
average_purchase_frequency = purchases_per_customer.groupby('campaign_name')['order_id'].mean().reset_index()  
average_purchase_frequency.rename(columns={'order_id': 'average_purchase_frequency'}, inplace=True)  
```

This result is merged with `campaign_grouped`.

```python
campaign_grouped = campaign_grouped.merge(average_purchase_frequency, on='campaign_name', how='left')  
```

---

## Step 5: Calculate Average Customer Lifespan (ACL)
We calculate each customer’s lifespan (in days) based on their first and last purchase dates, and then determine the average lifespan in years for each campaign type.

```python
customer_lifespans = sales_data.groupby(['customer_id', 'campaign_name'])['order_time'].agg(['min', 'max']).reset_index()  
customer_lifespans['lifespan'] = (customer_lifespans['max'] - customer_lifespans['min']).dt.days  
customer_lifespans['lifespan'] = customer_lifespans['lifespan'].replace(0, 1)  

average_customer_lifespan = customer_lifespans.groupby('campaign_name')['lifespan'].mean().reset_index()  
average_customer_lifespan['average_customer_lifespan_years'] = average_customer_lifespan['lifespan'] / 365  
```

This result is merged with `campaign_grouped`.

```python
campaign_grouped = campaign_grouped.merge(average_customer_lifespan[['campaign_name', 'average_customer_lifespan_years']], on='campaign_name', how='left')  
```
---

## Step 6: Calculate Customer Lifetime Value (CLV) by Campaign Type
Using **Average Purchase Value (APV)**, **Average Purchase Frequency (APF)**, and **Average Customer Lifespan (ACL)**, we calculate **Customer Lifetime Value (CLV)** for each campaign type.

```python
campaign_grouped['customer_lifetime_value'] = (  
    campaign_grouped['average_purchase_value'] *  
    campaign_grouped['average_purchase_frequency'] *  
    campaign_grouped['average_customer_lifespan_years']  
)  
```

We reorder `campaign_grouped` by a specified order to ensure consistency in analysis and visualization.

```python
campaign_order = ['High Priority Mega Sales Date', 'Additional Mega Sales Date', 'High Priority Seasonal Sales Date', 'Other Seasonal Sales Date']  
campaign_grouped['campaign_name'] = pd.Categorical(campaign_grouped['campaign_name'], categories=campaign_order, ordered=True)  
campaign_grouped = campaign_grouped.sort_values('campaign_name').reset_index(drop=True)  
```

---

## Step 7: Visualize Metrics by Campaign Type
Using a 2x2 grid of bar plots, we display key metrics: **Average Purchase Value (APV)**, **Average Purchase Frequency (APF)**, **Average Customer Lifespan (ACL)**, and **Customer Lifetime Value (CLV)** by campaign type. Each campaign type has a unique color for distinction.

```python
fig, axes = plt.subplots(2, 2, figsize=(16, 12))  
fig.patch.set_facecolor('white')  
```

Each metric is plotted using a bar plot, with labeled values for clarity. The color palette differentiates campaign types, providing insights into the value generated by each type.

```python
plt.suptitle("Customer Lifetime Value (CLV) by Promotional Campaign Type", fontsize=25, fontweight='bold', y=1)  
plt.subplots_adjust(top=0.3)  
plt.tight_layout()  
plt.show()  
```

<img width="572" alt="image" src="https://github.com/user-attachments/assets/86c29b8c-c514-4466-b4cc-8b1560f7c516">

![image](https://github.com/user-attachments/assets/6d4f4c6b-c6f4-4702-b09e-a51d688c3aa8)

---

# 5.5.1 Verification Code to Analyze Customer Lifespans and Campaign Date Range for Near-Zero CLV in "High Priority Seasonal Sales Date"

In this step, we examine the time frame during which the "High Priority Seasonal Sales Date" campaign occurred. Additionally, we analyze the distribution of customer lifespans within this campaign to gain insights into customer engagement and retention over time.

---

## Step 1: Check the Date Range for the "High Priority Seasonal Sales Date" Campaign
We filter `sales_data` for records related to the "High Priority Seasonal Sales Date" campaign and identify the start and end dates of customer purchases within this campaign.

```python
campaign_date_range = sales_data[sales_data['campaign_name'] == 'High Priority Seasonal Sales Date']['order_time']  
print("Campaign start date:", campaign_date_range.min())  
print("Campaign end date:", campaign_date_range.max())  
```

This provides an overview of when the campaign was active, allowing us to align marketing actions with customer activity data.

---

## Step 2: Analyze the Distribution of Customer Lifespans within the Campaign
To understand how long customers engaged with the brand after participating in the "High Priority Seasonal Sales Date" campaign, we calculate the lifespan distribution for customers in this campaign.

```python
hp_seasonal_lifespans = customer_lifespans[customer_lifespans['campaign_name'] == 'High Priority Seasonal Sales Date']  
print("Customer lifespan distribution:\n", hp_seasonal_lifespans['lifespan'].describe())  
```

The descriptive statistics (`describe()`) provide insights into the average, minimum, maximum, and variability in customer lifespans, helping us assess retention patterns following the campaign.

<img width="342" alt="image" src="https://github.com/user-attachments/assets/e490fbf4-12af-47de-bfc6-86884e5349f6">

### Campaign Analysis: High Priority Seasonal Sales Date (Explanation for Near-Zero CLV Value))

The analysis of the "High Priority Seasonal Sales Date" campaign confirms that it was a single-day event, taking place only on **November 29, 2019**. Below is a breakdown of the key findings:

- **Single-Day Campaign**: The campaign ran from 00:15 to 23:56, indicating that all customer purchases occurred within a single 24-hour period.

- **Customer Lifespan**: Due to the single-day duration, every customer has a lifespan of 1 day (with a minimum value set to 1 day for customers who made purchases on the same day). The distribution statistics for customer lifespan—mean, min, max, 25th percentile, and so on—all show a value of 1.0, reinforcing that all purchases were made exclusively within this day.

These findings highlight that the "High Priority Seasonal Sales Date" campaign was likely a flash sale or a special promotional event that attracted purchases within a constrained timeframe.

### Rationale for Setting a Minimum Lifespan of 1 Day

Setting a minimum lifespan of 1 day for customers in single-day campaigns, such as this one, is essential for the following reasons:

1. **Avoiding Zero-Day Lifespans**: Without this adjustment, customers with same-day purchases would have a calculated lifespan of zero days. This zero value could distort further calculations, particularly in metrics like customer lifetime value (CLV), where lifespan is a factor. A zero-day lifespan would reduce CLV calculations to zero, inaccurately reflecting the customer’s engagement with the campaign.

2. **Accurately Representing Customer Engagement**: Even though purchases occurred within a single day, a minimum lifespan of 1 day more accurately reflects the customer’s active participation in the campaign. This approach captures the fact that each customer engaged with the campaign, even if only briefly, and provides a consistent way to account for customer engagement in short-duration campaigns.

3. **Ensuring Consistency in Lifespan Metrics Across Campaigns**: Applying a minimum threshold of 1 day for single-day campaigns maintains consistency across different campaigns when calculating metrics like average customer lifespan. Without this adjustment, single-day campaigns would contribute zero values, skewing comparisons with longer campaigns and potentially obscuring insights in cross-campaign analyses.

By implementing a minimum lifespan threshold, the analysis remains robust, accurately capturing customer engagement in short campaigns and maintaining consistency in lifespan metrics across different campaign types.

---

## Analysis of Customer Lifetime Value (CLV) Based on Promotional Campaign Type

This analysis assesses **Customer Lifetime Value (CLV)** across four distinct promotional campaign types: **High Priority Mega Sales Date**, **Additional Mega Sales Date**, **High Priority Seasonal Sales Date**, and **Other Seasonal Sales Date**. Each campaign type’s effectiveness is evaluated based on average purchase value, purchase frequency, customer lifespan, and resulting CLV.

### General Observations

1. **Average Purchase Value by Campaign Type**:
   - **High Priority Mega Sales Date**: Average purchase value is $30.13, indicating customers tend to make moderately valued purchases during these campaigns.
   - **Additional Mega Sales Date**: Similar to High Priority Mega Sales, with an average purchase value of $29.63.
   - **High Priority Seasonal Sales Date**: Highest purchase value among all campaign types at $45.36, suggesting this campaign effectively encourages high-value purchases.
   - **Other Seasonal Sales Date**: Lowest purchase value at $27.34, implying these campaigns attract customers who make smaller purchases on average.
   - **Interpretation**: High Priority Seasonal campaigns appear successful at motivating customers to spend more per transaction, whereas Other Seasonal Sales attract lower-value purchases.

2. **Average Purchase Frequency by Campaign Type**:
   - **High Priority Mega Sales Date**: Average purchase frequency is 4.10, indicating moderate customer engagement.
   - **Additional Mega Sales Date**: Slightly lower frequency at 3.93, showing consistent customer engagement but less frequent than Other Seasonal Sales.
   - **High Priority Seasonal Sales Date**: Lowest purchase frequency at 2.49, highlighting limited repeat purchases within this campaign.
   - **Other Seasonal Sales Date**: Highest purchase frequency at 4.78, suggesting customers are more inclined to return during recurring seasonal events.
   - **Interpretation**: Other Seasonal Sales are effective in generating repeated interactions, likely due to the familiarity or recurring nature of these campaigns.

3. **Average Customer Lifespan by Campaign Type**:
   - **High Priority Mega Sales Date**: Customer lifespan is relatively short at 0.08 years, indicating limited post-campaign engagement.
   - **Additional Mega Sales Date**: Marginally longer lifespan at 0.13 years, but still reflects short-term engagement.
   - **High Priority Seasonal Sales Date**: Minimal lifespan close to 0 years, signifying that this campaign attracts one-time purchases.
   - **Other Seasonal Sales Date**: Longest lifespan at 0.27 years, showing that these campaigns successfully foster longer-lasting customer relationships.
   - **Interpretation**: Other Seasonal Sales appear more successful in establishing ongoing customer relationships, unlike high-priority, one-time events, which attract short-term buyers.

4. **Customer Lifetime Value (CLV) by Campaign Type**:
   - **High Priority Mega Sales Date**: CLV is $10.26, indicating moderate value contribution with limited repeat purchases.
   - **Additional Mega Sales Date**: CLV increases to $14.82, reflecting slightly better customer retention and value than High Priority Mega Sales.
   - **High Priority Seasonal Sales Date**: Lowest CLV at $0.31, showing minimal long-term impact despite high individual transaction value.
   - **Other Seasonal Sales Date**: Highest CLV at $35.85, demonstrating strong returns due to high purchase frequency and longer customer lifespan.
   - **Interpretation**: Other Seasonal Sales generate the highest CLV, indicating that consistent, recurring events are more effective at sustaining profitable customer relationships than high-intensity, single-day sales.

### Key Insights

1. **Recurring Campaigns Drive Higher CLV**: Other Seasonal Sales Date campaigns outperform in terms of CLV, purchase frequency, and customer lifespan, highlighting the effectiveness of recurring seasonal promotions.
2. **One-Time High-Priority Sales Lack Longevity**: High Priority campaigns (both Mega and Seasonal) tend to attract high initial purchases but fail to sustain long-term engagement, leading to lower CLV.
3. **Frequency and Relationship Duration are Critical**: The CLV data underscores that sustained customer engagement and relationship duration contribute more significantly to profitability than one-off, high-value transactions.

---

## Summary of Effectiveness of Current Retention Strategy

The current retention strategy appears **effective for seasonal, recurring campaigns** (especially **Other Seasonal Sales Date**), as these events foster frequent purchases and longer customer relationships, resulting in higher CLV. However, the strategy is **less effective for high-priority, single-day campaigns**, which drive high-value transactions but fail to retain customers long-term.

- **Effective Aspects**:
   - Recurring seasonal campaigns are successful in promoting repeat purchases and longer customer lifespans, which directly contribute to higher CLV.
   - **Other Seasonal Sales Date** campaigns achieve the best balance of purchase frequency and lifespan, resulting in the highest CLV.

- **Ineffective Aspects**:
   - High-priority campaigns, such as **High Priority Mega Sales Date** and **High Priority Seasonal Sales Date**, generate high transaction values but lack retention mechanisms to convert one-time buyers into long-term customers.
   - The retention strategy does not capitalize on post-campaign engagement opportunities, particularly for high-value customers acquired during high-priority events.

Overall, the strategy is highly effective for seasonal campaigns but requires improvements to increase customer retention from high-priority, one-time campaigns to enhance long-term value.

---

## Recommendations for Further Action

1. **Introduce Post-Campaign Retention Strategies for High-Priority Events**:
   - **Goal**: Convert high-priority campaign participants into repeat customers.
   - **Action**: Implement follow-up offers or loyalty incentives to encourage repeat purchases after high-priority campaigns. For example, offer a discount or exclusive access for a future event to customers who participated in high-priority sales.
   - **Priority**: High — increasing retention for high-priority campaigns could significantly improve overall CLV.

2. **Enhance Seasonal Campaigns with a Loyalty Program**:
   - **Goal**: Strengthen the impact of recurring seasonal campaigns by building customer loyalty.
   - **Action**: Create a loyalty program where frequent buyers during seasonal campaigns accumulate points or benefits for future use, encouraging consistent engagement throughout the year.
   - **Priority**: High — reinforcing loyalty in seasonal campaigns can sustain high CLV and promote customer retention.

3. **Utilize Targeted Re-Engagement for One-Time Buyers**:
   - **Goal**: Increase the likelihood of one-time, high-priority campaign customers returning.
   - **Action**: Send personalized follow-up offers or reminders to customers who participated in high-priority events but did not engage afterward. For example, provide a limited-time discount as an incentive to return.
   - **Priority**: Medium — re-engaging these customers could help convert one-time transactions into recurring revenue.

4. **Implement a Subscription-Based Model for High-Frequency Shoppers**:
   - **Goal**: Encourage consistent engagement among customers who frequently participate in seasonal campaigns.
   - **Action**: Offer a subscription or membership option where customers can pay a yearly fee for exclusive benefits across all seasonal sales events, such as priority access, free shipping, or discounts.
   - **Priority**: Medium — a subscription model can enhance retention and create steady revenue from loyal, high-frequency shoppers.

5. **Experiment with Exclusive Member-Only Sales for High-Value Customers**:
   - **Goal**: Differentiate high-priority customers and provide them with unique benefits to foster loyalty.
   - **Action**: Host member-only sales or early-access events for customers who frequently participate in high-priority campaigns, adding an element of exclusivity to retain valuable customers.
   - **Priority**: Medium — exclusive offerings can strengthen customer loyalty and make high-priority campaigns more attractive for recurring participants.

6. **Refine Campaign Communication Strategies**:
   - **Goal**: Tailor messaging for each campaign type to maximize customer reach and engagement.
   - **Action**: Use targeted messaging that reflects the unique appeal of each campaign type (e.g., urgency for high-priority events, community engagement for seasonal events). Test various communication channels (email, SMS, social media) to identify the most effective medium for each campaign.
   - **Priority**: Medium — effective communication can increase engagement and optimize each campaign’s impact.

By implementing these recommendations, the brand can improve engagement and CLV across different campaign types. Focusing on both immediate conversions and long-term retention will foster stronger customer loyalty, ultimately enhancing profitability and building a more sustainable customer base.

---

<a name="evaluation-of-analysis-performance-against-business-objectives"></a>
# Evaluation of Analysis Performance Against Business Objectives

Our analyses aimed to address key business objectives: improving customer retention, identifying at-risk customers, and maximizing Customer Lifetime Value (CLV) across various segments. The performance evaluation below highlights the extent to which each analytical step contributed to these goals, including detailed insights on retention rates, churn calculations, and CLV patterns, as well as identified limitations and improvement suggestions.

## Performance Evaluation

1. **Effectiveness in Calculating and Understanding Monthly Churn Rates**:
   - **Success**: Monthly churn rate calculations offered a clear picture of customer retention trends over time, identifying specific months with significant drop-offs. This information is crucial for pinpointing when customers are most likely to disengage.
   - **Insight**: Calculating monthly churn rates helped in detecting recurring patterns of customer drop-off, such as the high churn observed in certain months. For example, the increase in churn rate in September compared to earlier months highlighted periods of potential disengagement, which might be tied to a lack of promotional events or seasonal shopping trends.
   - **Impact**: By pinpointing monthly churn trends, the business can identify specific months that require enhanced engagement efforts, such as re-engagement campaigns or loyalty program reinforcements during high-churn months.

2. **Detailed Retention Analysis by Demographics and Behavioral Segments**:
   - **Success**: Comprehensive retention analysis by age, gender, engagement level, and campaign type provided a nuanced understanding of which segments are more likely to retain or churn. This segmentation allowed us to assess retention rates among distinct customer groups, identifying at-risk segments such as low-engagement customers or certain age groups.
   - **Insight**: For instance, middle age group and high-engagement customers exhibited higher retention rates, indicating that specific demographics respond better to current engagement efforts. Additionally, analyzing retention by campaign type revealed that high-priority sales campaigns effectively drive short-term engagement but may lack long-term impact.
   - **Impact**: Identifying retention rates across demographic and behavioral segments enables the business to tailor retention strategies specifically for each group. For example, younger demographics may benefit from social media engagement, while low-engagement customers might need stronger loyalty incentives.

3. **Customer Lifetime Value (CLV) Analysis to Maximize Profitability**:
   - **Success**: The CLV analysis allowed us to identify segments with the highest lifetime value, such as high-engagement customers, and those with potential for growth, such as low-engagement customers who could be encouraged to increase their purchase frequency. Monthly, demographic, and behavioral analyses of CLV provided insights into which groups contribute the most to revenue.
   - **Insight**: The CLV analysis by campaign type indicated that revenue spikes significantly during seasonal and mega sales campaigns, revealing the business's current dependence on promotional events to boost short-term CLV. However, the overall CLV drops during off-peak months, underscoring the need for more consistent, non-campaign-driven engagement.
   - **Impact**: By understanding which segments yield high CLV, the business can prioritize retention strategies for these profitable groups. Additionally, this insight informs a shift toward sustainable, year-round engagement efforts to maintain higher CLV outside promotional periods.

4. **Identification of At-Risk Customer Segments**:
   - **Success**: Through detailed retention and CLV analyses, we identified at-risk customer groups, such as low-engagement customers and specific demographic segments with lower retention rates. This was particularly effective in assessing which segments are more likely to disengage post-campaign.
   - **Insight**: Low-engagement customers showed a substantial drop-off rate, signaling the need for improved retention efforts. Furthermore, analyzing retention by age and gender indicated that certain segments, such as older age groups, may require more personalized re-engagement approaches to improve retention.
   - **Impact**: Identifying at-risk customers allows for the deployment of preemptive re-engagement campaigns or loyalty programs aimed at specific segments, thereby reducing churn and extending customer lifespan. 

5. **Evaluation of Retention Strategy by Campaign Types**:
   - **Success**: Analyzing retention rates by campaign types revealed the short-lived impact of high-priority campaigns on customer retention, with CLV and engagement dropping in non-promotional months. This insight suggests that the current retention strategy is overly reliant on peak sales events.
   - **Insight**: High-priority campaigns effectively attract new customers and re-engage existing ones during promotional periods; however, they do not contribute to sustained customer loyalty beyond these events. For example, "High Priority Mega Sales" drove high initial engagement but struggled to retain customers in subsequent months.
   - **Impact**: This evaluation underscores the need for retention tactics that go beyond peak sales events, such as continuous engagement strategies or a tiered loyalty program that keeps customers engaged consistently.

---

## Identified Limitations of the Analysis

1. **Reliance on Historical Data Without Predictive Modelling**:
   - **Limitation**: The analysis primarily focused on historical trends without incorporating predictive elements, which limits the capability to forecast customer churn or CLV growth.
   - **Impact**: Without predictive modeling, the business lacks the ability to proactively identify and engage at-risk customers before they churn, potentially missing opportunities to retain high-value customers and preemptively increase CLV. A predictive approach would enable more strategic allocation of resources toward high-risk segments.

2. **Absence of a Robust CLV Prediction Model**:
   - **Limitation**: While CLV was calculated based on historical data, no predictive model exists to forecast CLV and churn rate based on future customer behavior or emerging trends.
   - **Impact**: The lack of a CLV and churn rate forecast restricts long-term planning, as the analysis does not provide insights into future revenue potential or identify high-value customers who warrant more focused retention efforts. A predictive CLV and churn model could help prioritize customer engagement strategies for segments with the highest future value potential.

3. **Limited Granularity in Engagement Analysis**:
   - **Limitation**: Segmenting customers only by high vs. low engagement provides a binary view of customer behavior, lacking the depth needed to identify moderate engagement levels or fluctuations that may indicate churn risk.
   - **Impact**: This approach overlooks customers who may exhibit moderate or varying engagement and who could be susceptible to targeted re-engagement. A more nuanced engagement scoring system would enable the business to capture more detailed behavior patterns, allowing for refined retention strategies across a broader spectrum of engagement levels.

4. **Lack of Multivariate Analysis Across Segments**:
   - **Limitation**: Analyses were conducted within isolated segments (e.g., age, gender, engagement level) rather than examining interactions across these factors.
   - **Impact**: This limits a holistic understanding of customer behavior, as multivariate interactions (e.g., how age and engagement level interact during specific campaigns) remain unexplored. Multivariate analysis could uncover complex relationships that drive retention and CLV, leading to more effective and tailored strategies.

5. **Seasonal Impact Not Fully Considered**:
   - **Limitation**: Seasonal factors such as holidays, shopping peaks, and other cyclical patterns were not explicitly accounted for in the analysis.
   - **Impact**: Seasonal trends can heavily influence customer behavior, and overlooking these patterns may result in missed opportunities for timing campaigns effectively. Factoring in seasonality could lead to better-aligned engagement efforts, especially during known low-engagement periods or high-churn months.

6. **No Real-Time Monitoring of CLV and Retention Metrics**:
   - **Limitation**: The analysis was based on static data snapshots, without real-time monitoring of key retention and CLV metrics.
   - **Impact**: Real-time data tracking would allow for immediate adjustments in retention strategies, particularly during critical periods such as promotional campaigns or high-churn months. Without real-time insights, there is a risk of delayed responses to changing customer behavior.

---

## Comprehensive Improvement Suggestions

To address identified gaps in the retention strategy and optimize customer lifetime value (CLV), the following refined and prioritized recommendations are provided. Each recommendation is backed by clear rationale and evidence from the analysis, ensuring targeted actions that align with the business's strategic objectives.

1. **Implement Predictive Analytics for Proactive Retention Management (High Priority)**:
   - **Goal**: Build predictive models to forecast customer churn and CLV, allowing the business to identify at-risk customers before they disengage and to assess long-term revenue potential.
   - **Action**: Develop machine learning models using historical data—such as purchase frequency, recency, and engagement scores—to predict churn likelihood and future CLV. This will enable the team to allocate resources toward retaining high-value customers preemptively. Predictive analytics allow for preemptive engagement, reducing churn by reaching customers before they fully disengage, contributing to a long-term increase in retention and CLV.

2. **Launch a Tiered Loyalty Program (High Priority)**:
   - **Goal**: Increase customer lifespan and repeat engagement by creating a clear pathway for continuous value beyond initial purchases.
   - **Action**: Implement a loyalty program that offers tier-based rewards with perks that increase at each level. 
     - **Base Tier**: Customers earn points per purchase, redeemable for discounts or exclusive deals.
     - **Mid Tier**: Offers benefits such as free shipping, double points on select items, or access to exclusive sales.
     - **VIP Tier**: High-value incentives like personalized shopping assistance, free product samples, or early access to sales.
   - **Expected Outcome**: A structured, rewarding customer journey that motivates repeat purchases. By offering increasing benefits, customers are incentivized to engage consistently, leading to higher CLV and extended customer relationships.

3. **Develop a Dynamic Customer Segmentation Model (High Priority)**:
   - **Goal**: Move beyond binary engagement levels to a more detailed engagement scoring system that reflects variations in customer behavior over time.
   - **Action**: Design a dynamic segmentation model that classifies customers into multiple engagement levels (e.g., low, moderate, high, dormant) based on real-time metrics like visit frequency, purchase recency, and interaction with promotional content. This approach enables tailored retention strategies, where high-engagement customers receive loyalty rewards, and low-engagement customers are targeted with reactivation offers.

4. **Personalized Post-Campaign Retention Tactics (High Priority)**:
   - **Goal**: Foster engagement beyond campaign periods, transitioning newly acquired customers into loyal, recurring buyers.
   - **Action**: Implement a sequence of post-campaign touchpoints to maintain engagement momentum.
     - **Within a Week After Purchase**: Send a thank-you email with personalized product recommendations based on previous purchases.
     - **Two Weeks Post-Campaign**: Offer an exclusive discount on complementary items, tailored to the customer’s browsing and purchase history.
     - **One Month Post-Campaign**: Provide loyalty incentives for repeat purchases, such as bonus points or free delivery.
   - **Expected Outcome**: A structured post-campaign approach that bridges engagement between campaign peaks and off-peak months, increasing retention and fostering regular shopping behavior.

5. **Enhance Seasonal and Temporal Analysis for Strategic Planning (Medium Priority)**:
   - **Goal**: Improve retention strategy by understanding how seasonal trends affect customer behavior, allowing for better campaign timing and messaging.
   - **Action**: Integrate seasonal analysis by overlaying calendar events, holiday shopping, and known peak shopping times with monthly retention rates and CLV. This insight can highlight seasonal churn patterns, helping to time campaigns effectively during lower engagement periods, thus minimizing seasonal drop-offs.

6. **Monthly Engagement Events Targeting Consistent Buyers (Medium Priority)**:
   - **Goal**: Encourage steady monthly engagement, motivating customers to return regularly outside of peak campaigns.
   - **Action**: Host smaller, exclusive monthly events to provide additional value for frequent buyers, such as:
     - **Flash Sales** for frequent shoppers participating in the loyalty program.
     - **Members-Only Specials** with exclusive product releases for loyalty members.
     - **Monthly Double Points Day** to encourage purchases that accelerate rewards.
   - **Expected Outcome**: Monthly engagement events promote regular interaction, helping to maintain consistent CLV across months and reduce drop-off during non-promotional periods.

7. **Apply Multivariate Analysis to Understand Interactions Across Segments (Medium Priority)**:
   - **Goal**: Gain deeper insights into how various factors interact to influence customer retention and CLV.
   - **Action**: Conduct multivariate analyses, such as clustering or factor interaction studies, to examine the combined effects of age, gender, engagement level, and campaign response. These insights can inform more refined retention strategies, accounting for multiple attributes simultaneously, and improving engagement relevance.

8. **Design Targeted, Data-Driven Retention Campaigns Based on Predictive Insights (Medium Priority)**:
   - **Goal**: Shift from broad retention efforts to highly targeted, data-driven campaigns tailored to at-risk segments.
   - **Action**: Use predictive insights to design campaigns focused on segments with high churn risk or low CLV, with personalized offers and optimized timing:
     - Targeted incentives, such as discounts on frequently viewed products or special deals for customers at risk of churning.
     - Personalized messages with product recommendations based on past behavior, sent during times when engagement typically drops.
   - **Expected Outcome**: Evidence-based targeting that allocates resources to high-impact segments, improving campaign effectiveness and increasing customer lifetime value.

9. **Integrate Real-Time Data Collection for Continuous CLV Monitoring (Foundational)**:
   - **Goal**: Shift from static analysis to continuous monitoring of CLV and retention, enabling quicker response to changing trends.
   - **Action**: Develop a dashboard with real-time data on CLV and retention rates by segment, with automatic updates as new data arrives. This continuous tracking allows the business to adjust retention strategies swiftly in response to changes, especially during high-risk churn periods.

10. **Launch a Subscription or Membership Program (Foundational)**:
   - **Goal**: Establish a steady revenue stream and long-term loyalty through a subscription or membership model.
   - **Action**: Create a membership program with exclusive benefits, such as:
     - **Priority Access** to product launches, members-only products, or special discounts.
     - **Monthly or Quarterly Gifts** like product samples or store credit to reward ongoing loyalty.
     - **Enhanced Customer Service** with perks like faster shipping or VIP support.
   - **Expected Outcome**: Membership models foster a sense of exclusivity and ongoing value, encouraging customers to remain engaged over extended periods and boosting overall CLV.

By implementing these well-prioritized recommendations, the e-commerce business can build a robust retention strategy that balances peak promotional periods with sustained engagement tactics. This approach leverages predictive insights, personalization, seasonal awareness, and loyalty programs to drive long-term growth in customer retention and lifetime value.

---

<a name="recommendations-for-enhancing-customer-retention-and-lifetime-value"></a>
# **Recommendations for Enhancing Customer Retention and Lifetime Value**

## **Overall Summary of Current Retention Strategy Effectiveness**

The analysis of customer retention and lifetime value provides a comprehensive view of the strengths and limitations in the current retention strategy. While the strategy **effectively drives initial customer engagement** through promotional campaigns and generates short-term value, it **falls short in sustaining long-term loyalty and maximizing customer lifetime value (CLV)**. Below is a detailed summary of its effectiveness: 

#### Effective Aspects:
1. **High Initial Engagement**: Promotional campaigns, particularly high-priority sales events, have successfully drawn in new customers and reactivated existing ones. This is evidenced by strong first-month retention rates following campaign peaks, suggesting that the strategy is adept at generating immediate, short-term engagement. High initial customer engagement indicates that the company has effective promotional mechanics in place, attracting significant traffic and interest around key sales events.

2. **Short-Term Retention Success**: Across various demographic groups (age, gender), promotional campaign types, and engagement levels, the current retention strategy successfully maintains customer interest in the short term. This initial success demonstrates the effectiveness of targeted campaigns in capturing immediate engagement and driving return visits shortly after purchase.

3. **High CLV During Campaign Peaks**: CLV analysis across campaign types highlights substantial revenue during seasonal and mega sales events. The elevated CLV during these periods underscores the importance of well-timed campaigns in driving revenue and customer value. These spikes in CLV illustrate the capability of the current strategy to capitalize on consumer enthusiasm around key events, generating significant short-term profits.

#### Areas Lacking Effectiveness:
1. **Decline in Long-Term Retention**: Retention rates show a marked decline after the initial engagement period of a few months. This reveals a challenge in transitioning customers from one-time or infrequent purchasers to regular buyers. The gap in long-term retention points to a need for more consistent, post-campaign engagement strategies to sustain customer interest, ensuring that initial engagement momentum is maintained.

2. **Over-Reliance on Campaign Peaks for CLV**: The analysis reveals a heavy dependence on sales periods for driving CLV, with noticeable drops in value during non-promotional months. This dependence suggests a lack of consistent revenue streams from regular engagement, highlighting a need to diversify strategies to drive spending in off-peak periods and create more stable revenue.

3. **High Drop-Off Among Low Engagement Customers**: Low-engagement customers experience rapid declines in retention rates, suggesting that the current strategy does not adequately reach or motivate this segment. The quick disengagement among this group indicates that targeted engagement tactics for lower-frequency customers could significantly raise their CLV and increase their chances of becoming regular buyers.

---

## **Recommendations to Improve Customer Retention and Lifetime Value**

To address the identified gaps and enhance retention and CLV, the following targeted and well-prioritized recommendations are provided. These recommendations are designed to strengthen long-term loyalty, create regular engagement, and increase customer value through strategic interventions:

1. **Launch a Tiered Loyalty Program** *(High Priority)*:
   - **Objective**: To cultivate long-term customer loyalty by providing continuous, increasing value and motivating repeat engagement.
   - **Rationale**: The current retention strategy shows initial engagement success but struggles with sustained customer interest. A structured loyalty program can maintain engagement beyond first purchases, encouraging consistent return behavior.
   - **Action**: Design a multi-level loyalty program with escalating benefits that reward customers as they increase engagement, specifically targeting retention drops after peak campaigns:
     - **Base Tier**: All new customers can earn basic loyalty points with each purchase, redeemable for discounts on future purchases. This creates an immediate value incentive for all customers.
     - **Mid Tier**: Regular customers gain access to intermediate perks, such as free shipping, early access to seasonal sales, or double points on special product lines. These benefits are accessible with moderate spending levels, keeping moderately-engaged customers returning.
     - **VIP Tier**: For high-value customers, introduce exclusive perks like priority customer service, personalized shopping assistance, and access to limited editions. These benefits appeal to top-tier customers, providing exclusive experiences that encourage long-term loyalty.
   - **Expected Outcome**: This tiered system is projected to elevate CLV by fostering a structured pathway to regular engagement, incentivizing customers to progress through tiers. The program also offers long-term retention, converting one-time buyers into regular customers who view their loyalty as a rewarding journey.

2. **Implement a Post-Campaign Retention Strategy with Personalized Touchpoints** *(High Priority)*:
   - **Objective**: Extend customer engagement beyond campaign peaks, converting new customers from campaigns into loyal, returning buyers.
   - **Rationale**: Our analysis shows that retention drops significantly after the initial months, indicating a lack of follow-up engagement. Personalized post-campaign communication can help retain customers by reinforcing their value to the brand.
   - **Action**: Establish a multi-step, post-campaign engagement sequence, personalized to maintain the relationship:
     - **Immediate Follow-Up**: Within a week, send a personalized thank-you message along with tailored product recommendations. This immediate follow-up helps maintain interest and introduces customers to additional relevant products.
     - **Two-Week Reminder**: Offer an exclusive discount or incentive on related products based on past purchases. This nudge encourages a follow-up purchase while the campaign's impact is still fresh.
     - **Monthly Loyalty Incentives**: Provide a small reward, such as bonus points or free shipping, for any subsequent purchase within 30 days. This gesture rewards customers who continue to engage, creating a routine that can sustain between major campaigns.
   - **Expected Outcome**: A structured, post-campaign retention approach can bridge the gap between campaigns, helping to stabilize CLV across months. This sequence of engagement not only keeps newly acquired customers active but also creates a steady cadence of interaction that smooths out non-promotional periods.

3. **Monthly Engagement Events for Ongoing Customer Interaction** *(Medium Priority)*:
   - **Objective**: Establish a consistent, routine interaction for loyal customers, enhancing retention beyond sales peaks.
   - **Rationale**: Data indicates a reliance on campaign spikes to drive engagement. Monthly mini-events can create regular touchpoints, making customers more likely to engage continuously rather than only during sales.
   - **Action**: Host a series of monthly mini-events that provide exclusive value for returning customers:
     - **Flash Sales**: Regularly hold flash sales that are exclusive to loyalty members or high-frequency customers, offering them a reason to check in every month.
     - **Double Points Days**: Once per month, offer a “Double Points” day to boost points accumulation, encouraging purchases on otherwise quiet periods.
     - **Members-Only Specials**: Provide loyalty members with first access to new product lines or seasonal releases, adding an element of exclusivity to these monthly events.
   - **Expected Outcome**: Monthly engagement events create consistent interaction, especially among high-engagement customers, improving retention rates and balancing CLV across months. The events reinforce brand loyalty, giving customers reasons to return outside of traditional campaigns.

4. **Targeted Retention Strategies by Demographics and Engagement Levels** *(Medium Priority)*:
   - **Objective**: Customize retention efforts to align with each customer segment’s unique preferences and behavior patterns, maximizing engagement potential.
   - **Rationale**: Analysis reveals variability in retention rates across demographics and engagement levels. Tailoring engagement strategies to these differences ensures that each segment receives relevant incentives to remain active.
   - **Action**:
     - **Age-Based Customization**: Use insights to segment campaigns by age group, such as social media-focused campaigns for younger customers and email offers for older demographics. This ensures relevance and aligns marketing with preferred communication channels.
     - **Gender-Specific Promotions**: Analyze gender-specific product preferences to create campaigns that resonate with each group, such as exclusive offers on popular products for each gender.
     - **Engagement Level-Specific Offers**: Provide “VIP” perks for high-engagement customers, reinforcing loyalty, while offering introductory incentives for low-engagement customers, such as personalized discounts for returning.
   - **Expected Outcome**: Customized strategies based on age, gender, and engagement level enhance relevance, increasing the likelihood of positive engagement. This approach helps retain diverse customer groups, boosting both retention rates and CLV by providing tailored interactions that meet specific customer needs.

5. **Data-Driven Personalization for Increased Relevance** *(High Priority)*:
   - **Objective**: Maximize CLV by aligning engagement efforts with each customer’s specific purchase history and preferences.
   - **Rationale**: Personalization based on data insights allows for timely, relevant engagement that enhances customer satisfaction and loyalty.
   - **Action**:
     - **Recommendation Algorithms**: Use machine learning to develop product recommendations based on purchase history, browsing habits, and customer profiles with similar purchasing patterns. This approach increases the likelihood of conversions by presenting highly relevant product options.
     - **Abandoned Cart and Browse Reminders**: Send reminders for abandoned carts and popular products that customers have frequently viewed. Small incentives, such as a 5% discount, can encourage completion of these purchases.
     - **Anniversary Offers**: Use customer join dates and major purchase anniversaries to send personalized offers, enhancing emotional connection and making customers feel valued.
   - **Expected Outcome**: Data-driven personalization deepens customer engagement by making each interaction meaningful and aligned with the customer’s needs. Tailored experiences foster loyalty, boosting both retention and CLV.

6. **Subscription or Membership Program for Long-Term Engagement** *(Medium Priority)*:
   - **Objective**: Establish consistent revenue and customer loyalty through a subscription-based model with regular exclusive perks.
   - **Rationale**: Membership programs foster loyalty by providing consistent benefits, creating an additional revenue stream and encouraging long-term commitment.
   - **Action**: Design a membership program that offers exclusive, ongoing benefits in exchange for a monthly or annual fee:
     - **Exclusive Access**: Members get priority access to limited-edition product lines or exclusive discounts, increasing perceived value and driving monthly engagement.
     - **Regular Perks**: Offer quarterly rewards, such as sample kits or store credit, to maintain customer interest and satisfaction.
     - **VIP Support**: Include enhanced customer service options, such as faster shipping and dedicated support for members, reinforcing the value of membership.
   - **Expected Outcome**: A subscription program encourages repeat engagement and provides regular revenue. The exclusivity of membership benefits makes customers feel appreciated, leading to increased retention and stable CLV growth.

7. **Predictive Analytics for Churn Prevention** *(Foundational)*:
   - **Objective**: To prevent customer loss by identifying early signs of churn and re-engaging customers proactively.
   - **Rationale**: Predictive analytics allow businesses to respond preemptively to churn indicators, reducing disengagement before customers fully lapse.
   - **Action**:
     - **Churn Risk Tiers**: Segment customers into risk levels based on recent purchasing behavior, with a focus on high-risk customers.
     - **Automated Re-Engagement**: Send tailored discounts or loyalty points to high-risk segments, encouraging re-engagement with personalized offers.
     - **Loyalty Bonuses for At-Risk Customers**: Provide additional points, free shipping, or small rewards for customers who have not engaged in a certain period, offering a timely incentive to re-engage.
   - **Expected Outcome**: Predictive analytics allow for early intervention, helping to retain at-risk customers and lower churn rates. A proactive engagement approach bolsters retention, contributing to a steady increase in CLV across all customer segments.

These recommendations, prioritized for impact, balance short-term boosts with long-term retention. By implementing tiered loyalty programs, personalized engagement efforts, monthly engagement events, and data-driven re-engagement, the e-commerce business can establish a comprehensive retention strategy that maximizes customer value and loyalty year-round.

---

<a name="identification-of-areas-for-further-research"></a>
# **Identification of Areas for Further Research**

To enhance customer retention and lifetime value (CLV), future research should focus on expanding the scope of analysis beyond transactional data, identifying additional behavior-driven insights, and exploring market trends and external factors. These areas will provide a deeper understanding of customer motivations and engagement drivers, allowing the business to refine and expand its retention strategies effectively.

## Areas for Further Research

1. **Exploration of Customer Behavior Patterns Beyond Purchase History**
   - **Rationale**: While purchase history offers valuable insight, it doesn’t capture the full scope of customer behavior. Analyzing customer interactions, such as browsing time, product comparisons, and search patterns, may reveal subtle engagement indicators that suggest a higher likelihood of future purchases.
   - **Action**: Implement tracking to capture behavioral metrics (e.g., page views, session duration, and add-to-cart actions) and analyze this data to understand pre-purchase engagement trends. Identifying these early indicators can help tailor proactive engagement tactics to foster continued interaction before the purchase.

2. **Seasonality and External Market Influences**
   - **Rationale**: Customer engagement and retention often fluctuate based on seasonal events and broader market dynamics. Incorporating this data can help align retention campaigns with seasonal spending habits, such as holiday shopping spikes or tax return season.
   - **Action**: Collect and integrate external data on holidays, seasonal sales cycles, and broader economic trends. Conduct analyses to determine optimal times for campaigns and customer touchpoints, adjusting retention strategies to align with anticipated changes in engagement and purchasing behavior.

3. **Evaluating the Impact of Customer Service Quality on Retention**
   - **Rationale**: The quality of customer support can play a major role in a customer’s decision to remain loyal to a brand. Tracking how quickly and effectively issues are resolved and understanding the impact of these interactions on retention may reveal additional retention opportunities.
   - **Action**: Integrate customer service data, such as average response time, resolution success, and customer satisfaction ratings. Conduct correlation studies between customer support experiences and subsequent retention rates to understand which service aspects have the greatest impact on long-term loyalty.

4. **Comparative Analysis with Competitor Retention Programs**
   - **Rationale**: Examining competitor strategies provides an opportunity to identify industry-standard practices and novel techniques that could be adopted or adapted. This analysis may reveal successful retention approaches or reward structures that have proven effective in similar market environments.
   - **Action**: Perform a thorough competitive analysis of loyalty programs, customer incentives, and personalized engagement efforts used by top competitors. Identify gaps in the current strategy compared to industry leaders and consider implementing competitive features to enhance customer satisfaction and retention.

5. **Investigating the Influence of Social Media Engagement on Retention**
   - **Rationale**: Social media has become a vital touchpoint in customer engagement, often shaping brand perception and influencing purchase decisions. Understanding how social media interactions affect retention and how customers respond to various content types can help shape effective re-engagement strategies.
   - **Action**: Track customer interactions with social media posts, ads, and customer reviews. Analyze the data to identify high-engagement content types and assess how social engagement correlates with purchase frequency and retention. Incorporate these insights into engagement campaigns to drive consistent social media interaction and brand loyalty.

---

## **Potential Enhancements to the Current Solution**

Building on existing analyses, the following potential enhancements aim to expand real-time monitoring capabilities, increase predictive accuracy, and develop a more customized approach to customer retention. These improvements will contribute to a more robust, data-driven strategy that can adapt to changing customer behaviors.

### Potential Enhancements to the Current Solution

1. **Incorporate Real-Time Data Streaming for Dynamic Retention Monitoring**
   - **Description**: Transitioning from static to real-time data tracking allows for agile decision-making and rapid response to changing retention metrics, enabling the business to adjust strategies immediately as trends shift.
   - **Implementation**: Set up a real-time data pipeline using technologies like Apache Kafka or AWS Kinesis to continuously monitor key metrics like CLV, churn, and engagement rates. Integrate these metrics into a centralized dashboard, updating continuously for actionable insights that can prompt timely retention interventions.

2. **Develop Advanced Predictive Models for Personalized Engagement**
   - **Description**: Advanced machine learning models can predict both churn risk and potential CLV by analyzing multiple customer behaviors. This predictive power enables proactive retention measures, allowing the business to direct retention resources where they are likely to have the most impact.
   - **Implementation**: Develop machine learning models that leverage historical purchase data, behavioral patterns, and demographic variables to predict each customer's likelihood of churning and their potential lifetime value. Use these predictions to tailor retention campaigns by sending personalized offers or incentives to high-risk customers, improving retention rates and CLV.

3. **Expand the Loyalty Program to Include Behavioral and Social Triggers**
   - **Description**: By rewarding non-purchase behaviors, the loyalty program can encourage a broader range of engagement activities, strengthening brand connection and creating a more interactive loyalty experience.
   - **Implementation**: Design a points-based system that offers rewards for social media interactions, reviews, referrals, and other non-purchase actions. This approach creates multiple engagement touchpoints, encouraging customers to connect with the brand more frequently and in diverse ways beyond just purchasing.

4. **Enhanced Multivariate Analysis for Segment-Specific Retention**
   - **Description**: Multivariate analysis allows the business to understand how demographic and behavioral attributes interact, providing insights into how different combinations influence retention and CLV.
   - **Implementation**: Employ clustering and multivariate interaction studies to uncover high-risk segments and combinations of attributes that influence retention and value. Tailor retention strategies based on these combined factors, creating more nuanced and effective engagement approaches for various segments.

5. **Dynamic Engagement Scoring for a Nuanced View of Customer Behavior**
   - **Description**: Moving from a binary engagement level to a dynamic scoring model enables the business to identify variations in engagement intensity, helping to prioritize retention efforts for customers at varying engagement levels.
   - **Implementation**: Create a dynamic engagement scoring model that assigns weighted values to customer actions (e.g., browsing, purchases, reviews). Update scores in real-time to reflect changes in customer behavior, providing a more nuanced view of engagement and allowing for targeted re-engagement when scores drop.

6. **Personalize Retention Content and Offers Through NLP and Sentiment Analysis**
   - **Description**: Natural Language Processing (NLP) and sentiment analysis tools allow for deeper insights into customer feedback, enabling personalized retention messaging based on satisfaction and emotional response.
   - **Implementation**: Use an NLP engine to analyze customer interactions and feedback, identifying satisfaction trends and common pain points. Send personalized retention messages based on sentiment insights, offering tailored incentives to retain satisfied customers and address any negative experiences for those at risk of churning.

7. **Continuous A/B Testing for Retention Strategy Optimization**
   - **Description**: Regular A/B testing ensures that the business continuously refines retention tactics by experimenting with different variables (e.g., messaging, timing, incentives).
   - **Implementation**: Set up an A/B testing framework for retention campaigns, allowing the team to test strategies on small customer segments and monitor retention and CLV improvements. Iterate on successful tactics and apply them to larger customer groups, scaling up strategies that show a measurable impact.

These enhancements provide a roadmap for creating a more flexible, data-driven approach to customer retention. By combining real-time data, predictive modeling, multivariate analysis, and personalized engagement, the business can increase retention rates, foster brand loyalty, and 

---

<a name="project-reflection-challenges-insights-and-team-approach"></a>
# **Project Reflection: Challenges, Insights, and Team Approach**

This project focused on understanding customer retention and lifetime value (CLV) for an e-commerce business, aimed at identifying patterns, calculating retention metrics, and providing targeted recommendations for improving customer loyalty. Below is a reflection on the challenges we encountered and the strategies we employed to address them, along with insights gained from our analysis and a detailed discussion of our team’s approach.

## **Challenges Faced and How They Were Overcome**

1. **Data Consistency and Quality Issues**:
   - **Challenge**: Early data exploration revealed inconsistencies across multiple datasets, such as missing values in critical fields, varying date formats, and redundant entries. These inconsistencies posed a challenge, particularly for calculating metrics that required precise data continuity, like monthly retention and churn rates.
   - **Solution**: We tackled this issue by developing a robust data-cleaning pipeline:
     - Missing values were handled strategically, with fields like customer demographics imputed based on the median or mode, while dates and transaction details were carefully parsed and standardized.
     - Redundant data entries were identified and removed to ensure each customer’s activity was represented accurately. This rigorous data preprocessing allowed us to maintain consistency across analyses, ensuring reliable metrics for each subsequent step.

2. **Calculating Accurate Monthly Customer Churn Rates**:
   - **Challenge**: One of the core objectives was to calculate accurate monthly customer churn rates, which required clear definitions of "active" and "churned" customers, as well as a complex filtering process to track customers across different time periods.
   - **Solution**: To solve this, we defined specific logic for customer activity:
     - We created an `is_active_in_month` function to evaluate whether a customer was "active" in a given month, taking into account both recent purchases and overall customer behavior patterns.
     - This function allowed us to track customers month by month, while cutoff periods and backtracking parameters ensured that activity was recorded accurately. By testing and refining this function, we were able to obtain reliable month-to-month retention and churn calculations, which served as a foundation for deeper analysis.

3. **Segmenting Retention and CLV by Multiple Demographic Factors**:
   - **Challenge**: Segmenting retention and CLV by different demographics (age, gender), engagement levels, and promotional campaign types added layers of complexity. With a large volume of segmented data, maintaining clarity and consistency across analyses was challenging.
   - **Solution**: The team addressed this by creating reusable functions for each type of analysis. For example:
     - We standardized retention and CLV calculation functions, allowing us to apply them consistently across different segments without duplicating code. This streamlined approach helped maintain uniformity in logic and ensured comparable results across segments, even as we analyzed diverse demographic and behavioral attributes.

4. **Creating Clear and Informative Visualizations for Complex Data**:
   - **Challenge**: With a large amount of segmented data and multiple metrics (e.g., retention rates, CLV, churn rates), presenting results in an accessible way for stakeholders was essential but challenging.
   - **Solution**: We prioritized clarity and accessibility in our visualizations by:
     - Utilizing Matplotlib and Seaborn to create intuitive bar charts, line graphs, and heatmaps. For instance, we used color-coded heatmaps to show retention across cohorts and bar charts to display monthly churn rates.
     - Each visualization was carefully annotated with labels, values, and color distinctions to improve readability, especially for segments with subtle differences. This approach made complex data more digestible and provided a clear view of trends and patterns.

5. **Synthesizing Data-Driven Recommendations from Analysis**:
   - **Challenge**: Translating our segmented and metric-heavy analyses into actionable recommendations for business strategy required synthesizing findings across multiple areas, such as retention rates, CLV, and campaign effectiveness.
   - **Solution**: We developed a prioritization framework to guide our recommendations:
     - The team identified high-impact insights and aligned them with business goals, focusing on long-term retention and CLV improvement.
     - For each recommendation, we referenced specific data points that highlighted customer behavior or retention issues, ensuring that all recommendations were evidence-based and actionable. This method allowed us to present a cohesive set of strategic actions backed by solid data findings.

---

## **In-Depth Insights Gained**

1. **Understanding Short-Term vs. Long-Term Retention**:
   - The project revealed a clear distinction between short-term engagement from promotional campaigns and the challenges in maintaining long-term retention. While campaigns were effective in capturing initial customer interest, sustaining this engagement required additional retention efforts.
   - **Insight**: This pattern underscored the importance of developing follow-up engagement strategies to bridge gaps between promotional periods and build lasting customer relationships.

2. **Segment-Specific Retention Patterns**:
   - Through our segmented analyses by age, gender, engagement level, and campaign type, we observed unique retention patterns for each group. For example, younger customers tended to exhibit higher retention rates immediately following campaigns, while certain gender groups responded better to specific campaign types.
   - **Insight**: This highlighted the importance of tailored retention strategies. A one-size-fits-all approach may miss out on opportunities to re-engage valuable segments, suggesting that customized engagement efforts are critical to maximizing CLV.

3. **Impact of Campaign-Driven Peaks and Off-Peak Challenges**:
   - Our analysis of monthly retention and CLV revealed a strong dependency on sales events, with noticeable dips in engagement and revenue during non-promotional periods.
   - **Insight**: This reliance on campaign-driven peaks suggests a need for consistent engagement mechanisms that maintain interest even during quieter months. Regular engagement events or loyalty incentives could help reduce churn in off-peak periods.

4. **Value of Data-Driven Personalization**:
   - By exploring CLV and retention at an individual level, we recognized that personalized approaches based on customer behavior, purchase history, and demographics could greatly enhance engagement.
   - **Insight**: Data-driven personalization can significantly improve relevance and customer satisfaction, making each interaction feel tailored and purposeful. The findings support a shift toward targeted, evidence-based engagement strategies that cater to specific customer preferences.

---

## **Discussion on Team's Approach**

1. **Systematic Workflow and Modular Code Structure**:
   - The team adopted a systematic approach by breaking down the analysis into modular steps: data cleaning, calculating churn and retention, segmentation by various factors, and CLV analysis. This modular structure allowed each team member to focus on specific tasks, making the workflow efficient and ensuring consistency across analyses.
   - We created reusable functions for tasks like calculating monthly churn rates, segmenting by demographics, and visualizing retention trends, which not only saved time but also ensured accuracy and uniformity in logic.

2. **Collaborative Development with Regular Checkpoints**:
   - Throughout the project, the team held regular check-ins to review progress, discuss findings, and troubleshoot challenges. These checkpoints enabled us to identify issues early, such as data inconsistencies or logic errors in segmentation functions.
   - Collaboration also allowed us to iterate on our methods, incorporating feedback to improve analyses and visualization clarity. This iterative development process fostered a cohesive, well-rounded analysis that addressed the project objectives comprehensively.

3. **Prioritizing Evidence-Backed Insights and Recommendations**:
   - The team ensured that all recommendations were directly linked to observed data patterns, providing clear evidence for each proposed action. For instance, our recommendation for post-campaign engagement was based on the observed decline in retention after initial campaign peaks.
   - By prioritizing high-impact insights, such as the need for a tiered loyalty program or personalized engagement tactics, we provided the business with actionable steps that addressed immediate and long-term retention goals.

4. **Iterative Visualization Refinement for Stakeholder Clarity**:
   - Recognizing the importance of clear communication, we focused on producing accessible visualizations that conveyed our findings effectively to stakeholders. Each chart underwent multiple rounds of refinement to enhance readability, particularly for complex segments with multiple demographic factors.
   - This emphasis on clarity ensured that stakeholders could easily interpret retention patterns, CLV fluctuations, and segment-specific insights, allowing them to make informed decisions based on our visual findings.

5. **Balancing Long-Term Strategy with Short-Term Goals**:
   - The team balanced immediate action points, like identifying high-churn months for quick retention efforts, with long-term strategies, such as implementing a data-driven loyalty program. This approach ensured that our recommendations addressed both immediate retention challenges and sustainable growth strategies.
   - By aligning recommendations with both short-term performance goals and long-term CLV growth, the team provided a comprehensive roadmap for continuous improvement.

## **Conclusion**

The project delivered a robust analysis of customer retention and CLV, leveraging data-driven insights to create a tailored retention strategy for the business. Through a structured approach, collaborative teamwork, and evidence-backed recommendations, we were able to provide valuable insights that will guide the business in enhancing customer loyalty, sustaining engagement, and ultimately driving long-term growth in CLV and profitability. These insights serve as the foundation for a strategic approach to customer retention, emphasizing the importance of consistent engagement, targeted personalization, and sustainable growth efforts in today’s competitive e-commerce landscape.

---

<a name="references"></a>
# References

1. Salesforce. (2022). *Salesforce*. Retrieved from [https://www.salesforce.com/ap/sales/analytics/customer-churn/](https://www.salesforce.com/ap/sales/analytics/customer-churn/)

2. Zendesk. (2020, April 22). *Churn rate: What it is + how to calculate it*. Retrieved from [https://www.zendesk.com/sg/blog/customer-churn-rate/](https://www.zendesk.com/sg/blog/customer-churn-rate/)

3. Bernazzani, S. (2022, October 24). *What Is Churn Rate? [Formula]*. Retrieved from [https://blog.hubspot.com/service/what-is-churn-rate](https://blog.hubspot.com/service/what-is-churn-rate)

4. Lagunes, P. (2022, September 14). *How to calculate churn rate: A better formula*. Recurly, Inc. Retrieved from [https://recurly.com/blog/better-way-to-calculate-your-churn-rate/](https://recurly.com/blog/better-way-to-calculate-your-churn-rate/)

5. Shad, A. A. (2023, October 30). *Cohort Retention Analysis 101: How to Measure User Retention? Thoughts about Product Adoption, User Onboarding and Good UX*. Userpilot Blog. Retrieved from [https://userpilot.com/blog/cohort-retention-analysis/](https://userpilot.com/blog/cohort-retention-analysis/)

6. Christian, T. (2023, February 7). *Cohort Retention Analysis*. Medium. Retrieved from [https://medium.com/@beananalytics_/cohort-retention-analysis-c058faddd764](https://medium.com/@beananalytics_/cohort-retention-analysis-c058faddd764)

7. Kamath, A. (2019, September 18). *How To Use Cohort Retention Analysis To Reduce Customer Churn*. MoEngage. Retrieved from [https://www.moengage.com/blog/cohort-retention-analysis/](https://www.moengage.com/blog/cohort-retention-analysis/)

8. CleverTap. (n.d.). *Customer Lifetime Value: What is it and How to Calculate*. Retrieved from [https://clevertap.com/blog/customer-lifetime-value/](https://clevertap.com/blog/customer-lifetime-value/)

9. Fontanella, C. (2022, April 1). *How to Calculate Customer Lifetime Value*. Hubspot. Retrieved from [https://blog.hubspot.com/service/how-to-calculate-customer-lifetime-value](https://blog.hubspot.com/service/how-to-calculate-customer-lifetime-value)

10. Qualtrics. (2021, October 12). *Calculating Customer Lifetime Value in 2021*. Qualtrics AU. Retrieved from [https://www.qualtrics.com/en-au/experience-management/customer/how-to-calculate-customer-lifetime-value/](https://www.qualtrics.com/en-au/experience-management/customer/how-to-calculate-customer-lifetime-value/)

11. Zendesk. (2013, April 8). *What is the impact of customer service on lifetime customer value?* Retrieved from [https://www.zendesk.com/blog/customer-service-and-lifetime-customer-value/](https://www.zendesk.com/blog/customer-service-and-lifetime-customer-value/)

12. Nguyen, T. (2024, August 3). *How To Calculate Customer Retention Rate: Meaning & Formula*. Idomoo Personalized Video. Retrieved from [https://www.idomoo.com/blog/how-to-calculate-retention-rate-a-beginners-guide/](https://www.idomoo.com/blog/how-to-calculate-retention-rate-a-beginners-guide/)

13. Usermaven.com. (2023). *Cohort analysis: How to measure user retention?* Retrieved from [https://usermaven.com/blog/cohort-analysis-to-measure-user-retention](https://usermaven.com/blog/cohort-analysis-to-measure-user-retention)

14. FineBI. (n.d.). *Retention Analysis: What is it and How to do it?* Retrieved from [https://intl.finebi.com/en-US/blog/retention-analysis](https://intl.finebi.com/en-US/blog/retention-analysis)

15. Filtenborg, M. (2024). *6 steps to effective retention analysis*. LinkedIn. Retrieved from [https://www.linkedin.com/pulse/6-steps-effective-retention-analysis-maximilian-filtenborg-jpvke?utm_source=share&utm_medium=member_ios&utm_campaign=share_via](https://www.linkedin.com/pulse/6-steps-effective-retention-analysis-maximilian-filtenborg-jpvke?utm_source=share&utm_medium=member_ios&utm_campaign=share_via)

---

<a name="appendices"></a>
# Appendices

## Appendix A: Data Dictionary

---

**customer_data.csv**

| Column Name                  | Description                                                      | Type       | Range/Values                     |
|------------------------------|------------------------------------------------------------------|------------|----------------------------------|
| **index**                    | Index of the record                                             | Integer    | Sequential                       |
| **customer_id**              | Unique identifier for each customer                             | Integer    | Unique                           |
| **subject_line_length**      | Length of the email subject line                                | Integer    | 0 - 100                          |
| **last_open_day**            | Last day the customer opened an email                           | String     | Date format (e.g., "YYYY-MM-DD") |
| **last_login_day**           | Last day the customer logged in                                 | String     | Date format                      |
| **last_checkout_day**        | Last day the customer checked out                               | String     | Date format                      |
| **open_count_last_10_days**  | Number of times the customer opened emails in the last 10 days  | Integer    | 0 - 10+                          |
| **open_count_last_30_days**  | Number of times the customer opened emails in the last 30 days  | Integer    | 0 - 30+                          |
| **open_count_last_60_days**  | Number of times the customer opened emails in the last 60 days  | Integer    | 0 - 60+                          |
| **login_count_last_10_days** | Login count in the last 10 days                                 | Integer    | 0 - 10+                          |
| **login_count_last_30_days** | Login count in the last 30 days                                 | Integer    | 0 - 30+                          |
| **login_count_last_60_days** | Login count in the last 60 days                                 | Integer    | 0 - 60+                          |
| **checkout_count_last_10_days** | Number of checkouts in the last 10 days                  | Integer    | 0 - 10+                          |
| **checkout_count_last_30_days** | Number of checkouts in the last 30 days                  | Integer    | 0 - 30+                          |
| **checkout_count_last_60_days** | Number of checkouts in the last 60 days                  | Integer    | 0 - 60+                          |
| **open_flag**                | Indicator if customer has opened an email recently              | Integer    | 0 (No), 1 (Yes)                  |
| **row_id**                   | Unique row identifier                                          | Integer    | Unique                           |
| **attr_1**                   | Attribute 1 for customer data                                  | Float      | Varies                           |
| **attr_2**                   | Attribute 2 for customer data                                  | Float      | Varies                           |
| **attr_3**                   | Attribute 3 for customer data                                  | Float      | Varies                           |
| **age**                      | Age of the customer                                            | Float      | 0 - 100+                         |
| **domain**                   | Customer's email domain                                        | String     | Varies (e.g., "gmail.com")       |
| **gender**                   | Customer's gender                                              | String     | "Male", "Female", etc.           |
| **checkout_count_last_6_months** | Number of checkouts in the last 6 months               | Integer    | 0 - 180+                         |
| **checkout_count_last_1_year** | Number of checkouts in the last year                      | Integer    | 0 - 365+                         |

---

**orders_data.csv**

| Column Name               | Description                                    | Type       | Range/Values                           |
|---------------------------|------------------------------------------------|------------|----------------------------------------|
| **order_id**              | Unique identifier for each order               | Integer    | Unique                                 |
| **order_time**            | Date and time of the order                     | String     | Date and time format                   |
| **product_id**            | Product identifier for the ordered item        | Integer    | Unique                                 |
| **customer_id**           | Identifier for the customer who placed the order | Integer  | Unique                                 |
| **is_campaign**           | Whether the order was part of a campaign       | Boolean    | TRUE, FALSE                            |
| **additional_discount**   | Additional discount applied to the order       | Float      | 0 - 100+                               |
| **campaign_name**         | Name of the associated campaign                | String     | Varies                                 |

---

**products_data.csv**

| Column Name               | Description                                      | Type       | Range/Values                           |
|---------------------------|--------------------------------------------------|------------|----------------------------------------|
| **price_ori**             | Original price of the product                    | Float      | 0 - 10000+                             |
| **item_category_detail**  | Detailed category of the product                 | String     | Varies                                 |
| **title**                 | Title of the product                             | String     | Varies                                 |
| **item_rating**           | Customer rating for the product                  | String     | Varies (rating format)                 |
| **seller_name**           | Name of the seller                               | String     | Varies                                 |
| **price_actual**          | Actual price after discounts                     | Float      | 0 - 10000+                             |
| **total_rating**          | Total rating score                               | Float      | 0 - 5                                  |
| **total_sold**            | Number of units sold                             | Float      | 0 - 1000+                              |
| **favorite**              | Number of times marked as favorite               | Float      | 0 - 1000+                              |
| **desc**                  | Description of the product                       | String     | Varies                                 |
| **Stock**                 | Available stock for the product                  | Integer    | 0 - 1000+                              |
| **Ships_From**            | Location from which the product is shipped       | String     | Varies                                 |
| **product_id**            | Unique identifier for the product                | Integer    | Unique                                 |
| **main_category**         | Main category of the product                     | String     | Varies                                 |
| **mid_category**          | Mid-level category                               | String     | Varies                                 |
| **sub_category**          | Sub-category                                     | String     | Varies                                 |

---

**shopee_sales_data.csv**

| Column Name                   | Description                                         | Type       | Range/Values                           |
|-------------------------------|-----------------------------------------------------|------------|----------------------------------------|
| **order_id**                  | Identifier for the order                            | Integer    | Unique                                 |
| **product_id**                | Identifier for the product                          | Integer    | Unique                                 |
| **session_id**                | Session identifier for the transaction              | Integer    | Unique                                 |
| **is_campaign**               | Whether the order was part of a campaign            | Integer    | 0 (No), 1 (Yes)                        |
| **campaign**                  | Campaign associated with the sale                   | String     | Varies                                 |
| **main_category**             | Main category of the product                        | String     | Varies                                 |
| **price**                     | Actual price of the product                         | Float      | 0 - 10000+                             |
| **total_sold**                | Total units sold for the product                    | Float      | 0 - 1000+                              |
| **title**                     | Title of the product                                | String     | Varies                                 |
| **Stock**                     | Available stock for the product                     | Integer    | 0 - 1000+                              |
| **customer_id**               | Customer identifier                                 | Integer    | Unique                                 |
| **promotional_discount_type** | Type of promotional discount                        | String     | Varies                                 |
| **gender**                    | Gender of the customer                              | String     | "Male", "Female", etc.                 |
| **price_range**               | Price range category                                | String     | Varies                                 |
| **order_time**                | Date and time of the order                          | String     | Date and time format                   |
| **discount**                  | Discount amount                                     | Integer    | 0 - 100+                               |

---

**campaign_data.csv**

| Column Name                   | Description                                         | Type       | Range/Values                           |
|-------------------------------|-----------------------------------------------------|------------|----------------------------------------|
| **campaign_id**               | Unique identifier for each campaign                 | Integer    | Unique                                 |
| **campaign_type**             | Type of campaign                                    | String     | Varies (e.g., "Email", "SMS")         |
| **campaign_cost**             | Cost of running the campaign                        | Integer    | 0 - 10000+                             |
| **session_id**                | Session identifier                                  | Integer    | Unique                                 |
| **start_date**                | Start date of the campaign                          | String     | Date format                            |
| **end_date**                  | End date of the campaign                            | String     | Date format                            |
| **marketing_channel**         | Marketing channel used for the campaign             | String     | Varies                                 |
| **promotional_discount_type** | Type of discount offered                            | String     | Varies                                 |
| **promotional_discount_value**| Discount value                                      | Float      | 0 - 100+                               |
| **gender**                    | Target gender for the campaign                      | String     | "Male", "Female", etc.                 |
| **age_group**                 | Age group targeted by the campaign                  | String     | Varies (e.g., "18-24")                |
| **is_click**                  | Whether the campaign was clicked                    | Integer    | 0 (No), 1 (Yes)                        |
| **customer_id**               | Targeted customer identifier                        | Integer    | Unique                                 |
| **target_audience**           | Description of the target audience                  | String     | Varies                                 |

---

**marketing_data.csv**

| Column Name                | Description                                         | Type       | Range/Values                           |
|----------------------------|-----------------------------------------------------|------------|----------------------------------------|
| **date**                   | Date of record                                      | String     | Date format                            |
| **channel_name**           | Name of the marketing channel                       | String     | Varies (e.g., "Facebook", "Google")    |
| **channel_expenditure**    | Expenditure on the marketing channel                | Float      | 0 - 10000+                             |
| **channel_visitors**       | Number of visitors via the marketing channel        | Float      | 0 - 100000+                            |
| **channel_sales**          | Number of sales from the channel                    | Float      | 0 - 1000+                              |
| **conversion_rate**        | Conversion rate of the channel                      | Float      | 0 - 1                                  |
| **average_order_value**    | Average order value from the channel                | Float      | 0 - 10000+                             |
| **total_revenue**          | Total revenue generated from the channel            | Float      | 0 - 100000+                            |
| **click_through_rate**     | Click-through rate for advertisements               | Float      | 0 - 1                                  |
| **bounce_rate**            | Bounce rate of visitors                             | Float      | 0 - 1                                  |
| **day**                    | Day of the week                                     | String     | e.g., "Monday", "Tuesday"              |

---

## **Appendix B: Analytical Methods and Calculations**

This appendix provides a detailed overview of the formulas and calculations used in this project for key metrics, including retention rate, churn rate, customer lifetime value (CLV), and other segmentation metrics. Each formula is documented with definitions of its components.

### 1. **Customer Churn Rate**
   - **Definition**: The churn rate measures the percentage of customers who stopped engaging with the business over a specific time period.
   - **Formula**:
     - Churn Rate = ((Customers active last period - Customers active this period) / Customers active last period) * 100
   - **Components**:
      - **Customers active last period**: Number of customers active in the previous time period.
      - **Customers active this period**: Number of those customers who remained active in the current period.
   - **Purpose**: To identify the rate at which customers stop engaging with the business, providing insight into retention performance.

### 2. **Customer Retention Rate**
   - **Definition**: Retention rate is the percentage of customers who remain active with the business from one period to the next.
   - **Formula**:
     - Retention Rate = (Customers active this period / Customers active last period) * 100
   - **Components**:
      - **Customers active last period**: Number of customers at the start of the period.
      - **Customers active this period**: Number of customers who remain active at the end of the period.
   - **Purpose**: To measure the effectiveness of customer retention strategies over time.

### 3. **Customer Lifetime Value (CLV)**
   - **Definition**: CLV estimates the total revenue a business expects from a customer over their entire relationship.
   - **Formula**:
     - CLV = Average Purchase Value * Purchase Frequency * Average Customer Lifespan
   - **Components**:
      - **Average Purchase Value**: The average amount spent per transaction by the customer.
      - **Purchase Frequency**: Average number of purchases made by a customer over a specific time period.
      - **Average Customer Lifespan**: Expected duration of the customer relationship.
   - **Purpose**: To estimate the long-term value of a customer, guiding decisions on customer acquisition and retention investments.

### 4. **Average Purchase Frequency**
   - **Definition**: Indicates how often customers make purchases within a specific period.
   - **Formula**:
     - Average Purchase Frequency = Total Purchases / Total Customers
   - **Components**:
      - **Total Purchases**: Sum of all purchases made by the customers.
      - **Total Customers**: Total number of customers who made purchases in that period.
   - **Purpose**: To assess the frequency of customer purchases, which is a key component in calculating CLV.

### 5. **Average Customer Lifespan**
   - **Definition**: Average duration over which a customer is active with the business.
   - **Formula**:
     - Average Customer Lifespan = Sum of all customer lifespans / Total number of customers
   - **Components**:
      - **Customer Lifespan**: Duration (in months or years) that a customer remains active with the business.
      - **Total number of customers**: Total customers tracked for their active duration.
   - **Purpose**: Provides an average lifespan for customers, used in CLV calculation to project long-term value.

### 6. **Age-Based Segmentation Calculation**
   - **Definition**: Segmenting customers based on age to observe differences in retention and CLV by demographic.
   - **Formula**:
     - There is no specific formula; rather, age ranges (e.g., 18-24, 25-34) are used to group customers.
   - **Purpose**: To assess how retention and CLV vary by age demographic, identifying which age groups have higher engagement and value.

### 7. **Engagement Level Segmentation**
   - **Definition**: Categorizes customers based on engagement level (e.g., high vs. low) to understand the impact of engagement on retention and CLV.
   - **Formula**:
     - Total Engagement = open count + login count + checkout count
     - Segmentation Logic: Customers are segmented into “high engagement” if their total engagement is above the median, and “low engagement” otherwise.
   - **Purpose**: To determine how different engagement levels contribute to overall business metrics like retention and CLV.

### 8. **Promotional Campaign Retention Analysis**
   - **Definition**: Measures retention rate by tracking customers across different campaign types to observe which campaigns are most effective.
   - **Formula**:
     - Retention rate is calculated separately for each campaign type using the retention rate formula, comparing post-campaign periods.
   - **Purpose**: To evaluate campaign effectiveness in retaining customers and driving long-term value.

### 9. **Monthly Retention and CLV Tracking**
   - **Definition**: Tracks retention and CLV metrics on a monthly basis to observe fluctuations and identify seasonal patterns.
   - **Formula**:
     - Retention and CLV are calculated using their respective formulas for each month and visualized over time.
   - **Purpose**: Provides insight into monthly trends, helping identify high and low retention months and CLV peaks associated with campaigns.

Each of these formulas and calculations supports the project’s goal to assess and improve customer retention and lifetime value through data-driven insights.

---

## Appendix C: Technical Glossary

| Term                         | Definition                                                                                                                                                                        |
|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Abandoned Cart Reminder**  | A notification or email sent to a customer who added items to their shopping cart but did not complete the purchase, encouraging them to return and complete the transaction.    |
| **Anniversary Offer**        | A personalized promotion provided to customers on key dates, like the anniversary of their first purchase or registration, to foster a stronger relationship.                    |
| **At-Risk Customers**        | Customers identified as having a high likelihood of churning based on predictive analytics or behavioral indicators.                                                             |
| **Binary Engagement Levels** | Basic classification of customer engagement into two groups (e.g., high and low) without accounting for moderate levels or varying engagement behavior.                         |
| **Churn Rate**               | The percentage of customers who have stopped engaging with the business during a given time period. Calculated as (Lost Customers / Active Customers in the Previous Month) x 100. |
| **Cohort Analysis**          | A type of analysis that groups customers based on shared characteristics, such as the month of their first purchase, to observe behavior over time.                             |
| **Customer Churn**           | The rate at which customers stop doing business with a company over a specified period. Churn rate is often used to measure the effectiveness of retention efforts.               |
| **Customer Lifetime Value (CLV)** | The total value a customer is expected to bring to a business over the entire duration of their relationship, factoring in repeat purchases and engagement.       |
| **Customer Retention**       | The ability of a business to keep its customers over a specified period. High customer retention is often a sign of customer satisfaction and loyalty.                             |
| **Customer Segmentation Model** | A framework that classifies customers into groups based on behaviors or demographics, used to target marketing strategies and personalize engagement efforts.             |
| **Data-Driven Personalization** | A method of customizing customer interactions based on data insights such as purchase history and preferences, aiming to make engagement more relevant and timely.        |
| **Double Points Day**        | A loyalty program feature offering customers double the usual reward points for purchases on specific days, incentivizing repeat engagement.                                    |
| **Dynamic Segmentation**     | An approach to customer segmentation that updates in real time or periodically based on recent data, allowing for a more flexible, responsive marketing strategy.                |
| **Engagement Level**         | A measure of how actively a customer interacts with a business, which can be categorized into levels such as low or high based on frequency and recency of interactions.         |
| **Flash Sale**               | A type of promotional campaign that offers significant discounts for a short period, aimed at boosting immediate sales and customer engagement.                                |
| **High CLV During Campaign Peaks** | The elevated Customer Lifetime Value (CLV) observed during promotional or seasonal sales events, highlighting periods where customer spending increases sharply.          |
| **High Engagement**          | Customers who interact frequently with the business, indicated by regular purchases and interaction with promotional content.                                                     |
| **Loyalty Incentives**       | Rewards or benefits offered to customers to encourage ongoing engagement, such as discounts, free products, or bonus points.                                                     |
| **Machine Learning Model**   | A computational model that learns from historical data patterns to make predictions or automate decisions, such as predicting customer churn.                                    |
| **Members-Only Specials**    | Exclusive benefits, products, or sales events available only to loyalty program members or subscribers, encouraging engagement through a sense of exclusivity.                  |
| **Monthly Retention Rates**  | The percentage of customers who continue to engage with the business month by month, used to assess the effectiveness of retention strategies over time.                        |
| **Multivariate Analysis**    | An analytical approach that examines the influence of multiple variables at once to understand complex interactions and identify patterns across segments.                       |
| **Personalized Touchpoints** | Specific, customized interactions with customers, such as follow-up emails, exclusive offers, or product recommendations, aimed at improving engagement and satisfaction.       |
| **Predictive Analytics**     | Using historical data and statistical techniques to predict future behavior, such as identifying customers likely to churn.                                                     |
| **Promotional Campaign**     | A marketing strategy involving time-limited offers or discounts designed to increase customer engagement and purchases during specific periods.                                  |
| **Real-Time Monitoring**     | Continuously tracking metrics (e.g., CLV, retention rates) as new data comes in, allowing for timely adjustments to strategies based on recent customer activity.               |
| **Recommendation Algorithm** | A tool used to suggest products to customers based on their previous purchases, browsing behavior, and similar customer profiles, increasing the relevance of engagement.       |
| **Retention Strategy**       | A set of methods and actions used by a business to keep customers actively engaged and reduce churn over time.                                                                  |
| **Seasonal Analysis**        | Reviewing customer behavior in relation to specific seasons or holidays, to identify engagement trends and optimize campaign timing for maximum impact.                          |
| **Short-Term Retention Success** | The initial retention of customers following a recent purchase or campaign event, often indicating immediate engagement effectiveness without a long-term guarantee.           |
| **Subscription or Membership Program** | A loyalty-based offering where customers pay a recurring fee in exchange for exclusive benefits, encouraging ongoing commitment.                                          |
| **Targeted Retention Strategies** | Retention tactics customized to specific customer segments, such as age or engagement level, to address unique needs and enhance engagement.                               |
| **Tiered Loyalty Program**   | A structured customer loyalty program that offers increasing benefits as customers reach higher levels or “tiers” based on their spending or engagement.                        |
| **VIP Support**              | Enhanced customer service provided to top-tier or high-value customers, often including faster response times, priority handling, and exclusive support options.                |
