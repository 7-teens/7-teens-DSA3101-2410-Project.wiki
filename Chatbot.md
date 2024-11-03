# Code Implementation Breakdown

For further code implementation, please refer to the [Chatbot Notebook](https://github.com/7-teens/7-teens-DSA3101-2410-Project/blob/main/Chatbot/chatbot_non%20api%20with%20explanations.ipynb) in the GitHub repository.

---

## Step 1: Importing Required Libraries

In this step, we import all the necessary libraries to set up our chatbot. Each library serves a specific function to help manage data, handle language model processing, and perform text manipulation.

```python
import pandas as pd
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch
import re
import datetime
import string
import time
```

### Explanation of Libraries

1. **Pandas (`pd`)**  
   - **Purpose**: The `pandas` library is crucial for data manipulation and analysis. Here, it is used to load, process, and manage structured data from CSV files related to customer, order, and product information.
   - **Usage in Chatbot**: Pandas enables the chatbot to filter, query, and format data effectively, ensuring accurate responses based on customer and product details.

2. **Transformers (`AutoModelForCausalLM`, `AutoTokenizer`)**  
   - **Purpose**: We use Hugging Face’s `transformers` library to integrate a pre-trained language model, specifically DialoGPT, which allows the chatbot to understand and generate human-like responses.
   - **Components**:
     - `AutoModelForCausalLM`: This model architecture is designed for causal language modeling, which is ideal for conversational AI.
     - `AutoTokenizer`: The tokenizer converts text input into a format that the model can understand and processes text output from the model into readable sentences.
   - **Usage in Chatbot**: This model acts as the "brain" of the chatbot, generating responses based on user input.

3. **Torch (`torch`)**  
   - **Purpose**: `torch` is the core library of PyTorch, a deep learning framework that handles tensors (multidimensional arrays) for machine learning models.
   - **Usage in Chatbot**: It ensures the chatbot can process and generate text by handling the input/output tensors for the language model, enabling conversational capabilities.

4. **Regular Expressions (`re`)**  
   - **Purpose**: The `re` library is used for working with regular expressions, which are patterns that help in searching and extracting information from text.
   - **Usage in Chatbot**: Regular expressions help detect user intent and extract relevant entities, such as customer IDs, product names, or order IDs, from user queries. This extraction is essential for personalizing responses.

5. **Datetime (`datetime`)**  
   - **Purpose**: The `datetime` library is essential for working with dates and times in Python, allowing the chatbot to handle customer and order dates effectively.
   - **Usage in Chatbot**: This library enables the chatbot to perform date calculations, such as determining the last login time or checkout date, providing timely and relevant responses to users.

6. **String (`string`)**  
   - **Purpose**: The `string` library provides utility functions for common string operations.
   - **Usage in Chatbot**: It is used to clean up product names by removing punctuation, improving the accuracy of product matching when processing user queries.

7. **Time (`time`)**  
   - **Purpose**: The `time` library is used to measure execution time in Python, specifically for tracking the chatbot's response time.
   - **Usage in Chatbot**: It tracks the response time for each user query, enabling performance evaluation to ensure a quick and efficient user experience.

### Summary

These libraries collectively allow the chatbot to:
- Efficiently process structured data from CSV files.
- Integrate with a pre-trained conversational model.
- Identify user intent and entities in text input.
- Provide timely responses based on dates and customer activities.
- Measure and optimize response times.
---

## Step 2: Loading Datasets

In this step, we load the datasets containing information about customers, orders, and products. These datasets are critical for the chatbot’s functionality, allowing it to access and utilize structured data for answering queries.

```python
# Load datasets
customers_df = pd.read_csv("../Cleaned_Datasets/customer_SG_only.csv", index_col=0)  # customer data
orders_df = pd.read_csv("../Cleaned_Datasets/orders_generated.csv", index_col=0)  # order data
products_df = pd.read_csv("../Cleaned_Datasets/products_cleaned.csv", index_col=0)  # product data

# Convert customer_id columns to strings in both DataFrames
customers_df['customer_id'] = customers_df['customer_id'].astype(str)
orders_df['customer_id'] = orders_df['customer_id'].astype(str)
```

### Explanation of Code

1. **Loading the Datasets**  
   - We load three CSV files into separate Pandas DataFrames:
     - `customers_df`: Contains data on customers, including `customer_id`, last login date, and last checkout date.
     - `orders_df`: Stores information about orders, such as `order_id`, `product_id`, `customer_id`, and order time.
     - `products_df`: Holds product details like titles, prices, and ratings.
   - Each dataset uses the `index_col=0` argument to set the first column as the index, which helps maintain the structure and enables efficient data querying.

2. **Converting `customer_id` to String**  
   - After loading, the `customer_id` columns in `customers_df` and `orders_df` are converted to strings using `.astype(str)`.
   - **Purpose**: This ensures consistency in data types across DataFrames, which is essential for data matching and lookups. For example, if a `customer_id` is queried from `customers_df`, it must match the `customer_id` format in `orders_df` to retrieve accurate information.

### Summary

This step ensures that:
- All necessary datasets are loaded and accessible for the chatbot’s operations.
- The `customer_id` data type is standardized across datasets, preventing issues during cross-referencing and enhancing data consistency.

---

## Step 3: Loading Pre-trained DialoGPT Model

In this step, we integrate a pre-trained language model, DialoGPT, which is crucial for enabling the chatbot to generate conversational responses based on user input.

```python
# Load pre-trained DialoGPT model and tokenizer (LLM integration)
model_name = "microsoft/DialoGPT-medium"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(model_name)
```

### Explanation of Code

1. **Model Selection**  
   - The `model_name` variable specifies the model we are using: `"microsoft/DialoGPT-medium"`. DialoGPT is a fine-tuned version of the GPT-2 model, optimized for generating responses in a dialogue format, making it ideal for chatbots.

2. **Tokenizer Initialization**  
   - `AutoTokenizer.from_pretrained(model_name)`: This line loads the tokenizer associated with the `DialoGPT` model. The tokenizer is responsible for converting text input (user queries) into a tokenized format that the model can understand and process.
   - **Importance**: Tokenization is essential because the model cannot process plain text. Instead, it requires inputs in the form of tokens (numerical representations of words).

3. **Model Initialization**  
   - `AutoModelForCausalLM.from_pretrained(model_name)`: This line loads the actual `DialoGPT` model. The model utilizes the GPT-2 architecture and is capable of generating responses based on the given tokenized input.
   - **How it Works**: The model is autoregressive, meaning it generates responses one word at a time, using the context from previous words in the sentence.

### Summary 
By loading both the `tokenizer` and `model`, the chatbot becomes capable of interpreting user queries and generating appropriate responses. The `DialoGPT` model's fine-tuning on dialogue data makes it particularly suitable for generating conversational and contextually relevant replies.

This setup allows the chatbot to interact naturally, providing users with coherent and contextually accurate responses.

---

## Step 4: Context Management Setup

In this step, we set up a context management system that enables the chatbot to handle follow-up questions more naturally by remembering relevant details from previous interactions.

```python
# Context management for follow-up queries
context = {
    "last_product": None,  # Stores the last product mentioned
    "last_intent": None,   # Stores the last intent (price, rating, etc.)
    "last_customer": None, # Stores last customer ID
    "last_order": None     # Stores last order ID
}
```

### Explanation of Code

1. **Purpose of Context**  
   - The `context` dictionary is used to store key details about the last interaction, such as the last product queried, the intent of the query (e.g., asking about price or rating), the last customer ID, and the last order ID. This information allows the chatbot to "remember" what the user was asking about, enabling it to handle follow-up queries smoothly.

2. **Keys in Context Dictionary**  
   - `"last_product"`: Stores the name or identifier of the most recent product mentioned, so that if the user asks about "its price" or "its rating" without specifying a product name, the chatbot can refer to this stored value.
   - `"last_intent"`: Keeps track of the previous question’s intent, such as "price" or "rating," allowing the chatbot to provide appropriate responses based on the user's follow-up questions.
   - `"last_customer"`: Stores the last customer ID in case the user continues asking questions related to the same customer.
   - `"last_order"`: Stores the last order ID to handle order-related follow-up questions seamlessly.

3. **How Context Improves User Experience**  
   - By using the `context` dictionary, the chatbot can respond to follow-up queries without requiring the user to repeat information. For instance, if the user first asks about the price of a product and then follows up with a question about its rating, the chatbot can use the stored `last_product` and `last_intent` to provide the information without needing clarification. This makes interactions feel more natural and reduces user effort.

4. **Example Scenario**  
   - If the user initially asks, "What’s the price of the Apple iPad?", the `context` dictionary will store `"Apple iPad"` as `last_product` and `"price"` as `last_intent`. If the user then asks, "What about its rating?", the chatbot will refer to `last_product` to understand that the user is still asking about the Apple iPad, allowing it to answer accordingly.

This setup is essential for creating a conversational experience that feels coherent and context-aware.

---

## Step 5: LLM (DialoGPT) Chat Handling

In this step, we define a function to handle user interactions with the chatbot using the pre-trained DialoGPT model. This function processes user inputs, generates responses, and maintains conversation history for a natural conversational experience.

```python
# LLM (DialoGPT) Chat Handling
def chat_with_dialoGPT(user_input, chat_history_ids=None):
    new_input_ids = tokenizer.encode(user_input + tokenizer.eos_token, return_tensors='pt')
    bot_input_ids = torch.cat([chat_history_ids, new_input_ids], dim=-1) if chat_history_ids is not None else new_input_ids
    attention_mask = torch.ones(bot_input_ids.shape, dtype=torch.long)
    
    chat_history_ids = model.generate(
        bot_input_ids,
        max_length=1000,
        attention_mask=attention_mask,
        do_sample=True,
        top_p=0.92,
        top_k=50,
        pad_token_id=tokenizer.eos_token_id
    )

    response = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0], skip_special_tokens=True)
    return response, chat_history_ids
```

### Explanation

1. **User Input Tokenization**  
   - The function begins by **tokenizing** the user input, which involves converting the input text into numerical tokens that the model can process. 
   - It appends an **end-of-sequence (eos) token** to mark the end of the user input, ensuring the model knows where the input stops.

2. **Handling Conversation History**  
   - The function checks if there is any previous chat history stored in `chat_history_ids`. 
   - If there is existing history, it **concatenates the new input** to this history, allowing the model to consider previous interactions for contextual continuity. This helps the chatbot respond coherently within an ongoing conversation.

3. **Generating Responses**  
   - The **DialoGPT model** generates a response based on the tokenized input and chat history.
   - **Sampling parameters** like `top_p` (nucleus sampling) and `top_k` (top-k sampling) control the diversity of generated responses, ensuring a balance between creativity and relevance.
   - The model continues generating tokens until it reaches either the `max_length` or encounters a `pad_token`, which signals the end of response generation.

4. **Decoding the Response**  
   - The generated tokens are **decoded back into human-readable text** using `tokenizer.decode()`.
   - The function returns the chatbot's response along with the updated `chat_history_ids`, which will be used to maintain context in subsequent interactions.

This setup enables the chatbot to handle user inputs fluidly, preserving the conversational flow and generating contextually appropriate responses.

---

## Step 6: Get Customer Information

In this step, we define a function to retrieve customer information, including their last login and checkout details, based on a given `customer_id`. This function helps the chatbot provide relevant details about the customer when requested.

```python
# Function to get customer information
def get_customer_info(customer_id):
    customer_id = str(customer_id)
    customers_df['customer_id'] = customers_df['customer_id'].astype(str)
    customer = customers_df[customers_df['customer_id'] == customer_id]
    
    if not customer.empty:
        last_login_days_ago = customer['last_login_day'].values[0]
        last_login_date = (datetime.datetime.now() - datetime.timedelta(days=int(last_login_days_ago))).strftime('%Y-%m-%d')
        checkout_message = "This customer has never checked out."
        
        last_checkout_days_ago = customer['last_checkout_day'].values[0]
        if last_checkout_days_ago.isdigit():
            last_checkout_date = (datetime.datetime.now() - datetime.timedelta(days=int(last_checkout_days_ago))).strftime('%Y-%m-%d')
            checkout_message = f"and their most recent checkout was {last_checkout_days_ago} days ago on {last_checkout_date}."
        
        context["last_customer"] = customer_id  # Store for future queries
        return f"Customer {customer_id} last logged in {last_login_days_ago} days ago on {last_login_date} {checkout_message}"
    
    return "Could not find the customer. Please check the ID!"
```

### Explanation

- **Customer ID Matching**  
  - The `customer_id` is converted to a string and matched against the `customers_df` dataframe to retrieve customer details.
  
- **Last Login Calculation**  
  - If the customer is found, the function calculates how many days ago the customer last logged in based on the `last_login_day` column, and formats it as a readable date.

- **Checkout Status**  
  - The function checks if the customer has ever checked out. If they have, it calculates the last checkout date and formats it. If not, it returns a message stating that the customer has never checked out.

- **Context Update**  
  - The `customer_id` is stored in the `context` for future use, ensuring that follow-up queries can reference the same customer without needing the ID to be repeated.

This function allows the chatbot to quickly access and return relevant customer information, enhancing the user's experience by providing accurate and timely details.

---

## Step 7: Product Recommendation Based on Customer History

In this step, we create a function to generate product recommendations for a customer based on their purchase history. This function leverages the customer's past orders to avoid suggesting items they have already bought.

```python
# Function to recommend products based on customer history 
def recommend_products(customer_id):
    customer_id = str(customer_id)  # Ensure customer_id is a string
    
    # Get customer's past orders
    customer_orders = orders_df[orders_df['customer_id'] == customer_id]
    
    if customer_orders.empty:
        # If no orders, select 3 popular products
        product_recommendations = products_df[['title', 'price_actual']].sample(3)
        return "This customer has no past orders. Here are some popular recommendations:\n" + \
               product_recommendations.to_string(index=False)
    
    # Get the list of product IDs that the customer has already purchased
    purchased_product_ids = customer_orders['product_id'].unique()
    
    # Recommend products that the customer hasn't purchased yet
    available_products = products_df[~products_df['product_id'].isin(purchased_product_ids)]
    
    if available_products.empty:
        return "No new product recommendations at the moment."
    
    # Select 3 products from the remaining ones
    recommended_products = available_products.sample(min(3, len(available_products)))
    
    # Format the output
    recommendations = recommended_products[['title', 'price_actual']].to_string(index=False)
    return f"Based on your purchase history, I recommend these products:\n{recommendations}"
```

### Explanation

- **Convert Customer ID**  
  - The `customer_id` is converted to a string to ensure compatibility when filtering data from the `orders_df` dataframe.

- **Retrieve Past Orders**  
  - The function retrieves the customer's past orders by filtering `orders_df` based on the `customer_id`. This allows the function to analyze the items the customer has previously purchased.

- **Popular Recommendations for New Customers**  
  - If the customer has no prior orders (e.g., a new customer), the function selects 3 random popular products from `products_df` to recommend. This ensures the chatbot has suggestions ready, even for first-time customers.

- **Identify Already Purchased Products**  
  - The function creates a list of `product_id`s that the customer has already bought. This list helps in filtering out products the customer has seen before.

- **Filter Out Purchased Products**  
  - The function filters `products_df` to exclude products that the customer has previously bought. This ensures only new items are recommended.

- **Select 3 Product Recommendations**  
  - The function randomly selects up to 3 products from the filtered list of available products. If fewer than 3 products are available, it returns all of them.

- **Format Recommendations**  
  - Finally, the function formats the recommendations, listing product titles and prices, and returns this information for display.

This function allows the chatbot to provide personalized and relevant product recommendations based on each customer’s unique purchase history.

---

## Step 8: Order Status Function

In this step, we implement a function to retrieve the status of a specific order using the order ID. This function checks if the provided order ID exists in the order dataset and retrieves relevant details if found.

```python
# Function to get order status
def get_order_status(order_id):
    order_id = str(order_id)  # Ensure order ID is a string
    orders_df['order_id'] = orders_df['order_id'].astype(str)

    order = orders_df[orders_df['order_id'] == order_id]
    if not order.empty:
        product_id = order['product_id'].values[0]
        order_time = order['order_time'].values[0]
        context["last_order"] = order_id  # Store order ID for follow-up
        return (f"Good news! Order {order_id} was placed on {order_time}. "
                f"The order includes product {product_id}. ")
    else:
        return (f"Oops, it seems there’s no order with ID {order_id}. "
                "Can you please check the ID and try again? I’m here to help!")
```


### Explanation

- **Order ID Conversion**  
  - The `order_id` is converted to a string to ensure consistency when comparing with the `order_id` column in `orders_df`.

- **Data Lookup**  
  - The function searches `orders_df` for any entry with the provided `order_id`. This allows it to check if the order exists in the dataset.

- **Retrieve Product and Order Time**  
  - If a matching order is found, the function retrieves the `product_id` and `order_time` associated with the order. This information is included in the response to inform the user about the details of their order.

- **Context Update**  
  - The `order_id` is stored in the `context` dictionary for follow-up queries, allowing the chatbot to remember the order in case the user asks additional questions about it.

- **Error Handling**  
  - If the order ID does not exist in `orders_df`, the function provides a helpful message indicating that the order was not found, prompting the user to check the ID and try again.

This function enhances the chatbot's ability to provide real-time order information, allowing customers to quickly check the status and details of their purchases.

---

## Step 9: Product Information (Price/Rating) Handling

In this step, we implement a function to handle queries related to product information, specifically price or rating. This function processes the user’s input to identify a product by its name and return either the price or the rating as requested.

```python
# Function to handle product-related queries (price or rating)
def get_product_info(product_name, info_type="price"):
    # Clean up the product name by removing punctuation
    product_name_cleaned = product_name.translate(str.maketrans('', '', string.punctuation))
    
    # Split the user input into individual keywords
    keywords = product_name_cleaned.split()
    
    # Perform a case-insensitive search for rows that contain all keywords in the title
    matching_products = products_df[
        products_df['title'].apply(lambda x: all(kw.lower() in x.lower() for kw in keywords))
    ]
    
    if not matching_products.empty:
        # Get the first match (can be expanded to multiple matches if needed)
        product = matching_products.iloc[0]
        price = product['price_actual']
        rating = product['item_rating']
        title = product['title']
        
        # Store product context for follow-up
        context["last_product"] = title  # Use the product title for follow-up queries
        context["last_intent"] = info_type  # Whether the user asked for price or rating
        
        # Provide appropriate information based on info_type
        if info_type == "price":
            return (f"I found the product you're looking for! The '{title}' is priced at {price}. ")
        elif info_type == "rating":
            return (f"The '{title}' has a rating of {rating} stars.")
    else:
        return f"I couldn't find any product containing the keywords '{product_name}'. Please try different keywords!"
```

### Explanation

- **Product Name Cleaning**  
  - The function first removes any punctuation from the `product_name` input using `str.maketrans`. This ensures that punctuation does not interfere with the keyword-based search.

- **Keyword Extraction**  
  - The cleaned product name is split into individual keywords, allowing the function to perform a flexible search that can match products containing all keywords.

- **Product Matching**  
  - The function performs a case-insensitive search in `products_df` by checking if each keyword is present in the product titles. This search ensures that only products containing all specified keywords are considered matches.

- **Product Retrieval**  
  - If there are matching products, the function retrieves the first product found. This product's `price_actual`, `item_rating`, and `title` are stored for response generation.

- **Context Update**  
  - The product title and intent type (price or rating) are stored in `context`, enabling the chatbot to remember the last product the user inquired about. This allows for follow-up questions on the same product.

- **Response Based on Intent Type**  
  - The function checks `info_type` to determine whether the user requested the price or rating. It returns a response containing the appropriate information.
  
- **Error Handling**  
  - If no product matches the keywords, the function informs the user and suggests trying different keywords.

This function allows the chatbot to respond effectively to product-related queries, enhancing the user's experience by providing relevant information based on their request.

---

## Step 10: Intent Detection and Entity Extraction

In this step, we define a function to detect user intent and extract relevant entities from the input. By analyzing the user's input text, the function can identify specific types of requests, such as customer queries, order queries, product information requests, or general inquiries. 

```python
# Regex-based intent detection
def detect_intent_and_entities(user_input):
    # Prioritize recommendation detection over customer queries
    if "recommend" in user_input.lower() and "customer" in user_input.lower():
        customer_id = re.search(r'\d+', user_input).group(0)
        return "recommendation", {"customer_id": customer_id}

    # Regex patterns to detect customer query intent
    if re.search(r'customer.*id.*\d+', user_input, re.IGNORECASE):
        intent = "customer_query"
        customer_id = re.search(r'\d+', user_input).group(0)
        return intent, {"customer_id": customer_id}
    
    # Regex patterns to detect order query intent
    if re.search(r'order.*id', user_input, re.IGNORECASE):
        intent = "order_query"
        order_id = re.search(r'order_[0-9]+', user_input, re.IGNORECASE)
        return intent, {"order_id": order_id.group(0)} if order_id else {"order_id": None}
    
    # Regex patterns to detect product price or rating queries
    if re.search(r'price|rating', user_input, re.IGNORECASE):
        product_name_match = re.search(r'(?:price|rating) of (.+)', user_input, re.IGNORECASE)
        product_name = product_name_match.group(1).strip() if product_name_match else None
        intent = "product_price" if "price" in user_input.lower() else "product_rating"
        return intent, {"product_name": product_name}

    # Fallback for general queries
    return "general", {}
```

### Explanation

- **Recommendation Detection**  
  - This part checks if the user is requesting product recommendations by looking for the keywords "recommend" and "customer" in the input. If both words are present, the function identifies this as a recommendation request and extracts the `customer_id` for further processing.

- **Customer Query Detection**  
  - This section uses regular expressions to detect if the user is asking about a specific customer by looking for patterns like "customer id" followed by a number. If found, it assigns the intent as `customer_query` and extracts the `customer_id`.

- **Order Query Detection**  
  - The function identifies order-related queries by searching for the keyword "order" followed by "id". It extracts the `order_id` if available, sets the intent as `order_query`, and includes the `order_id` in the output. If no `order_id` is found, it returns `None` for `order_id`.

- **Product Price or Rating Query Detection**  
  - For price or rating inquiries, the function looks for the keywords "price" or "rating" in the input. It also attempts to capture the product name following "price of" or "rating of". The intent is set based on whether "price" or "rating" was mentioned, and the extracted `product_name` is returned for further processing.

- **General Query Fallback**  
  - If none of the specific patterns are matched, the function defaults to a general intent with an empty dictionary, indicating that no specific entity was extracted.

This intent detection and entity extraction function enables the chatbot to understand and categorize user requests, making it easier to handle a variety of queries in a structured way.

---

## Step 11: Collecting Customer Feedback

In this step, we define a function to collect feedback from users after a chatbot session. This function allows users to rate their experience on a scale of 1 to 5, providing valuable insights for assessing user satisfaction and improving the chatbot over time.

```python
# Function to collect customer feedback after the session
def request_feedback():
    feedback = input("Bot: How would you rate your experience on a scale from 1 to 5? ")
    if feedback.isdigit() and 1 <= int(feedback) <= 5:
        return int(feedback)
    return None
```

### Explanation

- **Feedback Prompt**  
  - This function prompts the user to rate their experience with the chatbot by asking for a score between 1 and 5. The input is stored in the variable `feedback`.

- **Input Validation**  
  - The function checks if the input is a valid integer between 1 and 5:
    - `isdigit()` ensures that the input is numeric.
    - The conditional statement verifies that the numeric value falls within the acceptable range (1 to 5).
    - If both conditions are met, the function converts the input to an integer and returns it as valid feedback.
    - If the input is not a valid number within the range, the function returns `None`, indicating that no valid feedback was provided.

- **Feedback Storage**  
  - The collected feedback score can be stored and analyzed later to measure user satisfaction. This data can help track performance over time and identify areas for improvement.

This feedback collection function adds a final touch to the chatbot session, allowing users to provide direct input on their experience. This feedback is essential for improving the chatbot’s performance and user experience in future interactions.

---

## Step 12: Chatbot Main Function with LLM and Metrics Collection

In this final step, we define the main chatbot function, which combines the LLM's conversational capabilities with metrics collection for evaluating the chatbot's performance. This function orchestrates user interactions, handles various query types, and records response times and user feedback.

```python
# Chatbot core function with LLM and metrics collection
def chatbot():
    print("Hi there! I'm your friendly chatbot, here to help you with any queries. Type 'quit' to exit the chat.")
    chat_history_ids = None  # Initialize chat_history_ids to None at the start
    total_queries = 0  # To track the number of queries handled
    response_times = []  # To track response times for efficiency evaluation
    feedback_scores = []  # To track user feedback ratings
    
    while True:
        user_input = input("You: ").strip().lower()
        
        # Check if the user wants to quit
        if user_input == 'quit':
            # Ask for feedback before quitting
            feedback = request_feedback()
            if feedback:
                feedback_scores.append(feedback)
                print(f"Thank you for your feedback! You rated this session {feedback}/5.")
            
            # Say goodbye and break the loop
            print("Goodbye! Feel free to ask for assistance anytime!")
            break

        # Start the timer to measure response time
        start_time = time.time()

        # Enhanced Natural Language Processing for intent and entity detection
        intent, entities = detect_intent_and_entities(user_input)

        # Handle customer queries
        if intent == "customer_query":
            customer_id = entities.get("customer_id")
            if customer_id:
                response = get_customer_info(customer_id)
            else:
                response = "It seems like you asked about a customer, but I couldn't find the ID. Please provide the customer ID."

        # Handle order queries
        elif intent == "order_query":
            order_id = entities.get("order_id")
            if order_id:
                response = get_order_status(order_id)
            else:
                response = "It seems like you asked about an order, but I couldn't find the order ID. Please provide the order ID."

        # Handle product queries based on intent
        elif intent in ["product_price", "product_rating"]:
            product_name = entities.get("product_name")
            
            if product_name:
                # Update product name in the context when a new product is mentioned
                context["last_product"] = product_name.translate(str.maketrans('', '', string.punctuation))
                context["last_intent"] = "price" if intent == "product_price" else "rating"
                
                # Respond with the appropriate information (price or rating)
                response = get_product_info(product_name, info_type=context["last_intent"])
            else:
                # If product name is not explicitly mentioned, check if there's a follow-up on the last product
                if context.get("last_product"):
                    product_name = context["last_product"]
                    # Update intent based on user input (switch between price or rating)
                    if "price" in user_input:
                        context["last_intent"] = "price"
                    elif "rating" in user_input:
                        context["last_intent"] = "rating"
                    
                    # Provide the appropriate information based on the updated intent
                    response = get_product_info(product_name, info_type=context["last_intent"])
                else:
                    response = "Could you please specify which product you're asking about?"

        # Handle product recommendations
        elif intent == "recommendation":
            customer_id = entities.get("customer_id")
            if customer_id:
                # First, get customer info
                customer_info = get_customer_info(customer_id)
                
                # Then, provide recommendations
                recommendations = recommend_products(customer_id)
                
                # Combine the two responses
                response = f"{customer_info}\n{recommendations}"
            else:
                response = "Please provide a customer ID to get recommendations."

        # Handle follow-up queries on the last product
        elif "price" in user_input and context.get("last_product"):
            # User asks for price after a previous query (like rating)
            product_name = context["last_product"]
            response = get_product_info(product_name, info_type="price")
            context["last_intent"] = "price"  # Update the intent to price

        elif "rating" in user_input and context.get("last_product"):
            # User asks for rating after a previous query (like price)
            product_name = context["last_product"]
            response = get_product_info(product_name, info_type="rating")
            context["last_intent"] = "rating"  # Update the intent to rating
        
        else:
            # Fallback to DialoGPT if no specific intent was detected
            response, chat_history_ids = chat_with_dialoGPT(user_input, chat_history_ids)

        # Stop the timer and calculate the response time
        end_time = time.time()
        response_time = end_time - start_time
        response_times.append(response_time)

        # Track the number of queries
        total_queries += 1

        # Print the chatbot's response
        print(f"Bot: {response}")

    # Calculate average response time and feedback scores for efficiency and satisfaction metrics
    if response_times:
        avg_response_time = sum(response_times) / len(response_times)
        print(f"\nAverage response time: {avg_response_time:.2f} seconds")

    if feedback_scores:
        avg_feedback_score = sum(feedback_scores) / len(feedback_scores)
        print(f"Average feedback rating: {avg_feedback_score:.1f}/5")

# Start the chatbot
chatbot()
```

## Explanation

- **User Interaction**  
  - The chatbot begins by greeting the user and waits for input. Users can type their queries or type "quit" to exit, which triggers the feedback function for a final rating.

- **Response Timing and Metrics**  
  - The chatbot tracks each query’s response time, which is stored for later analysis. The average response time is calculated after the session ends, giving an insight into the chatbot's responsiveness.

- **Intent and Entity Detection**  
  - Using the `detect_intent_and_entities` function, the chatbot determines the user's intent and relevant entities (such as customer IDs or product names) for more accurate responses.

- **Handling Various Query Types**  
  - The chatbot can respond to:
    - **Customer queries** (e.g., last login date),
    - **Order queries** (e.g., order status),
    - **Product information** (price or rating),
    - **Recommendations** (suggested products based on purchase history).
  - If the input doesn't match these specific query types, it defaults to generating responses via the DialoGPT model.

- **Context Management**  
  - The chatbot keeps track of recent interactions for handling follow-up queries (like asking for the price or rating of the last mentioned product). This makes interactions smoother by reducing the need for users to repeat details.

- **Feedback Collection**  
  - After the session, the chatbot prompts users for feedback, which can later be analyzed to improve the chatbot experience.

This chatbot function serves as the core interaction loop, handling various types of queries, storing response times, collecting user feedback, and leveraging the LLM to provide a responsive and user-friendly experience.

---

# Integration of FastAPI for Enhanced Chatbot Functionality

The integration of FastAPI has transformed the chatbot into a comprehensive, efficient, and scalable solution. This integration leverages asynchronous processing to enhance performance, handling diverse user queries, such as retrieving customer details, order status, and product recommendations. Additionally, it incorporates feedback collection and metrics tracking for ongoing evaluation and improvement.

### **1. FastAPI Framework Setup**

FastAPI was chosen for its high performance and ability to handle asynchronous requests, making it ideal for a chatbot requiring rapid and concurrent responses. The FastAPI application is initialized as follows:

- Import necessary FastAPI libraries and initialize an app instance.

    ```python
    from fastapi import FastAPI
    from pydantic import BaseModel

    app = FastAPI()
    ```

This instance serves as the main interface for handling user interactions through various API endpoints.

### **2. Loading and Preprocessing Data**

To support data-driven interactions, customer, order, and product data are loaded from CSV files. These files are read into pandas DataFrames for efficient querying and manipulation.

- Load datasets from CSV files, and ensure 'customer_id' columns are of string type to avoid mismatches.

    ```python
    import pandas as pd
    import os

    base_dir = os.path.dirname(os.path.abspath(__file__))
    customers_df = pd.read_csv(os.path.join(base_dir, "../Cleaned_Datasets/customer_SG_only.csv"), index_col=0)
    orders_df = pd.read_csv(os.path.join(base_dir, "../Cleaned_Datasets/orders_generated.csv"), index_col=0)
    products_df = pd.read_csv(os.path.join(base_dir, "../Cleaned_Datasets/products_cleaned.csv"), index_col=0)

    customers_df['customer_id'] = customers_df['customer_id'].astype(str)
    orders_df['customer_id'] = orders_df['customer_id'].astype(str)
    ```

These DataFrames allow the chatbot to seamlessly access and filter data based on user queries.

### **3. Chatbot and General Conversation with DialoGPT**

To handle general conversational interactions, the chatbot uses the pre-trained DialoGPT model. The asynchronous nature of FastAPI enhances response time and allows for context-driven dialogue.

- Load the DialoGPT model and define the function to generate conversational responses.

    ```python
    from transformers import AutoModelForCausalLM, AutoTokenizer
    import torch

    model_name = "microsoft/DialoGPT-medium"
    tokenizer = AutoTokenizer.from_pretrained(model_name)
    model = AutoModelForCausalLM.from_pretrained(model_name)

    def chat_with_dialoGPT(user_input, chat_history_ids=None):
        new_input_ids = tokenizer.encode(user_input + tokenizer.eos_token, return_tensors='pt')
        bot_input_ids = torch.cat([torch.tensor(chat_history_ids), new_input_ids], dim=-1) if chat_history_ids else new_input_ids
        
        chat_history_ids = model.generate(
            bot_input_ids, max_length=1000, do_sample=True, top_p=0.92, top_k=50, pad_token_id=tokenizer.eos_token_id
        )
        response = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0], skip_special_tokens=True)
        return response, chat_history_ids.tolist()
    ```

This function generates a conversational response, using DialoGPT to maintain a friendly and interactive dialogue with the user.

### **4. Core API Endpoints**

The API structure includes various endpoints to handle specific user requests, such as retrieving customer details, checking order statuses, and providing product recommendations.

### Chat Endpoint (/chat/)

- The `/chat/` endpoint processes user inputs, detects intent, and generates responses tailored to the identified intent. It routes requests to the appropriate handler function based on intent (e.g., retrieving customer info, checking order status).

    ```python
    from fastapi import Request

    class ChatRequest(BaseModel):
        user_input: str
        chat_history_ids: list = None

    @app.post("/chat/")
    async def chat_with_bot(request: ChatRequest):
        user_input = request.user_input
        chat_history_ids = request.chat_history_ids or None

        intent, entities = detect_intent_and_entities(user_input)
        
        if intent == "customer_query":
            response = get_customer_info(entities["customer_id"])
        elif intent == "order_query":
            response = get_order_status(entities["order_id"])
        elif intent in ["product_price", "product_rating"]:
            product_name = entities.get("product_name")
            response = get_product_info(product_name, info_type=intent.split("_")[1])
        elif intent == "recommendation":
            response = recommend_products(entities["customer_id"])
        else:
            response, chat_history_ids = chat_with_dialoGPT(user_input, chat_history_ids)

        return {"response": response, "chat_history_ids": chat_history_ids if intent == "general" else None}
    ```

This endpoint allows the chatbot to dynamically determine the type of query and respond accordingly, whether by accessing customer information, checking an order, or recommending products.

### Feedback Endpoint (/feedback/)

- The `/feedback/` endpoint captures user feedback after interactions, enabling ongoing assessment of user satisfaction.

    ```python
    class FeedbackRequest(BaseModel):
        rating: int

    @app.post("/feedback/")
    async def collect_feedback(feedback: FeedbackRequest):
        if not (1 <= feedback.rating <= 5):
            raise HTTPException(status_code=400, detail="Rating must be between 1 and 5.")
        feedback_scores.append(feedback.rating)
        return {"message": f"Thank you for your feedback! You rated this session {feedback.rating}/5."}
    ```

This endpoint validates the rating (1 to 5) and stores it in a list for performance analysis.

### Metrics Endpoint (/metrics/)

- The `/metrics/` endpoint provides an overview of the chatbot’s performance, including metrics such as average response time and feedback score, which help in identifying areas for improvement.

    ```python
    @app.get("/metrics/")
    async def get_metrics():
        avg_response_time = sum(response_times) / len(response_times) if response_times else 0
        avg_feedback_score = sum(feedback_scores) / len(feedback_scores) if feedback_scores else 0
        
        return {
            "average_response_time": avg_response_time,
            "average_feedback_score": avg_feedback_score,
            "total_feedback_count": len(feedback_scores)
        }
    ```

This endpoint aggregates and returns metrics data, which is essential for monitoring chatbot efficacy and user satisfaction.

### **5. Example API Interaction Workflow**

To illustrate the chatbot’s capabilities, here’s an example interaction workflow using the FastAPI integration:

**Example Workflow**: The user requests the "price of Apple Pencil."

1. **User Interaction**: The user inputs, "What is the price of Apple Pencil?"
2. **Intent Detection**: The `/chat/` endpoint detects a "product_price" intent and identifies "Apple Pencil" as the product.
3. **Data Querying**: The `get_product_info` function is called, querying the product dataset for the price of "Apple Pencil."
4. **Response Generation**: The bot responds with, "The Apple Pencil is priced at $99," or another relevant price based on the data.
5. **Feedback Collection**: If the user provides feedback on the interaction via the `/feedback/` endpoint, it is recorded for further analysis.

### **6. Using the API**

Here is a step-by-step guide on how to start and use the API.

### Step 1: Start the API Server

- **Open a Terminal**: Open your terminal or command prompt.
- **Navigate to Your Project Directory**: Change the directory to where your FastAPI code is located.

    ```bash
    cd /path/to/your/project/directory
    ```
    
- **Run the Uvicorn Server**: Start the server using the following command:

    ```bash
    uvicorn Chatbot.chatbot_api:app --reload --port 8001
    ```

  Here, `Chatbot.chatbot_api:app` refers to the file and app instance where your FastAPI code is located. Adjust this if your file structure or app name is different.

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/5aaa6f9d-bd6d-4571-b6e9-13e1d0a3a19e">

### Step 2: Access the API Documentation

- **Open the Swagger UI**: In your web browser, go to `http://127.0.0.1:8001/docs`.
- This is the interactive API documentation automatically generated by FastAPI using Swagger UI.

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/db79c0cb-1dc8-4b63-839c-0b3b39117a5a">

### Step 3: Test the Endpoints

In the Swagger UI, you’ll see the available endpoints (`/chat/`, `/feedback/`, `/metrics/`, etc.). Here’s how to use each one:

- **A. Testing the `/chat/` Endpoint**
  - Locate the `/chat/` Endpoint: Scroll down to find the `POST /chat/` endpoint.
  - Click **Try it out** to enable input fields.
  - Enter Input Parameters:
    - `user_input`: Enter the text you want to send to the chatbot, such as "What's the price of Apple Pencil?".
    - `chat_history_ids`: Leave this empty for the first question, as it is used for tracking chat context.
  - Click **Execute** to send the request to the API.
  - View the Response: Check the "Response body" section to see the chatbot’s response. You’ll see fields like "response" and "chat_history_ids".
  - For follow-up questions, copy `chat_history_ids` from the response and use it as input for the next request to maintain the conversation context.

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/3a611fdc-b394-42c1-9484-16957ec7ab0b">

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/b8f72cc5-2745-4746-8ae0-b236584f2732">

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/c3a7e110-94b3-4ad1-93f2-9f43e828a838">


- **B. Testing the `/feedback/` Endpoint**
  - Locate the `/feedback/` Endpoint: Find `POST /feedback/`.
  - Click **Try it out**.
  - Enter Feedback:
    - `rating`: Enter a rating from 1 to 5 to provide feedback on the chatbot session.
  - Click **Execute**.
  - View the Response: You should see a confirmation message like "Thank you for your feedback! You rated this session 5/5.".

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/f997cc64-7f5b-4404-a9c3-93d2682923bc">

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/7f49dc36-0b27-4c5d-b231-013b2be1579b">

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/f69c8d0f-a226-4f94-8af1-9ae87a31380e">

- **C. Testing the `/metrics/` Endpoint**
  - Locate the `/metrics/` Endpoint: Find `GET /metrics/`.
  - Click **Try it out**.
  - Click **Execute**.
  - View the Metrics: In the response, you should see data like `average_response_time`, `average_feedback_score`, and `total_feedback_count`.
    - `average_response_time` will show the average time taken to process chat responses.
    - `average_feedback_score` will reflect the average of all feedback ratings.
    - `total_feedback_count` will display the number of feedback submissions.

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/2b7bd82b-bb64-42aa-afad-b72943dc29eb">

<img width="1439" alt="image" src="https://github.com/user-attachments/assets/e1228cdd-1345-451e-993b-bd2281043501">

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/6af3f430-1566-4603-ba90-032301377de6">

### Step 4: Stop the Server

When you’re done testing, go back to the terminal and press **CTRL+C** to stop the Uvicorn server.

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/ac6f47d3-7d27-4fc2-9371-f3e60bd41b21">

### **7. Benefits of FastAPI Integration**

Integrating FastAPI has brought significant improvements to the chatbot system. Here’s a detailed breakdown of the advantages:

1. **Modularity and Maintainability**: FastAPI's endpoint structure enables a modular approach, where each functionality (e.g., chat, feedback, metrics) is encapsulated in separate endpoints. This improves maintainability by isolating each function, making it easier to update or modify without affecting the overall system.

2. **Enhanced Performance with Asynchronous Processing**: FastAPI natively supports asynchronous processing, which is critical for handling concurrent user requests in real-time. This allows the chatbot to efficiently manage multiple interactions simultaneously, reducing wait times and enhancing user experience.

3. **Real-Time Feedback and Continuous Improvement**: The feedback mechanism enables real-time collection of user ratings, providing a direct measure of user satisfaction. This feedback loop allows the chatbot to be iteratively improved based on user responses, helping to identify and address potential pain points.

4. **Scalability for Future Expansion**: With FastAPI’s flexibility, additional features can be easily added as new endpoints. For instance, new endpoints for handling returns or tracking loyalty points could be integrated without disrupting existing functionalities, allowing for future expansion of the chatbot's capabilities.

5. **Data-Driven Interactions with Context Awareness**: The chatbot’s context-tracking system retains information on recent interactions (e.g., last queried product or customer). This enables the bot to provide more relevant and contextually aware responses, contributing to a more personalized user experience.

6. **Detailed Analytics and Monitoring**: The `/metrics/` endpoint allows real-time monitoring of response times and average feedback scores, providing insights into the chatbot’s performance. This data supports data-driven decisions to optimize the bot’s responsiveness and accuracy over time.

In summary, the integration of FastAPI transforms the chatbot into a robust, scalable, and efficient tool capable of managing complex interactions and delivering a high-quality user experience. The API-based architecture enhances modularity, maintainability, and scalability, laying a solid foundation for future improvements and expansions.

---











