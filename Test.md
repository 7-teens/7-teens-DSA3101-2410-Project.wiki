# Code Implementation Breakdown

# 1. Exploratory Data Analysis (EDA)

## Step 1.1: Import Libraries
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

## Step 1.2: Loading Datasets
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

## Step 1.3: Exploratory Data Analysis (EDA) Function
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

## Step 1.4: Running EDA on Each Dataset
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

## Step 2.1: Handle Missing Values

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

#### Customer Data: Calculate Total Engagement Counts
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

