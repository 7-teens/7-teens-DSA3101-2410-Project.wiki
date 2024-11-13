## Data cleaning processes

## Feature engineering techniques
### Outlier Detection and Treatment

**Data Cleaning for products_cleaned dataset:**
We want to clean the products_cleaned dataset so that we can make use of the products sold on Shopee to generate synthetic data for our sales dataset.

```
# Define the list of phrases to filter out in the title column
filter_phrases = ['do not purchase', 'free gift with purchase', 'not for sale', 'free gift', 'not for sell', 'gwp', 'gift with purchase']
pattern = '|'.join(filter_phrases)

# Filter the DataFrame to exclude rows with titles containing specified phrases and total_sold == 0
# Filter the DataFrame to exclude rows with specified phrases in 'title', 'total_sold' equal to 0, and 'price_actual' outside the 1 to 10000 range
products_cleaned = products_cleaned[
    ~products_cleaned['title'].str.contains(pattern, case=False, na=False) &
    (products_cleaned['total_sold'] != 0) &
    (products_cleaned['price_actual'] >= 1) &
    (products_cleaned['price_actual'] <= 10000)
]
```

* Removed products with total_sold == 0 : Ensure that products in sales dataset are sold before.

* Removed products with ‘free gift’, ‘not for sale’, ‘gwp’, ‘do not purchase’, ‘gift with purchase’ in their title: Ensure that products used in our sales dataset are actual products purchased by customers. Based on observations, this approach could also eliminate products with extreme pricing, as sellers often set the prices of these free gifts either excessively high or excessively low.

* We also observe that there are two products with unusually high prices (> 0,000), but the title does not match the filtered phrases. So we manually removed them so that those values will not skew the data.


## SQL queries used for data transformation (with explanations)

## Final dataset structure


