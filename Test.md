# Code Implementation Breakdown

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
1. **Early Cohorts Show Strong Initial Retention**: Cohorts such as January, February, and March 2019 maintain relatively higher retention rates over a few months. For instance, the March 2019 cohort has a retention rate of 100% in the first month and maintains a reasonable rate (51%) even three months after the initial purchase. Similarly, the February 2019 cohort has a retention rate of 100% in the first month and maintains a reasonable rate (55%) even four months after the initial purchase.
2. **Retention Drops Rapidly Over Time**: Across all cohorts, there is a noticeable decline in retention rates within a few months. This suggests that while customers initially engage with repeat purchases, maintaining engagement becomes challenging over longer periods.
3. **Retention Stability for August 2019 Cohort**: The August 2019 cohorts display unique retention patterns. It shows a high retention rate of 100% in the second and third months of repeat purchases, and still mantain 30-40% customer by the end of the year. These patterns suggest that certain factors in August may have contributed to stronger customer retention during these months.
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

### General Observations

1. **Under 18 Age Group**:
   - **Retention Patterns**: There is a strong initial retention rates for each cohort (starting at 100%) in the first month. This indicates that new customers in this age group are initially engaged and likely to make repeat purchases in the month following their first purchase.  However, there is a notable decline in retention rates as months progress. For example, for the Januarty 2019 cohort, retention drops from 100% in the first month to 56% in the second month and continues to decline gradually, showing only 44% by the last month of the year. Additionally, retention varies significantly across cohorts. Some cohorts, like January 2019 and February 2019, maintain relatively higher retention rates, while others, such as March 2019 and May 2019, drop quickly to 0%, indicating a lack of long-term engagement in certain groups.
   - **Long-Term Retention**: There is a general trend of diminishing retention rates over time. For several cohorts, retention falls to 0% after a few months, especially for those starting later in the year, like March 2019 and May 2019. This suggests that customers in this age group struggle with long-term engagement and are less likely to make repeat purchases after a few months. Additionally, the cohorts from the beginning of the year (e.g., January 2019) exhibit slightly better long-term retention than later cohorts, though this still declines significantly over time. This could indicate seasonal purchasing behaviors or marketing campaigns that were more effective earlier in the year.
   - **Interpretation**: Since the initial retention of this age group is high but declines sharply, the business might benefit from implementing strategies to maintain engagement beyond the first few months. Loyalty programs, personalized offers, or reminder notifications could encourage repeat purchases. Besides, considering the varying retention rates across cohorts, it would be useful to analyze the effectiveness of any campaigns or engagement strategies employed at different times of the year. Identifying successful practices from high-retention cohorts like January 2019 could provide insights to replicate in future campaigns.

2. **18-24 Age Group**:
   - **Retention Patterns**: Retention for this age group is relatively strong in the initial months, particularly for cohorts that made their first purchase early in the year. The January 2019 cohort begins with 100% retention, maintaining around 70-73% for the next few months, showing a steady but gradual decline. Similar patterns are observed in the February and March cohorts, though they decline slightly faster.
   - **Long-Term Retention**: By June to October 2019, retention rates continue to decrease gradually, with most cohorts stabilizing at around 30-45%. For example, the March cohort reaches 32% by October 2109, indicating a consistent drop-off over time. Retention rates decline even further toward the end of the year, with most cohorts dropping to around 0-20% in November and December.
   - **Interpretation**: This age group likely needs a mix of engaging content and value-driven incentives to sustain interest beyond the first few months, as engagement drops off without substantial long-term reinforcement.

3. **25-34 Age Group**:
   - **Retention Patterns**: The January 2019 cohort shows high retention in the initial months, with retention rates starting at 100% and remaining around 75-79% through April and May. This reflects strong initial engagement. Other cohorts show a gradual decrease in retention over time, but still maintain moderate rates for a few months after the first purchase. For instance, the May 2019 cohort retains around 39-44% in the following months of June and July.
   - **Long-Term Retention**: Retention rates tend to decrease gradually over time. For instance, the January cohort stabilizes around 50-57% by **July and August**, while later cohorts have lower long-term retention, often between 20-40%. This indicates that customers in this age group may initially engage well but gradually reduce repeat purchases over time.
   - **Interpretation**: Customers in this age group appear to find value in the offerings, suggesting that a tailored long-term retention strategy could leverage their initial interest to foster loyalty and repeat engagement. 

4. **35-44 Age Group**:
   - **Retention Patterns**: Across multiple cohorts, initial retention remains high in the initial month of each cohort's purchase. For example, February 2019 and March 2019 cohorts each begin with 100% retention in their first month, similar to the January 2019 cohort. However, by the second and third months, retention rates start declining noticeably. The February 2019 cohort drops to 55% in March and further declines to 49% in April, while the March 2019 cohort retains 47% in April before continuing to decrease. This trend shows a consistent pattern of high engagement initially, followed by a gradual but steady decline over time.
   - **Long-Term Retention**: Retention rates remain relatively low in the long term, with some months showing 0% retention in later stages. The occasional increase (such as the October 2019 cohort) suggests possible seasonal or campaign-driven engagement.
   - **Interpretation**: This age group demonstrates an initial willingness to re-engage but experiences a significant drop-off after the first few months. Loyalty-building efforts might be effective if applied soon after the initial purchase to maintain engagement, as long-term retention tends to be lower without ongoing initiatives.

5. **45-54 Age Group**:
   - **Retention Patterns**: This age group displays a strong initial retention rate, with retention beginning to drop off around months 4-6. However, the decline is less steep, with several cohorts retaining around 15-20% by later months.
   - **Long-Term Retention**: Long-term retention rates taper off, with most cohorts, like June 2019, dropping to around 17% by October 2019. However, a few cohorts, such as July 2019 and August 2019, continue to maintain higher retention rates, ranging from 60% to 100% in the later months.The August 2019 cohorts show notably high retention (100%) through several months, suggesting specific factors—such as campaigns or seasonal trends—that may have influenced their engagement.
   - **Interpretation**: The retention pattern indicates that the this age group has moderate loyalty, with consistent engagement in the early months. However, retention gradually declines over time. This demographic may respond well to targeted loyalty initiatives, especially as engagement levels start to stabilize. Offering exclusive content, loyalty rewards, or periodic re-engagement campaigns could help boost retention in the long term.

6. **55-64 Age Group**:
   - **Retention Patterns**: Initial retention is high but experiences a steady decline over the following months. For example, the January 2019 cohort retains around 70% by the June 2019 and continues to decrease gradually. Other cohorts, like March 2019 and April 2019, also show a significant drop in retention within the first few months, indicating a steady loss of engagement after the initial period.
   - **Long-Term Retention**:  Long-term retention stabilizes at lower rates (typically around 10-20%) for early cohorts, indicating less sustained engagement over time compared to younger groups. Some cohorts, such as May 2019, show retention rates of 8% in later months, while others, like August 2019, briefly maintain high retention (100%) before dropping off completely to 0%.
   - **Interpretation**: While this age group has lower long-term engagement, they demonstrate moderate loyalty in the mid-term. Retention strategies that emphasize personalized experiences or value-based rewards might encourage longer-lasting engagement, especially for cohorts showing initial responsiveness to engagement efforts.

7. **65+ Age Group**:
   - **Retention Patterns**: This group shows high initial retention, particularly for the January cohort, but quickly decreases in subsequent months.
   - **Long-Term Retention**: Retention declines significantly over time for most cohorts, with only a small portion of customers remaining engaged in the long term, often stabilizing at low levels or dropping to 0% for some cohorts.
   - **Interpretation**: The rapid disengagement indicates that current strategies may not resonate well with this age group. This suggests that a more tailored retention strategy, focusing on personalized communication or value-driven engagement, could help retain their interest and encourage repeat purchases among this demographic.

### Key Insights

1. **Effective Initial Retention Across All Age Groups**: All age groups display strong initial retention rates, indicating effective initial engagement strategies, likely through targeted advertising or onboarding processes that successfully attract new customers.
   
2. **Age-Specific Retention Decline Patterns**: Younger age groups (Under 18 and 18-24) experience rapid declines in retention, suggesting that the current retention strategy lacks elements to sustain their interest. The middle age groups (25-54) have better retention, suggesting potential for building longer-term loyalty within these age brackets.
   
3. **Middle-Aged Cohorts Show Higher Long-Term Engagement**: The 25-54 age groups exhibit slightly better retention, suggesting a higher likelihood of long-term engagement. These cohorts might benefit from further loyalty-driven strategies to enhance their retention potential.

4. **Older Demographics Show Declining Engagement**: The 55-64 and 65+ age groups display lower long-term retention, indicating that these demographics might require different approaches for effective engagement.

---

## Summary of Effectiveness of Current Retention Strategy

The current retention strategy appears **partially effective** but lacks long-term engagement capabilities. While initial retention rates for some early cohorts are relatively strong, there is a significant decline within a few months, with some cohorts showing retention rates as low as 0% just a few months after their initial purchase. This trend indicates that the retention strategy may successfully attract customers initially but struggles to maintain their interest over time.

- **Effective Elements**: 
   - The strategy is effective in engaging customers initially, as evidenced by high first-month retention rates. For example, the January 2019 cohort shows retention rates around 70-100% in the first month, suggesting that initial promotions, onboarding processes, or first-purchase incentives are effective in capturing customer interest.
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
   - For example, the January 2019 cohort shows a 100% retention rate in the first month, decreasing to 73% in February, then fluctuating between 50-73% until reaching 43% by the end of 2019.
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
   - The strategy is effective in driving initial engagement, as seen in the high first-month retention rates across both genders. For example, female cohorts show retention rates of around 70-100% in the initial months, suggesting that initial marketing efforts, promotions, or onboarding processes are capturing customer interest effectively.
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
   - **Retention Patterns**: High engagement customers exhibit strong initial retention, with the January 2019 cohort showing a retention rate of 100% in the first month, followed by consistently high rates (e.g., 82-84%) over the next few months.
   - **Long-Term Retention**: Retention gradually decreases over time but stabilizes at a relatively higher rate for high-engagement customers compared to low-engagement ones. For instance, by mid-year (July 2019), most cohorts retain around 40-50% of customers. However, by the end of the year (November and December), retention levels for most cohorts are lower, generally stabilizing between 20-60%.
   - **Interpretation**: High engagement customers maintain more stable retention, indicating that these customers are more likely to remain loyal and continue engaging with the brand over a longer period.

2. **Low Engagement Customers**:
   - **Retention Patterns**: Retention among low engagement customers drops significantly within the first few months. The January 2019 cohort starts with a 100% retention rate in the first month, but it drops to around 50-60% within the next two months.
   - **Long-Term Retention**: The retention rate for low engagement customers decreases sharply, stabilizing at low levels. By mid-year (July 2019), most cohorts retain around 30%, and by the end of the year, retention rates fall to 0-10%.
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


