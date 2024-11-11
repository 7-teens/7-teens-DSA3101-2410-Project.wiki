## [Chatbot](https://github.com/7-teens/7-teens-DSA3101-2410-Project/wiki/E%E2%80%90Commerce-Chatbot-with-LLM-Integration-Using-Pandas-and-DialoGPT)
## Table of Contents

1. [Project Overview](#project-overview)  
   - A summary of the project's purpose and the overall approach to creating a conversational AI chatbot for an e-commerce platform using LLM technology.

2. [Project Objectives](#project-objectives)  
   - Detailed objectives focusing on business efficiency, customer experience, and technical reliability, emphasizing how the chatbot meets the e-commerce platform’s needs.

3. [Code Implementation Breakdown](#code-implementation-breakdown)  
   - An overview of the code structure, including data handling, intent recognition, response generation, and model integration. This section outlines key components and processes used in the chatbot’s development.

4. [Integration of FastAPI for Enhanced Chatbot Functionality](#integration-of-fastapi-for-enhanced-chatbot-functionality)  
   - Explanation of how FastAPI was utilized to handle API endpoints, manage asynchronous requests, and enhance scalability, creating a robust interface for the chatbot.

5. [User Guide: Chatbot Interaction](#user-guide-chatbot-interaction)  
   - Detailed steps for interacting with the chatbot, both through non-API and API methods.

6. [Leveraging Large Language Models (LLMs) for Personalized Customer Support](#leveraging-large-language-models-for-personalized-customer-support)  
   - A detailed look at the use of DialoGPT or other LLMs for generating human-like responses, maintaining conversational context, and providing personalized support. Evaluation of the chatbot’s effectiveness in improving customer experience.

7. [Potential Benefits of this Chatbot for the E-commerce Platform and Customers](#potential-benefits-of-this-chatbot-for-the-e-commerce-platform-and-customers)  
   - An analysis of the benefits this chatbot provides for both the business and its customers, including improved support efficiency, 24/7 availability, and personalized customer interactions.

8. [Challenges Encountered During Development and How They Were Addressed](#challenges-encountered-during-development-and-how-they-were-addressed)  
   - Reflection on the key challenges faced, such as intent detection accuracy, context management, and system performance, with insights into the solutions implemented to overcome these obstacles.

9. [Industry Analysis and Competitor Landscape](#industry-analysis-and-competitor-landscape)  
   - A comprehensive look at the current industry standards for e-commerce chatbots and a comparison with competitor solutions, highlighting the unique value proposition of this chatbot.

10. [Advanced Modeling Techniques](#advanced-modeling-techniques)  
    - Exploration of the advanced NLP techniques used, comparing transformer models with alternative chatbot frameworks like Rasa, and a rationale for choosing LLMs for this project.

11. [User Feedback and Iteration](#user-feedback-and-iteration)  
    - Explanation of the process for gathering user feedback, key iterations made to improve the chatbot’s performance, and enhancements based on real user interactions.

12. [Ethical Considerations and Impact](#ethical-considerations-and-impact)  
    - Analysis of the ethical aspects, such as data privacy, transparency in AI interactions, and potential social and economic impacts of deploying the chatbot.

13. [Scalability and Performance Testing](#scalability-and-performance-testing)  
    - Overview of the scalability measures implemented, performance testing outcomes, and optimizations to ensure the chatbot’s reliability and responsiveness at scale.

14. [Integration with Other Systems](#integration-with-other-systems)  
    - Explanation of the chatbot’s interoperability with other systems within the e-commerce platform, such as CRM and order management systems, for seamless data exchange and a unified customer experience.

15. [Recommendations for Strategic Enhancements and Implementation Roadmap](#recommendations-for-strategic-enhancements-and-implementation-roadmap)  
    - Prioritized recommendations for future development, including new features, technical upgrades, and a timeline for phased implementation to maximize the chatbot’s potential.

16. [Areas for Further Research and Potential Enhancements](#areas-for-further-research-and-potential-enhancements)  
    - Identification of research opportunities and potential improvements, such as expanding the language support, enhancing intent detection, and integrating more real-time data sources for a continuously improving customer experience.

---

Each section is designed to provide a comprehensive overview of the chatbot project, from development to deployment and future possibilities. This layout will guide readers through the chatbot's journey, offering insights into its technical, business, and user-centered aspects.

<a name="project-overview"></a>
# Project Overview

This project implements an AI-driven chatbot using Large Language Models (LLMs), specifically DialoGPT, to enhance customer support for an e-commerce platform. The chatbot is equipped to handle various customer inquiries, including product recommendations, order tracking, and general customer queries. By integrating LLM technology with structured data handling through Pandas and APIs, the chatbot provides efficient, context-aware, and personalized responses that contribute to improved customer satisfaction and engagement.

## Key Objectives
- **Automate Customer Support for Common Queries**: Automate responses for frequently asked questions, such as product price or order status, to provide rapid assistance and reduce the workload on human support agents.
- **Offer Personalized Recommendations**: Utilize user data and historical interaction context to recommend products based on purchase history, creating a more engaging shopping experience.
- **Enable Real-Time Data Retrieval**: Integrate with the e-commerce database to fetch up-to-date customer and order information, allowing accurate, data-driven responses.
- **Implement Feedback Mechanism for Continuous Improvement**: Collect feedback from users on their interactions with the chatbot to continuously improve the quality and relevance of responses.

## Key Phases of Development
1. **LLM Integration with DialoGPT**: Implemented DialoGPT for generating natural, conversational responses. The chatbot maintains conversation history using `chat_history_ids` to ensure context retention, enhancing user engagement with more coherent replies.

2. **Data Handling Using Pandas**: Loaded customer, product, and order data from CSV files into Pandas DataFrames, enabling efficient data access and manipulation. This approach supports real-time queries, such as retrieving customer details, product prices, and order statuses.

3. **Intent Detection with Regular Expressions**: Developed an intent detection system based on regular expressions (regex) to identify user requests accurately. The chatbot identifies specific intents (e.g., "customer query," "order query," "product price") based on keywords and patterns in user input.

4. **Context Management for Follow-Up Queries**: Implemented a `context` dictionary to store the last mentioned product, customer ID, or order ID, allowing the chatbot to handle follow-up questions without needing users to repeat information. This feature improves the continuity of conversations and user experience.

5. **Recommendation System for Product Suggestions**: Built a recommendation function that retrieves a customer’s purchase history and suggests products they haven’t yet purchased. If no purchase history is available, the chatbot suggests popular products. This functionality personalizes the shopping experience for users.

6. **User Feedback Collection**: Implemented a feedback collection function that prompts users to rate their chatbot experience on a scale from 1 to 5. The chatbot stores this feedback for analysis, providing insights for continuous improvement.

7. **API Integration Using FastAPI**: Built a FastAPI interface to expose the chatbot’s functionality as API endpoints, allowing external systems to interact with it. Key endpoints include:
   - **/chat/** for processing user input, detecting intent, and generating appropriate responses.
   - **/feedback/** for capturing user feedback on chatbot interactions.
   - **/metrics/** for retrieving performance metrics such as average response time and feedback score.

8. **Performance Tracking and Metrics Collection**: Tracked various metrics, including response time for each query, total queries handled, and feedback scores. These metrics allow assessment of chatbot performance, providing data for future optimizations.

## Approach to Achieving Goals
The chatbot leverages a combination of LLM capabilities, Pandas for data handling, FastAPI for API exposure, and regex-based intent detection. The core functionality includes:
- **Human-Like Interactions with LLM**: DialoGPT enables the chatbot to engage in natural dialogue, supporting a range of user queries while maintaining conversational flow.
- **Data-Driven Responses**: By integrating Pandas and real-time data access, the chatbot provides accurate responses based on the latest product, customer, and order information.
- **Intent-Based Query Handling**: Regex-based intent detection allows the chatbot to recognize user requests accurately, whether they involve customer information, order details, or product recommendations.
- **Context Management for Personalization**: The chatbot maintains context across interactions, allowing it to respond to follow-up questions in a way that feels intuitive and personalized for users.
- **Feedback-Driven Improvements**: The user feedback mechanism provides insights into user satisfaction, allowing for iterative refinement of responses and overall chatbot performance.

## Key Implementation Details in Code
- **Loading and Preprocessing Data**: Loaded customer, product, and order datasets from CSV files using Pandas, with data type adjustments to ensure consistency (e.g., converting `customer_id` to strings).
- **LLM-Based Response Generation**: Integrated DialoGPT for generating responses, maintaining chat history to retain context and ensure continuity.
- **Intent Detection**: Used regex to categorize user queries by detecting keywords related to customer, product, and order queries.
- **Recommendation Logic**: Implemented a recommendation function using historical data to suggest products that are relevant to the user’s purchase history.
- **API Endpoints with FastAPI**: Built FastAPI endpoints for handling chat requests, feedback submission, and metrics retrieval, enabling seamless integration with the main e-commerce platform.
- **Performance Monitoring**: Collected metrics on response times and feedback scores to evaluate the chatbot’s efficiency and user satisfaction.

---

<a name="project-objectives"></a>
# Project Objectives

The primary objective of this project is to develop a conversational AI chatbot for an e-commerce platform using large language model (LLM) technology. This chatbot is designed to improve customer experience, streamline support processes, and enhance business insights. The following objectives outline the intended impact for the e-commerce platform, its customers, and the technical standards the chatbot aims to achieve.

---

### 1. Business Objective: Enhance Operational Efficiency and Customer Retention

The chatbot supports the e-commerce platform in achieving greater operational efficiency by automating customer support tasks, offering 24/7 availability, and reducing the reliance on human support agents. Through automation and data-driven engagement, the chatbot helps the business retain customers and boost long-term loyalty.

- **Increase Efficiency of Customer Support Operations**  
  By addressing common customer inquiries—such as product details, order tracking, and account-related questions—the chatbot alleviates the workload on human agents. This enables the business to handle more queries without proportional increases in staffing, driving efficiency and reducing operational costs.

- **Improve Customer Retention**  
  Fast, consistent, and personalized support helps build trust and satisfaction, increasing the likelihood of repeat purchases. By reducing response times and improving service quality, the chatbot encourages customer loyalty and retention, directly impacting long-term revenue.

- **Generate Insights for Business Strategy**  
  Each interaction with the chatbot provides valuable data on customer preferences, frequently asked questions, and potential areas for service improvement. This data can be analyzed to refine product offerings, enhance marketing strategies, and tailor customer engagement initiatives, allowing the business to make informed, data-driven decisions.

---

### 2. Customer Objective: Deliver an Enhanced and Seamless Support Experience

The chatbot is designed to create a smooth and engaging support experience for customers, ensuring that their questions are answered promptly and accurately. This objective focuses on making the shopping journey more enjoyable, building customer trust, and promoting positive interactions.

- **Provide Immediate, 24/7 Assistance**  
  Customers gain access to support at any time, eliminating wait times associated with traditional customer service. Whether customers have questions about product availability or need help tracking their orders, the chatbot offers quick, accessible assistance that fosters a positive shopping experience.

- **Enable Personalized, Context-Aware Interactions**  
  By retaining conversation context, the chatbot offers personalized responses tailored to each customer’s prior queries. For instance, if a customer asks about a product's price, they can later inquire about its availability without having to specify the product again. This conversational continuity enhances the user experience by making interactions feel more intuitive and relevant.

- **Enhance Self-Service Capabilities**  
  The chatbot provides easy access to information on products, order statuses, and account information, empowering customers to find answers on their own. This reduces friction in the purchasing process, boosts customer confidence, and minimizes the likelihood of abandoned carts due to unanswered questions.

---

### 3. Technical Objective: Develop a Robust, Scalable, and Context-Aware Chatbot

From a technical perspective, the goal is to build a chatbot capable of handling high volumes of inquiries while maintaining accuracy, responsiveness, and contextual understanding. The chatbot is developed with advanced language modeling techniques to ensure it effectively understands and addresses customer needs.

- **Achieve Accurate Intent Recognition**  
  Utilizing LLM-based technology, the chatbot can accurately interpret diverse user inputs and identify customer intent, even when queries are phrased in different ways. This reduces misinterpretations and ensures that the chatbot delivers relevant, precise responses to a wide range of customer inquiries.

- **Maintain Contextual Awareness in Conversations**  
  The chatbot tracks conversational context, allowing it to respond accurately to follow-up questions and multi-part queries. This ensures a cohesive, fluid experience for the customer, enabling the chatbot to function more naturally and effectively handle complex interactions.

- **Ensure Scalability and Performance**  
  Built with scalable architecture, the chatbot can handle fluctuating traffic, particularly during peak periods such as holiday sales. The technical design focuses on maintaining low response times and high availability, ensuring that the chatbot remains responsive and reliable as user demand grows.

---

<a name="code-implementation-breakdown"></a>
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
customers_df = pd.read_csv("../Cleaned_Datasets/customers_sg.csv", index_col=0)  # customer data
orders_df = pd.read_csv("../Cleaned_Datasets/orders.csv", index_col=0)  # order data
products_df = pd.read_csv("../Cleaned_Datasets/products.csv", index_col=0)  # product data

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
        return f"Great news! We found the information for customer ID {customer_id}. Customer {customer_id} last logged in {last_login_days_ago} days ago on {last_login_date} {checkout_message}"
    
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
def get_order_status(order_id):
    # Check if the order_id exists in the DataFrame index
    if order_id in orders_df.index:
        # Retrieve the order details using .loc since order_id is the index
        order = orders_df.loc[order_id]
        product_id = order['product_id']
        order_time = order['order_time']
        
        # Store the order ID in the context for potential follow-up queries
        context["last_order"] = order_id  
        
        # Return a message with the order time and associated product ID
        return (f"Good news! Order {order_id} was placed on {order_time}. "
                f"The order includes product {product_id}. ")
    else:
        # If the order ID is not found, prompt the user to check the ID
        return (f"Oops, it seems there’s no order with ID {order_id}. "
                "Can you please check the ID and try again? I’m here to help!")
```

### Explanation

- **Order Lookup**  
  - The function checks if the provided `order_id` exists in the index of `orders_df`. This allows it to efficiently locate the order in the dataset, as `order_id` is set as the index.

- **Retrieve Product and Order Time**  
  - If a matching order is found, the function retrieves the `product_id` and `order_time` associated with the order. This information is included in the response to inform the user about the details of their order.

- **Context Update**  
  - The `order_id` is stored in the `context` dictionary for follow-up queries, allowing the chatbot to remember the order in case the user asks additional questions about it.

- **Error Handling**  
  - If the `order_id` does not exist in `orders_df`, the function provides a helpful message indicating that the order was not found, prompting the user to check the ID and try again.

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
        order_id = re.search(r'\b\d+\b', user_input)  
        return intent, {"order_id": int(order_id.group(0))} if order_id else {"order_id": None}

    
    # Regex patterns to detect product price or rating queries
    if re.search(r'price|rating', user_input, re.IGNORECASE):
        product_name_match = re.search(r'(?:price|rating) of (.+)', user_input, re.IGNORECASE)
        product_name = product_name_match.group(1).strip() if product_name_match else None
        intent = "product_price" if "price" in user_input.lower() else "product_rating"
        return intent, {"product_name": product_name}

    # Fallback for general queries
    return "general", {}
```

- **Recommendation Detection**  
  - This part checks if the user is requesting product recommendations by looking for the keywords "recommend" and "customer" in the input. If both words are present, the function identifies this as a recommendation request and extracts the `customer_id` for further processing.

- **Customer Query Detection**  
  - This section uses regular expressions to detect if the user is asking about a specific customer by looking for patterns like "customer id" followed by a number. If found, it assigns the intent as `customer_query` and extracts the `customer_id`.

- **Order Query Detection**  
  - The function identifies order-related queries by searching for the keyword "order" followed by "id". It then looks for any standalone number in the input as the `order_id`. If found, it sets the intent as `order_query` and includes the extracted `order_id` in the output as an integer. If no `order_id` is found, it returns `None` for `order_id`.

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

<a name="integration-of-fastapi-for-enhanced-chatbot-functionality"></a>
# Integration of FastAPI for Enhanced Chatbot Functionality

For further code implementation, please refer to the [Chatbot API Python file](https://github.com/7-teens/7-teens-DSA3101-2410-Project/blob/main/Chatbot/chatbot_api.py) in the GitHub repository.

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
    customers_df = pd.read_csv(os.path.join(base_dir, "../Cleaned_Datasets/customers_sg.csv"), index_col=0)
    orders_df = pd.read_csv(os.path.join(base_dir, "../Cleaned_Datasets/orders.csv"), index_col=0)
    products_df =  pd.read_csv(os.path.join(base_dir, "../Cleaned_Datasets/products.csv"), index_col=0)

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

<a name="user-guide-chatbot-interaction"></a>

## User Guide: Chatbot Interaction

This section provides detailed steps for interacting with the chatbot in both Non-API and API modes.

### Steps to Run the Non-API Chatbot

To interact with the chatbot without using an API, follow these steps:

1. **Open the Project Folder in VS Code**
   - Launch VS Code.
   - Open the project folder by navigating to: `7-teens DSA3101 2410 Project`.

2. **Locate the Chatbot Notebook**
   - Inside the Chatbot folder, find the Jupyter notebook file named `chatbot_non_api_with_explanations.ipynb`. This file contains the code and explanations for the chatbot’s functionality.

3. **Run the Chatbot Notebook**
   - Open the notebook file and click on "Run All" to execute all cells sequentially. This will initialize the chatbot.

4. **Ask Questions to the Chatbot**
   - After the code runs, a question input box will appear at the top of the notebook.
   - Type your question here to interact with the chatbot. You can ask a range of questions, and the chatbot will respond based on the implemented logic.

5. **View Chatbot Responses**
   - The chatbot’s responses will appear below Step 12, where the code processes user inputs and generates replies.

6. **Exit the Chatbot**
   - When you’re done, type "quit" to end the chatbot session.
   - After entering "quit," the chatbot will prompt you to rate your experience on a scale from 1 to 5.

7. **Review Chatbot Evaluation Metrics**
   - After quitting, the chatbot will display:
     - **Average Response Time:** The average time taken to respond to each question.
     - **Average Feedback Rating:** An average of all feedback ratings collected in the session.

---

### Steps to Run the API Chatbot

To interact with the chatbot using the API, follow these steps:

1. **Access the Chatbot Wiki**
   - Navigate to the Chatbot Wiki.
   - Click on Point 4 in the table of contents related to the API section. [Integration of FastAPI for Enhanced Chatbot Functionality](#integration-of-fastapi-for-enhanced-chatbot-functionality)
   - Scroll down to Step 6 to find instructions on using the API. [Using the API](#6-using-the-api)
   - Copy the Uvicorn Server command provided in this section.

2. **Open the Chatbot Project in VS Code**
   - Launch VS Code.
   - Open the project folder by navigating to: `7-teens DSA3101 2410 Project`.
   - Inside the project, go to the Chatbot folder and select the file `chatbot_api.py`.

3. **Run the Uvicorn Server**
   - Open a new terminal in VS Code.
   - Paste the Uvicorn Server command from the wiki into the terminal.
   - Press Enter to execute the command.

4. **Wait for Application Startup**
   - Allow the terminal to run until you see a message indicating the application has started successfully. Your API chatbot is now running.

5. **Access API Documentation**
   - Go back to the Chatbot Wiki.
   - Scroll down to Step 2 to find the link for accessing the API Documentation via Swagger UI.
   - Copy this link.

6. **Open Swagger UI**
   - Open a new tab in your web browser.
   - Paste the Swagger UI link and hit Enter.
   - You will see endpoints listed for "Chat," "Feedback," and "Metrics."

7. **Interact with the Chat Endpoint**
   - Click on the "chat" endpoint.
   - Click the "Try it out" button.
   - In the "user_input" field, type your question for the chatbot.
   - Click Execute.
   - Scroll down to view the chatbot's response in the Responses section.

8. **Provide Feedback**
   - Click on the "feedback" endpoint.
   - Click the "Try it out" button.
   - In the "rating" field, input your feedback score (1 to 5).
   - Click Execute.
   - View the average response time, average feedback score, and total feedback count.

9. **Submit Feedback Again**
   - Repeat the feedback step if desired to give additional ratings.
   - A thank-you message will confirm your feedback submission.

10. **Check Metrics**
    - Click on the "metrics" endpoint.
    - Click the "Try it out" button (no input is needed).
    - Click Execute to view metrics, including average response time, feedback score, and total feedback count.

11. **Shutdown the Chatbot**
    - To finish, return to the VS Code terminal.
    - Press Ctrl + C to stop the Uvicorn server.

Following these steps allows you to interact with the chatbot through both Non-API and API methods, providing valuable feedback and observing performance metrics.

---

<a name="leveraging-large-language-models-for-personalized-customer-support"></a>
# Leveraging Large Language Models (LLMs) for Personalized Customer Support: Implementation and Evaluation of an AI Chatbot

Large Language Models (LLMs) have significant potential for enhancing personalized customer support and engagement, particularly when implemented as AI chatbots. Evaluating the effectiveness of these chatbots involves assessing their impact on customer satisfaction and support efficiency.

The following breakdown explains how the chatbot implementation addresses these goals in detail:

### **1. Implementing an AI Chatbot Using an LLM**

The implementation uses **DialoGPT**, a transformer-based LLM fine-tuned for dialogue generation, making it ideal for handling customer queries and providing product recommendations. The chatbot combines LLM capabilities with context management and data-driven responses to deliver a personalized experience.

- **LLM Integration:**
  - The `chat_with_dialoGPT` function leverages **DialoGPT** to process user inputs and generate responses that mimic natural conversation. By keeping track of `chat_history_ids`, the function maintains continuity in dialogue, allowing the chatbot to build on previous interactions and deliver responses that feel cohesive and engaging.
  - **DialoGPT**’s autoregressive generation approach enables the chatbot to predict the next word in a sequence based on past conversation history, creating contextually relevant and human-like responses. This feature enhances user engagement and contributes to a more seamless experience.

- **Context Management:**
  - The chatbot utilizes a `context` dictionary to store critical information, such as the last discussed product, last intent (price or rating), and last customer ID. By retaining this context, the chatbot can seamlessly address follow-up queries without requiring the user to repeat details, creating a more intuitive user experience.
  - The context management also allows the bot to switch between different types of queries for the same product or customer, demonstrating its capability to handle complex interactions where multiple details need to be tracked.

- **Handling Customer Queries:**
  - **Customer Information Query:** The `get_customer_info(customer_id)` function retrieves customer data from the loaded dataset, including last login details and checkout history. By accessing and presenting relevant information, the chatbot offers a personalized response based on customer history, improving the user’s experience.
  - **Order Status Query:** The chatbot processes order-related queries using the `get_order_status(order_id)` function. By extracting the status, order time, and product associated with a given order ID, it ensures that users receive timely and accurate updates on their orders.

- **Product Recommendations:**
  - The `recommend_products(customer_id)` function generates product recommendations based on a customer’s previous purchases. If a customer has no purchase history, the bot instead suggests popular items, ensuring that it always has something relevant to offer.
  - By analyzing purchase patterns, this recommendation feature can promote items that align with customer preferences, thereby enhancing engagement and potentially driving more sales.

- **Product Information Query (Price/Rating):**
  - Using the `get_product_info(product_name, info_type)` function, the chatbot provides details on product attributes such as price or rating. It can also reference the product from previous queries in the session, demonstrating its ability to handle nuanced and context-aware responses.
  - This function enhances the chatbot’s versatility, allowing it to shift smoothly between different types of information (price, rating) based on user interest, and thereby adding value to the customer support experience.

### **2. Evaluating the Effectiveness of the AI Chatbot**

The chatbot implementation includes several mechanisms to evaluate performance, focusing on two primary metrics: efficiency and customer satisfaction.

- **Efficiency (Response Time):**
  - The chatbot records **response time** for each query using `time.time()` at the beginning and end of each interaction. These response times are stored in the `response_times` list and averaged at the end of the session to measure the chatbot's responsiveness.
  - A low average response time reflects a well-optimized chatbot, capable of handling queries swiftly, which is crucial for high-volume customer support environments.

  - **Tracking Total Queries:** By incrementing the `total_queries` variable after each interaction, the chatbot tracks the number of queries handled per session. This metric allows for insights into usage patterns and system load, aiding in performance analysis under various operational conditions.

- **Customer Satisfaction (Feedback Collection):**
  - The `request_feedback()` function prompts users to rate their interaction on a scale from 1 to 5 at the end of the session. Feedback scores are collected and stored in `feedback_scores`, enabling the chatbot to measure **customer satisfaction** directly.
  - An average feedback score is calculated after each session, providing insights into user sentiment and satisfaction levels. Consistently high scores indicate that the chatbot meets user expectations, while lower scores may indicate areas for improvement.

### **3. Potential of LLMs for Personalized Customer Support**

The implementation demonstrates several benefits of using LLMs like **DialoGPT** for personalized customer support. Here’s a detailed exploration of the potential advantages:

- **Natural, Human-Like Interactions:**
  - The LLM-powered chatbot can engage users in natural, free-flowing conversations. It is capable of handling a broad spectrum of queries, from specific customer support needs to more general inquiries, while maintaining an interactive and friendly tone.
  - This human-like interaction is key to building rapport with users, making the chatbot feel more approachable and capable.

- **Context Awareness:**
  - By storing and referencing past interactions, the chatbot delivers contextually aware responses that make conversations feel continuous and personalized. For example, if a user asks for a product’s rating after a price query, the chatbot can retain product information from the previous query and respond directly.
  - This feature allows the chatbot to adapt to user needs dynamically, contributing to a more seamless and satisfying user experience.

- **Scalability:**
  - The LLM’s architecture enables the chatbot to handle numerous concurrent queries, making it highly scalable for customer support teams. Unlike human agents, the chatbot can provide immediate responses to an unlimited number of users, enhancing efficiency and reducing wait times.
  - This scalability is especially beneficial for businesses experiencing high volumes of customer interactions, as it ensures that every customer query is addressed promptly.

- **Product and Service Recommendations:**
  - By analyzing past customer interactions and purchase history, the chatbot can offer targeted recommendations that align with individual preferences. This not only enriches the user experience but can also drive higher sales by promoting relevant products.
  - Personalized recommendations are increasingly important in customer support, as they contribute to the user’s sense of being understood and valued by the brand.

### **4. Summary of Chatbot Capabilities and Effectiveness**

- **Personalized Customer Support and Engagement:**
  - The chatbot tailors its responses based on user history, providing relevant product recommendations and efficiently handling product inquiries. This personalized approach creates a sense of individualized service, enhancing the user’s overall experience.

- **AI Chatbot for Customer Queries:**
  - Leveraging LLM capabilities, the chatbot is equipped to manage a variety of customer queries, including inquiries about products, order status, and general support. It ensures conversational consistency and engages users effectively, even in follow-up interactions.

- **Evaluation of Effectiveness:**
  - By tracking metrics like average response time and feedback scores, the chatbot provides a quantifiable measure of support efficiency and customer satisfaction. These insights can guide ongoing improvements, ensuring that the chatbot remains responsive and relevant to user needs.

This detailed chatbot implementation showcases how LLMs can be effectively leveraged for personalized customer support, with built-in mechanisms to evaluate their performance in real-world scenarios. By enhancing both the personalization and efficiency of customer support, LLM-powered chatbots represent a valuable asset for businesses seeking to improve user engagement and satisfaction.

---

<a name="potential-benefits-for-e-commerce-platform-and-customers"></a>
# Potential Benefits of this Chatbot for the E-commerce Platform and Customers

Implementing a chatbot on an e-commerce platform offers extensive advantages for both the platform and its customers. The integration of a robust, AI-driven chatbot improves customer service, enhances engagement, and provides a seamless, personalized shopping experience, while reducing operational costs for the platform. Below is an in-depth look at these benefits.

### **1. For the E-commerce Platform:**

- **Increased Efficiency in Customer Support:**
  - The chatbot automates responses to common customer queries, such as checking order status, obtaining product details (e.g., price, ratings), and managing account information. By handling these frequently asked questions, the platform significantly reduces the burden on human customer service representatives.
  - This increased efficiency allows the platform to handle a greater volume of customer interactions without adding to staffing costs. As a result, human agents can focus on more complex queries, ensuring better utilization of their skills and time.

- **24/7 Availability and Global Reach:**
  - Unlike human agents, the chatbot operates around the clock, providing continuous support to customers regardless of time zone or location. This 24/7 availability enables customers to get assistance whenever they need it, improving their experience and encouraging engagement.
  - For global e-commerce platforms, this uninterrupted service is crucial in catering to customers from different time zones, ensuring they can resolve queries and complete transactions at any hour.

- **Cost Reduction and Scalability:**
  - By automating a significant portion of customer service, the platform reduces the need for a large team of customer support agents, which lowers costs associated with salaries, training, and facilities.
  - The scalable nature of a chatbot means it can handle spikes in traffic (such as during sales events or holidays) without additional resources, allowing the platform to expand its customer service capabilities effortlessly as demand grows.

- **Better Data Collection and Analytics:**
  - The chatbot logs customer interactions, providing the platform with valuable insights into common issues, frequently asked questions, and popular products. This data helps identify trends in customer behavior and preferences, allowing the platform to make data-driven decisions.
  - Through analytics, the platform can enhance product offerings, improve customer service protocols, and optimize marketing strategies based on real customer interactions. The data can also be used to refine chatbot responses over time, making it more effective and relevant.

- **Faster Response Times and Reduced Cart Abandonment:**
  - Chatbots can respond instantly to customer inquiries, delivering a smoother and more responsive customer experience. Quick responses reduce the likelihood of customers abandoning their shopping carts due to frustration or lack of information.
  - By promptly addressing questions regarding product availability, shipping costs, or discounts, the chatbot encourages customers to complete their purchases, which directly impacts the platform’s sales and conversion rates.

- **Enhanced Product Discovery and Cross-Selling Opportunities:**
  - The chatbot can be programmed to provide personalized product recommendations based on the customer’s purchase history and browsing behavior, promoting cross-selling and upselling opportunities.
  - For example, if a customer purchases a smartphone, the chatbot can suggest complementary products like phone cases or chargers. This not only increases the average order value but also enhances customer satisfaction by anticipating their needs.

- **Real-Time Monitoring and Metrics for Continuous Improvement:**
  - With endpoints for metrics collection (e.g., average response time, feedback scores), the platform can monitor the chatbot’s performance in real-time. These insights allow for ongoing optimization, helping the platform improve response speed, accuracy, and relevance.
  - By continuously refining the chatbot based on feedback, the platform ensures a high level of service quality and addresses any potential issues proactively, keeping customer satisfaction high.

### **2. For Customers:**

- **Immediate Assistance and Reduced Wait Times:**
  - The chatbot provides instant responses to customer queries, eliminating the frustration of waiting in long queues. This is especially valuable for customers who seek quick answers to simple questions, like tracking an order or asking about product features.
  - Instantaneous support improves customer satisfaction and creates a positive impression of the brand, as customers feel that the platform values their time.

- **Personalized Experience Through Context Management:**
  - The chatbot uses context management to remember past interactions, such as the last product or order discussed, allowing it to offer tailored responses for follow-up queries.
  - This context-awareness feature enables the chatbot to provide continuity in the conversation, making the customer feel valued and understood. For instance, if a customer previously asked about a product’s price, they can later inquire about its rating without re-identifying the item.

- **Informed Decision-Making and Reduced Friction in the Buying Process:**
  - With access to detailed product information (e.g., price, ratings, availability), customers can make informed purchasing decisions quickly and easily. This reduces friction in the buying process, as customers are less likely to abandon their cart due to a lack of information.
  - The chatbot also enables customers to compare products based on real-time data, enhancing their shopping experience and increasing the likelihood of a successful purchase.

- **Reduced Effort for Repeated Queries:**
  - Many customers have recurring needs, such as tracking the same order multiple times. The chatbot’s ability to store context (e.g., last customer ID, last product queried) saves customers from re-entering information, simplifying interactions and saving time.
  - This efficiency makes the chatbot more user-friendly and reduces the repetitive steps that often frustrate customers, contributing to a smoother experience.

- **Support for Multilingual Interactions:**
  - For a platform serving an international audience, the chatbot can be configured to support multiple languages, enhancing accessibility for non-English-speaking customers.
  - Multilingual support allows customers to interact with the platform in their preferred language, which improves understanding, comfort, and overall satisfaction.

- **Privacy and Security in Conversations:**
  - The chatbot can be programmed to handle sensitive customer information securely, reassuring customers about data privacy. Through secure communication protocols, the chatbot can ensure that personal information like order details and payment status remains confidential.
  - This focus on privacy and security builds trust between the platform and its users, as customers are more likely to engage with the chatbot knowing that their information is protected.

- **Guided Assistance and Troubleshooting:**
  - In addition to answering questions, the chatbot can guide customers through processes such as account setup, payment issues, and return requests. It can offer step-by-step assistance, making it easier for customers to resolve their concerns without needing human support.
  - This feature is particularly useful for customers who may be less tech-savvy, as it allows them to navigate the platform confidently and complete tasks independently.

### **Summary of Benefits**

The integration of a chatbot on an e-commerce platform brings significant advantages to both the platform and its customers. For the platform, it enhances customer support efficiency, provides valuable data for decision-making, reduces operational costs, and facilitates scalability. For customers, the chatbot offers immediate, personalized assistance, simplifies the shopping experience, and enhances access to information, all of which contribute to a more enjoyable and seamless experience.

By leveraging AI-driven technology, the chatbot provides a powerful tool that not only addresses current needs but also has the potential to adapt to future developments in customer preferences and platform capabilities. This mutually beneficial arrangement strengthens the platform’s relationship with its customers, ultimately driving long-term loyalty and growth.

In conclusion, an AI-driven chatbot is a valuable asset to an e-commerce platform, transforming customer interactions by delivering fast, personalized, and reliable service. With its ability to support a diverse range of queries, retain context, and provide insights, the chatbot offers an innovative and scalable solution for modern customer service.

---

<a name="challenges-encountered-during-development"></a>
# Challenges Encountered During Development and How They Were Addressed

The development of this chatbot presented various challenges, from handling the complexities of natural language understanding to efficiently managing multiple datasets in real time. Each challenge required thoughtful reflection and a strategic approach to ensure the chatbot was effective, responsive, and scalable. The following sections provide a comprehensive discussion of these challenges, how they were overcome, the insights gained, and the collaborative approach taken by the team.

### **1. Managing Natural Language Understanding and Intent Detection**

- **Challenge**: One of the most fundamental challenges in building a chatbot is accurately interpreting user intent, especially when users phrase their questions in diverse ways. For example, a user could ask about product pricing with questions like "How much is this?" or "What’s the price?" Each variation in language increases the difficulty of intent detection, particularly in a rule-based system where inputs can’t always be anticipated.

- **Solution**: We adopted a **rule-based approach using regular expressions (regex)** to identify specific patterns that indicate intent, such as "price of" or "order status." By prioritizing keywords and identifying patterns associated with particular intents, we made the chatbot more flexible in interpreting user input. This approach was complemented by a **context dictionary** to allow the chatbot to handle follow-up queries naturally by retaining context from prior exchanges.

- **Team Approach and Reflection**: The team iteratively refined the regex patterns, conducting tests with diverse input samples to identify any gaps in intent detection. We also discussed the possibility of integrating a natural language understanding (NLU) model for more complex language parsing. Through this challenge, we learned that even simple rule-based systems could be significantly enhanced with thoughtful pattern design and context management.

- **Insights Gained**: Our experience highlighted that while regex is effective for specific intent patterns, the approach is limited by its reliance on predetermined patterns. This insight pushed the team to explore other NLP techniques, such as machine learning-based NLU models, which we plan to integrate in future versions for greater flexibility and scalability.

### **2. Ensuring Context Awareness for Follow-up Queries**

- **Challenge**: A natural conversational flow requires the chatbot to handle follow-up questions without needing users to restate information. For instance, after asking about a product's rating, users might immediately inquire about its price without re-specifying the product. Ensuring that the chatbot could remember and reference prior queries was essential to providing a seamless experience.

- **Solution**: To address this challenge, we developed a **context management system** that stores key information from each interaction. A dictionary-based structure allowed us to retain relevant details, such as the last product or customer ID discussed, which the chatbot could retrieve when answering follow-up queries. This design made the chatbot feel more conversational and capable of handling complex interactions.

- **Team Approach and Reflection**: The team engaged in brainstorming sessions to decide on the best structure for context storage, weighing the benefits of a lightweight dictionary approach versus more complex data structures. Our final design choice balanced simplicity and functionality, allowing for efficient storage and retrieval of context without adding unnecessary complexity.

- **Insights Gained**: Implementing context management underscored the importance of memory in conversational AI. This experience reinforced our understanding of how context awareness contributes to user satisfaction and chatbot effectiveness, setting a foundation for future improvements such as session-based memory or user-specific profiles for even richer conversations.

### **3. Handling Large and Structured Datasets**

- **Challenge**: The chatbot required access to large datasets containing customer, order, and product information. Ensuring quick data retrieval without sacrificing performance posed a challenge, as each query involved filtering and accessing specific details from potentially extensive data sources.

- **Solution**: We utilized **Pandas DataFrames** to manage and query data efficiently. By loading customer, order, and product datasets into separate DataFrames and setting indices on key fields (like `customer_id` and `order_id`), we optimized lookup times. This setup allowed the chatbot to handle data-intensive queries in real-time, ensuring a smooth experience for users.

- **Team Approach and Reflection**: Recognizing that data management would be central to chatbot performance, the team dedicated considerable effort to testing different data-loading strategies. We also discussed potential future optimizations, such as migrating to a relational database if data volume increases. Through collaborative testing, we confirmed that DataFrames offered a good balance of speed and ease of use for our current needs.

- **Insights Gained**: This challenge reinforced the importance of efficient data handling in AI applications. We learned that the choice of data structure and indexing strategy can significantly impact performance, and that preemptive planning for scalability is essential. As a result, we’re now better prepared to manage data complexity in future projects.

### **4. Generating Conversational Responses with DialoGPT**

- **Challenge**: While DialoGPT excels at generating conversational text, managing the flow of conversation over multiple exchanges was challenging. Specifically, we needed to ensure that responses remained relevant to the user’s prior queries and did not devolve into repetitive or off-topic text, which can disrupt the user experience.

- **Solution**: To manage conversation flow, we used **chat history tracking (chat_history_ids)** to keep a record of all previous exchanges within a session. By passing this history back into the model, we ensured that responses were generated with an awareness of past interactions. Additionally, we carefully tuned parameters like **`top_p`** and **`top_k`** to strike a balance between coherence and variability, which prevented repetitive responses and enhanced conversational engagement.

- **Team Approach and Reflection**: The team spent time experimenting with different parameter settings to find the optimal balance. This process involved trial and error, where we evaluated different configurations and discussed the trade-offs between creativity and relevance. By continuously refining our approach, we were able to maximize the model’s conversational capabilities.

- **Insights Gained**: This challenge underscored the importance of tuning hyperparameters in dialogue models. We learned that even small adjustments to parameters like `top_p` and `top_k` could have a significant impact on the chatbot's ability to produce natural, engaging responses. The experience taught us that understanding and controlling model behavior is essential for achieving conversational quality.

### **5. Handling User Input Variability**

- **Challenge**: Users often phrase their queries differently, even when asking about the same topic. This variability complicates the process of identifying intent, as the chatbot must be able to interpret a broad range of inputs, including informal language, abbreviations, and synonyms.

- **Solution**: To address this, we implemented **keyword-based parsing** and **case-insensitive searches** to broaden the chatbot’s language comprehension. Additionally, we applied **punctuation stripping** and **string normalization** techniques to clean and standardize user input, making it easier for the chatbot to identify core intent without being distracted by irrelevant formatting.

- **Team Approach and Reflection**: Our approach involved brainstorming potential phrasings for common queries and ensuring that the parsing logic could handle these variations. Team members contributed examples of different ways users might phrase questions, which we used to guide our design decisions. This collaborative process helped us build a more robust parsing mechanism.

- **Insights Gained**: We discovered that keyword-based parsing, while effective, has limitations. For future projects, we are considering integrating more sophisticated NLP techniques, such as synonym recognition and phrase embeddings, to improve the chatbot’s adaptability to varied language use.

### **6. Ensuring Scalability and Adaptability**

- **Challenge**: As the platform grows, the chatbot will need to handle a larger volume of data and potentially more complex queries. This necessitates a scalable architecture capable of adapting to new data and handling increasing traffic without degrading performance.

- **Solution**: To future-proof the chatbot, we designed it to be easily scalable by relying on **Pandas DataFrames** for data storage, allowing for dynamic updates. This setup allows the bot to handle new data without requiring code changes. Additionally, the use of a pre-trained LLM (DialoGPT) offers flexibility for future enhancements, as the model can be fine-tuned or replaced with newer models as needed.

- **Team Approach and Reflection**: Scalability considerations were central to our design discussions. We explored options such as moving to a relational database or integrating a more modular API structure as the platform grows. This proactive approach allowed us to anticipate future needs and build a foundation for sustained growth.

- **Insights Gained**: This challenge highlighted the importance of planning for scalability from the start. Our experience taught us that building with growth in mind not only prevents future bottlenecks but also enhances system robustness. We’re now better equipped to design adaptable solutions that can evolve alongside platform demands.

---

### **Conclusion**

Developing this chatbot involved overcoming a variety of technical challenges, each of which required a thoughtful and collaborative approach. Through this project, the team gained in-depth insights into the intricacies of natural language processing, data management, and conversational AI. By thoughtfully reflecting on the challenges and iteratively refining our approach, we were able to build a chatbot capable of delivering accurate, responsive, and personalized customer support. This experience has provided us with a stronger foundation in chatbot development, preparing us for even more advanced projects in the future.

---

<a name="industry-analysis-and-competitor-landscape"></a>
# Industry Analysis and Competitor Landscape

Understanding the industry and competitive landscape is crucial for positioning a chatbot solution effectively within the e-commerce sector. This analysis provides a comprehensive overview of the current trends, key players, and a detailed comparison of how various competitors meet customer needs. By examining the unique value propositions offered by different chatbot providers, we can identify areas of differentiation and potential opportunities for innovation.

---

### **1. Industry Analysis**

The e-commerce chatbot market has grown significantly in recent years, driven by increasing consumer demand for instant support, seamless shopping experiences, and personalized recommendations. Key trends shaping the industry include:

- **Growing Demand for 24/7 Customer Support**: As customers increasingly expect around-the-clock assistance, e-commerce platforms are turning to AI chatbots to offer instant support. Chatbots reduce wait times, enhance customer satisfaction, and minimize the need for human agents.

- **Personalization and Data-Driven Insights**: Today’s consumers expect interactions tailored to their specific preferences and purchasing behaviors. Chatbots that leverage data from user history, purchase patterns, and demographic insights are better positioned to deliver customized experiences, making personalization a key industry focus.

- **Shift Toward Multichannel Support**: Customers interact with brands across multiple channels, including websites, mobile apps, and social media. Chatbots that can provide seamless support across these platforms stand out, especially those with integrated conversational flows across different interfaces.

- **Integration with Advanced Technologies**: The rise of large language models (LLMs), such as GPT-3 and DialoGPT, has transformed the capabilities of chatbots. Chatbots powered by LLMs can offer more human-like interactions, understand complex language, and handle diverse queries more effectively than previous rule-based systems.

---

### **2. Competitor Landscape and Comprehensive List of Competitors**

The competitive landscape in e-commerce chatbots features a mix of well-established platforms and innovative startups. Key players include:

- **Zendesk Answer Bot**: Known for its robust customer support capabilities, Zendesk’s Answer Bot uses AI to help resolve common customer queries and integrate with live agents for more complex issues. Zendesk is widely adopted for its easy integration with existing CRM systems, making it popular among larger e-commerce brands.

- **Drift**: Primarily focused on conversational marketing, Drift’s chatbot solution engages users in real-time, providing tailored product suggestions and generating leads. Drift differentiates itself with strong marketing automation features, making it an attractive option for businesses focused on lead generation.

- **Intercom**: Intercom’s chatbot solution combines customer support, marketing, and sales into a single platform. With strong integrations and customizable messaging flows, Intercom is widely used for its ability to handle complex customer interactions and offer data-driven insights.

- **Freshdesk**: Freshdesk’s chatbot, Freddy AI, is designed for omnichannel support across websites, apps, and social media. It includes a customizable knowledge base and sentiment analysis features, making it suitable for brands seeking a comprehensive customer service solution.

- **ManyChat**: A chatbot solution that integrates primarily with social media platforms like Facebook Messenger, ManyChat is geared toward businesses that want to leverage social media engagement. It’s especially popular for direct-to-consumer brands that prioritize social media as a sales channel.

- **HubSpot Chatbot**: HubSpot’s chatbot integrates with its larger CRM suite, allowing for seamless lead tracking and customer engagement. HubSpot’s strength lies in its robust analytics capabilities, making it ideal for companies seeking data-driven insights into customer behavior.

- **Conversica**: Conversica specializes in AI-powered sales and marketing automation. It focuses on lead qualification and follow-up, making it an effective tool for B2B companies seeking to automate sales processes.

---

### **3. Detailed Comparisons and Value Propositions**

To highlight the unique value propositions of each competitor, the following comparison breaks down key features across criteria such as integration, customization, personalization, and cost-effectiveness:

| **Competitor**       | **Key Features**                                                                                           | **Value Proposition**                                                                                          |
|----------------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| **Zendesk Answer Bot** | Seamless integration with CRM, ticketing system, escalates to agents for complex issues                  | Robust support for customer service teams, popular among large e-commerce brands                              |
| **Drift**            | Conversational marketing, real-time engagement, lead generation tools                                      | Effective for customer engagement and lead conversion in marketing-focused e-commerce businesses               |
| **Intercom**         | Combines support, marketing, and sales functions, data-driven insights, multi-channel support               | Versatile platform with comprehensive features across support, sales, and marketing                           |
| **Freshdesk (Freddy AI)** | Omnichannel support, sentiment analysis, customizable knowledge base                                | Suitable for companies seeking a full customer service suite with cross-channel capabilities                   |
| **ManyChat**         | Integrates with social media (Facebook Messenger, Instagram), customer engagement                           | Strong focus on social media engagement, ideal for brands prioritizing social sales channels                  |
| **HubSpot Chatbot**  | Integrated with CRM suite, robust analytics, lead tracking                                                 | Perfect for businesses seeking deep analytics and customer insights for engagement and lead generation        |
| **Conversica**       | AI-driven sales and marketing automation, lead qualification                                               | Focused on B2B sales automation, supporting large-scale lead generation and qualification                     |

---

### **4. Insights Gained from Industry and Competitor Analysis**

Through this analysis, several key insights emerged:

- **The Importance of Integration**: Competitors that offer seamless integration with CRM and other enterprise tools provide significant value to e-commerce platforms by enabling efficient data sharing and comprehensive customer support. Integration flexibility is a top priority for platforms looking to scale their support.

- **Personalization as a Competitive Edge**: Chatbots that leverage data for personalization, such as Drift and Intercom, stand out in terms of customer engagement and satisfaction. Personalization features allow brands to provide more meaningful interactions, a critical factor in maintaining customer loyalty.

- **Specialization vs. Versatility**: While some chatbots (e.g., Conversica, Drift) focus on niche use cases like sales automation, others (e.g., Intercom, Freshdesk) offer a more versatile approach that supports sales, marketing, and support. The choice between specialization and versatility depends on the platform’s specific needs and customer engagement strategy.

- **Value of AI and Sentiment Analysis**: Advanced chatbots, such as Freshdesk’s Freddy AI, incorporate sentiment analysis to better understand and respond to customer emotions. This feature has become increasingly valuable in e-commerce, where understanding customer sentiment can lead to more positive outcomes in customer service interactions.

---

### **5. Differentiating Our Chatbot Solution**

Based on the insights from the competitive landscape, our chatbot solution focuses on several differentiators to stand out in the industry:

- **Comprehensive Context Management**: Unlike many competitors that rely solely on keywords or rule-based responses, our chatbot uses a sophisticated context management system to retain and refer back to information from previous interactions, providing a more cohesive and personalized user experience.

- **Real-Time Personalization**: Leveraging LLMs like DialoGPT, our chatbot can offer real-time personalization in responses, remembering prior queries and making relevant recommendations, which helps drive higher engagement and conversion rates.

- **Scalability with Asynchronous Processing**: By integrating with FastAPI and supporting asynchronous processing, our chatbot is highly scalable and can handle multiple concurrent conversations, making it suitable for high-traffic e-commerce platforms.

- **In-depth Data Analytics for Continuous Improvement**: With feedback collection and performance metrics (response time, average feedback score), our chatbot solution enables ongoing refinement based on real user interactions, ensuring the platform can evolve and meet changing customer expectations.

In conclusion, our chatbot solution addresses key customer support needs with a balanced focus on personalization, scalability, and data-driven insights. By building on the strengths identified in the competitor landscape and introducing unique features like advanced context management, we aim to deliver a superior and differentiated chatbot experience within the e-commerce industry.

---

<a name="advanced-modeling-techniques"></a>
# Advanced Modeling Techniques

In building a robust AI chatbot, selecting the right modeling techniques is essential to ensure high-quality interactions and scalability. In this chatbot, **DialoGPT** (a transformer model) was selected for its advanced natural language generation capabilities. Here, we compare transformer-based models like DialoGPT with other approaches, including Rasa, Microsoft Bot Framework, rule-based systems, and retrieval-based models, to highlight the advantages and trade-offs.

---

### **1. Transformer-Based Models: DialoGPT**

**DialoGPT**, a transformer-based model, is a fine-tuned version of GPT-2 designed for dialogue, making it ideal for customer support and product recommendations in e-commerce.

- **Key Strengths**:
  - **Contextual Awareness**: The transformer architecture can retain conversation history across multiple exchanges, enabling the chatbot to handle complex, multi-turn dialogues.
  - **High Flexibility and Natural Responses**: Transformers generate varied, human-like responses, leading to a more engaging user experience.
  - **Adaptability**: Transformer models can generalize across a wide range of topics, making them versatile for expanding the chatbot’s functions.

**Limitations**:
  - **Resource Intensive**: Transformers require significant computational power, especially in real-time applications.
  - **Training Data**: Transformers benefit from large datasets for fine-tuning, which can be a challenge if domain-specific data is limited.

**Use Case Suitability**:
  - Best suited for high-context, conversational AI where varied, nuanced interactions are critical, such as personalized recommendations and handling complex queries.

---

### **2. Rasa: An Open-Source NLP Framework**

**Rasa** is an open-source chatbot framework that combines machine learning and rule-based approaches, enabling extensive customizability for handling complex workflows.

- **Key Strengths**:
  - **Customizability and Modular Design**: Rasa allows developers to define custom actions and dialogue management rules, making it highly adaptable to specific business needs.
  - **Integrated NLU and Dialogue Management**: Rasa includes its own NLU pipeline and dialogue management, enabling precise intent detection and entity recognition.
  - **Scalability with Hybrid Techniques**: Rasa can incorporate both machine learning and rule-based approaches, allowing a mix of response generation based on predefined actions and dynamic responses.

**Limitations**:
  - **Context Limitations**: While Rasa manages context through dialogue management policies, it lacks the deep contextual awareness of transformer models.
  - **Complexity**: Setting up and configuring a Rasa chatbot can be complex, especially for non-technical users.

**Use Case Suitability**:
  - Ideal for structured customer support tasks, FAQ handling, and scenarios requiring custom workflows. May fall short for highly conversational and context-aware tasks without additional development.

---

### **3. Microsoft Bot Framework**

**Microsoft Bot Framework** is a powerful, enterprise-grade platform for building, deploying, and managing chatbots across various channels, such as Microsoft Teams, Slack, and Facebook Messenger.

- **Key Strengths**:
  - **Multi-Channel Deployment**: The framework supports deployment across multiple channels, providing flexibility in how users interact with the chatbot.
  - **Integrated Language Understanding**: Microsoft’s Language Understanding (LUIS) or Azure Cognitive Services can be integrated for NLU, offering robust intent detection and entity extraction.
  - **Comprehensive Bot Lifecycle Management**: The framework includes tools for bot lifecycle management, such as Bot Framework Composer for designing dialogues, testing, and debugging.

**Limitations**:
  - **Dependency on Microsoft Services**: Some of the advanced features, like LUIS, require Azure services, which may incur costs.
  - **Customizability Constraints**: While it provides a robust set of tools, deep customization might be more restrictive compared to open-source frameworks like Rasa.

**Use Case Suitability**:
  - Best suited for enterprise applications that require multi-channel deployment and integration with other Microsoft services, such as CRM or ERP systems. It provides a reliable solution for complex customer support tasks that need to scale across different platforms.

---

### **4. Rule-Based Models**

Rule-based chatbots rely on predefined rules and keywords to detect intent and generate responses. They are simple to set up but lack flexibility.

- **Key Strengths**:
  - **Simplicity**: Easy to implement and maintain, especially for basic customer service tasks.
  - **Consistency**: Rule-based systems produce predictable responses, useful for straightforward queries with clear, set answers.

**Limitations**:
  - **Limited Adaptability**: These models struggle with variations in phrasing and cannot handle complex or ambiguous queries.
  - **No Contextual Memory**: Rule-based systems lack the ability to maintain context, making multi-turn interactions challenging.

**Use Case Suitability**:
  - Effective for FAQ bots and simple, structured customer service tasks. However, they are insufficient for tasks requiring dynamic responses or conversational continuity.

---

### **5. Retrieval-Based Models**

Retrieval-based models select the most relevant response from a predefined set of responses based on similarity measures (e.g., cosine similarity, keyword matching).

- **Key Strengths**:
  - **Efficient for FAQs**: Ideal for tasks with a clear set of responses, such as providing product information or order status.
  - **Resource-Friendly**: Retrieval-based models require fewer resources than generative models.

**Limitations**:
  - **Limited Conversational Flow**: These models cannot generate new responses, limiting their usefulness in dynamic conversations.
  - **Scalability Issues**: As the number of responses increases, managing and updating the response set becomes challenging.

**Use Case Suitability**:
  - Best suited for static tasks where responses are well-defined, such as providing support for common questions. They are less effective for open-ended or complex interactions.

---

### **6. Comparison of Chatbot Models: DialoGPT vs. Rasa vs. Microsoft Bot Framework vs. Others**

| **Model**                  | **Context Awareness** | **Response Flexibility** | **Customization**         | **Scalability**          | **Best Use Cases**                                  |
|----------------------------|-----------------------|--------------------------|---------------------------|---------------------------|----------------------------------------------------|
| **Transformer (DialoGPT)** | High                 | High                     | Moderate                  | High                      | Conversational, personalized e-commerce support    |
| **Rasa**                   | Moderate             | Moderate                 | High (custom actions)     | High                      | Customizable workflows, structured support         |
| **Microsoft Bot Framework**| Moderate to High     | Moderate                 | Moderate to High          | High                      | Multi-channel enterprise support                   |
| **Rule-Based**             | Low                  | Low                      | High                      | Moderate                  | Simple FAQs, straightforward service tasks         |
| **Retrieval-Based**        | Low to Moderate      | Low to Moderate          | Low                       | Moderate                  | Static FAQs, predefined queries                    |

---

### **7. Insights from Model Comparison**

From the comparison, we derive several insights for building an effective e-commerce chatbot:

- **Transformer Models for Conversational AI**: Transformers like DialoGPT provide a high level of conversational continuity and natural language generation, making them ideal for user engagement and contextual understanding.
  
- **Rasa for Customizable Workflows**: Rasa’s hybrid approach is beneficial when a custom workflow or business logic is required. It can be tailored to specific needs with a mix of machine learning and rule-based responses.

- **Microsoft Bot Framework for Multi-Channel Support**: Microsoft Bot Framework offers robust support for deploying chatbots across multiple platforms, making it an attractive choice for large enterprises seeking to engage users across different channels.

- **Hybrid Approaches**: For e-commerce applications, a hybrid approach combining transformers with frameworks like Rasa or Microsoft Bot Framework can enhance flexibility and scalability, enabling tailored workflows and conversational depth.

- **Cost and Resource Considerations**: Transformers are resource-intensive but excel in conversational contexts, whereas Rasa and Microsoft Bot Framework provide adaptable solutions with varying resource requirements. Choosing the right model depends on the business's computational resources, scalability needs, and customization demands.

---

### **8. Summary of Modeling Choices for E-commerce Chatbots**

Each framework and model provides unique advantages tailored to different chatbot needs in e-commerce. After careful comparison, we ultimately selected **DialoGPT** (a transformer-based model) for the following reasons:

- **Superior Contextual Understanding**: Transformer models like DialoGPT excel at retaining context over multiple conversational turns, making them ideal for customer support. This capability allows the chatbot to manage complex, multi-turn interactions that are common in e-commerce settings, such as handling follow-up questions about orders, products, and personalized recommendations.

- **Natural Language Generation for Enhanced User Engagement**: Unlike rule-based and retrieval-based systems, transformer models generate fluid, human-like responses. This is essential for creating a more engaging and interactive customer experience, especially when responding to varied, open-ended customer inquiries.

- **High Flexibility and Adaptability**: DialoGPT is highly adaptable to new conversational topics and can handle a wide range of customer inquiries without predefined rules for each scenario. This versatility is critical in e-commerce, where customer needs and product offerings are constantly evolving. Transformer models can also be fine-tuned on additional data if more domain-specific customization is required in the future.

- **Scalability for Personalized Recommendations and Dynamic Responses**: The transformer model’s flexibility supports dynamic response generation, which is essential for personalized recommendations based on customer history and preferences. As the platform grows, the transformer model can scale to meet new demands without requiring extensive rule modifications or workflow adjustments.

**In Conclusion**:
The transformer-based model was selected to prioritize **user experience, conversational depth, and adaptability**—all key factors for an e-commerce chatbot that aims to engage customers in meaningful, context-rich interactions. While frameworks like Rasa and Microsoft Bot Framework offer strong support for structured workflows and multi-channel deployment, DialoGPT’s superior natural language generation and context handling ultimately align better with the goals of delivering personalized, conversational customer support. 

---

<a name="user-feedback-and-iteration"></a>
# User Feedback and Iteration

To ensure the chatbot continually improves and meets user needs effectively, a structured feedback collection and iterative improvement process was established:

- **Comprehensive User Feedback Collection**: At the end of each chatbot interaction, users are prompted to rate their experience on a scale from 1 to 5. This feedback is critical for assessing overall satisfaction and identifying specific areas for enhancement. The feedback scores are aggregated and analyzed over time, providing insight into trends in user satisfaction.

- **Significant Iterations and Improvements Based on Feedback**: Regular analysis of feedback data guides iterative improvements to the chatbot. For instance, if feedback indicates confusion with certain queries or unclear responses, adjustments are made to enhance response clarity and intent detection accuracy. 

  - **Enhancing Response Quality**: Based on user feedback, specific responses are refined to be more informative and contextually relevant. For instance, product recommendations are tailored to include more details based on customer purchase history, and responses to order status queries are made clearer.

  - **Improving Intent Detection**: Iterations are also focused on optimizing the intent detection mechanism to handle varied phrasing of queries. This involves refining regular expressions and training the model further if needed, based on common user inputs identified in the feedback.

  - **Expanding Context Management**: Based on feedback on follow-up queries, the chatbot's context-tracking capabilities are expanded, allowing it to handle complex, multi-turn conversations more effectively. This helps in maintaining conversation continuity, which is crucial for a seamless user experience.

**In Summary**:
The user feedback and iterative improvement process is instrumental in refining the chatbot’s performance and user experience. By continually incorporating user insights into the development cycle, the chatbot evolves to meet user expectations more effectively, resulting in a high level of customer satisfaction and engagement.

---

<a name="ethical-considerations-and-impact"></a>
# **Ethical Considerations and Impact**

The deployment of AI-driven chatbots in e-commerce presents numerous ethical and societal challenges and offers significant benefits. A balanced approach to implementing these technologies is essential to protect user rights, promote inclusivity, and create economic value responsibly. Below is an in-depth analysis of the key ethical considerations and the potential social and economic impacts of this chatbot implementation.

### **1. Ethical Considerations**

- **Data Privacy and Security**: 
  - **Challenge**: The chatbot collects and processes sensitive customer information, including purchase history, order details, and product preferences. Mismanagement of this data can lead to privacy violations, security breaches, or misuse of personal data, which may harm the user or the platform's reputation.
  - **Approach**: To address this, the chatbot implementation includes rigorous data encryption, secure storage, and controlled access measures. Only essential data for improving user experience is stored, and users are informed about data handling practices through clear privacy policies. Compliance with international data protection regulations, such as GDPR, is ensured by obtaining explicit user consent for data collection and processing.

- **Transparency in AI Usage**:
  - **Challenge**: It’s critical for users to understand that they are interacting with an AI-powered chatbot rather than a human agent. Misleading users about the chatbot’s nature or capabilities may result in confusion or a loss of trust if the AI fails to meet expectations.
  - **Approach**: Transparency is achieved by clearly indicating at the beginning of interactions that the chatbot is an automated assistant. The chatbot also informs users of its limitations (e.g., it may lack complex decision-making abilities). This transparency fosters trust and sets realistic expectations about the type of assistance the chatbot can provide.

- **Bias in AI Responses**:
  - **Challenge**: AI models like DialoGPT are trained on large datasets, which may include implicit biases or biased language patterns from real-world data. If not carefully monitored, these biases could influence responses in ways that reflect stereotypes or unfair judgments.
  - **Approach**: To mitigate bias, the chatbot undergoes regular audits to identify any biases that may emerge in its responses. Training data is refined to include diverse perspectives, and adjustments are made to the model’s parameters to ensure neutrality and inclusivity. Feedback loops also allow users to report problematic responses, facilitating continuous improvement.

- **Accessibility and Inclusivity**:
  - **Challenge**: Not all users have the same language skills, technical abilities, or physical capabilities. Ensuring that the chatbot is accessible and usable for people with disabilities or language barriers is a significant ethical responsibility.
  - **Approach**: The chatbot is designed to support various input types, provide simple and clear language, and be compatible with assistive technologies like screen readers. By supporting multiple languages or dialects and using a straightforward language style, the chatbot is made accessible to a broad audience, including users with limited digital literacy.

- **Ethical Data Usage and Customer Consent**:
  - **Challenge**: Using customer data to improve chatbot services must be done ethically, with explicit consent and transparency. The data collected should not be used beyond the stated purpose, such as selling it to third parties without user knowledge.
  - **Approach**: All data used to improve the chatbot’s functionality is anonymized and aggregated to prevent identifying individual users. Before data collection, customers are informed of how their data will be used, and they are given the option to opt out if desired. This respects user autonomy and aligns with ethical data usage principles.

### **2. Social and Economic Impact**

- **Enhanced Customer Experience and Accessibility**:
  - **Impact**: By providing 24/7 support, the chatbot ensures that customers can receive assistance at any time, which is particularly valuable for users in different time zones or with busy schedules. This continuous availability boosts user satisfaction and enables more seamless transactions, reducing cart abandonment and promoting customer loyalty.
  - **Long-Term Value**: Over time, this constant accessibility fosters a positive brand image, positioning the e-commerce platform as customer-centric and responsive to user needs. This, in turn, can increase customer retention and drive repeat purchases.

- **Economic Efficiency and Cost Reduction**:
  - **Impact**: Automating routine inquiries and tasks reduces the platform’s dependence on human customer service agents, translating to significant savings in staffing and operational costs. With the chatbot handling common inquiries, human agents can focus on more complex and high-value tasks, optimizing resource allocation.
  - **Long-Term Value**: Cost savings achieved through automation can be reinvested in other areas, such as enhancing product offerings or expanding marketing efforts. This reinvestment can further strengthen the platform’s competitive position and drive growth.

- **Job Displacement Concerns and Workforce Evolution**:
  - **Impact**: While the chatbot improves efficiency, it may lead to a reduction in traditional customer support roles, raising concerns about job displacement. However, this impact can be mitigated by transitioning human agents to roles that leverage uniquely human skills, such as empathy, problem-solving, and complex decision-making.
  - **Approach**: The platform can invest in upskilling and reskilling programs, training customer service agents to work alongside AI or in other areas like customer relationship management and support strategy. This approach not only addresses displacement concerns but also provides employees with opportunities for career growth.

- **Promoting Ethical Consumerism**:
  - **Impact**: The chatbot can serve as a platform for educating consumers on sustainable practices and ethical considerations. For example, it can provide information on the environmental impact of products, sourcing practices, or suggestions for eco-friendly alternatives, empowering customers to make responsible choices.
  - **Long-Term Value**: This focus on ethical consumerism aligns with a growing consumer demand for transparency and accountability, potentially attracting customers who value sustainability and social responsibility.

- **Impact on Small Businesses and Equal Access**:
  - **Impact**: For e-commerce platforms with third-party sellers, chatbots can help level the playing field by providing all vendors, regardless of size, with equal access to customer support resources. This creates a fairer marketplace where smaller businesses can compete with larger entities, improving overall market diversity.
  - **Approach**: The chatbot can ensure consistent support quality for all vendors, enhancing customer engagement across the board and fostering an inclusive marketplace where small businesses thrive.

- **Data-Driven Insights for Continuous Improvement**:
  - **Impact**: Chatbots collect vast amounts of interaction data that can reveal insights into customer preferences, common pain points, and emerging market trends. By analyzing this data, the e-commerce platform can continuously refine its product offerings and user experience.
  - **Long-Term Value**: Data insights help the platform stay aligned with customer expectations and adapt quickly to shifts in consumer behavior. This responsiveness strengthens customer loyalty and positions the platform as a leader in a rapidly evolving market.

**In Summary**:
The deployment of AI-driven chatbots brings both ethical responsibilities and valuable social and economic benefits. By prioritizing data privacy, transparency, inclusivity, and ethical data usage, the platform can foster a positive user experience while adhering to responsible AI practices. The chatbot enhances operational efficiency, promotes sustainable consumerism, and supports small businesses, illustrating the transformative potential of AI in e-commerce. Ultimately, ethical and thoughtful deployment of chatbots aligns business goals with societal values, creating a comprehensive and sustainable value proposition for all stakeholders.

---


<a name="scalability-and-performance-testing"></a>
# **Scalability and Performance Testing**

Ensuring that the chatbot can handle an increasing load as user demand grows is essential for delivering a consistent and reliable user experience. Scalability and performance testing were key aspects of the development process to ensure the chatbot could manage high volumes of requests and maintain optimal performance under various conditions. Below is a detailed exploration of the scalability considerations, testing processes, and solutions implemented to enhance the chatbot's efficiency and capacity.

### **1. Comprehensive Performance Testing**

Performance testing was conducted to evaluate how the chatbot responds under different levels of user activity. This testing involved multiple scenarios, including peak usage times and continuous high-volume interactions, to measure response times, throughput, and resource utilization.

- **Stress Testing**:
  - **Goal**: To determine how the chatbot performs when pushed beyond its normal operating capacity.
  - **Approach**: Stress testing involved gradually increasing the load on the chatbot to identify its breaking point and understand how it behaves when overwhelmed. The test aimed to assess response time under extreme conditions and identify potential failure points.
  - **Results**: The chatbot maintained functionality up to a certain point before experiencing delays in response times. Stress testing revealed memory constraints and CPU usage spikes, allowing the development team to adjust resource allocation and implement throttling to prevent crashes during high-demand periods.

- **Latency Testing**:
  - **Goal**: To measure and optimize the chatbot’s response latency, ensuring quick and efficient interactions.
  - **Approach**: Latency testing was conducted by measuring the time taken for each component in the chatbot's pipeline (intent detection, data retrieval, response generation) to complete its task. Testing focused on optimizing the response time for each component and identifying any bottlenecks.
  - **Results**: The latency testing process highlighted areas in the data retrieval and response generation processes that could be optimized for faster performance. After optimizing these steps, the overall latency was reduced, improving the chatbot’s responsiveness for end-users.

### **2. Detailed Scalability Considerations and Solutions**

Scalability was a central consideration in the chatbot’s design, ensuring that it could support a growing user base without compromising performance. Various techniques and solutions were implemented to ensure the chatbot's scalable architecture.

- **Asynchronous Processing with FastAPI**:
  - **Challenge**: Handling multiple user queries simultaneously without delay.
  - **Solution**: FastAPI’s asynchronous capabilities were leveraged to manage concurrent requests effectively. By making API endpoints asynchronous, the chatbot can process multiple requests simultaneously, allowing it to scale seamlessly as user demand grows. This also prevents blocking, where one slow request could delay others, thereby enhancing response times and supporting a high throughput of requests.

- **Database Optimization**:
  - **Challenge**: Efficiently managing and querying large datasets (e.g., customer, order, and product data).
  - **Solution**: The data storage and querying strategies were optimized to enhance scalability. Indexing critical fields (like `customer_id` and `product_id`), partitioning large tables, and using efficient data structures within **Pandas** helped improve data access speeds. These optimizations ensure that the chatbot can quickly retrieve information even as the dataset grows, maintaining consistent performance for users.

- **Microservices Architecture**:
  - **Challenge**: Ensuring each chatbot function operates independently for greater modularity and scalability.
  - **Solution**: The chatbot was structured with a microservices architecture, where each core function (e.g., intent detection, data retrieval, response generation) operates as an independent module. This approach allows each module to be scaled and optimized individually, facilitating better resource management and efficient load distribution across components. It also simplifies maintenance, as changes to one module don’t affect the entire system, ensuring flexibility in managing chatbot functionalities.

### **3. Insights Gained from Scalability and Performance Testing**

Through rigorous testing and scalability enhancements, several key insights were gained:

- **Proactive Resource Management**: The importance of monitoring real-time metrics was underscored, as it allows for quick adjustments based on usage patterns. Tracking metrics such as response time, memory usage, and traffic spikes enables proactive management and efficient scaling.
  
- **Value of Asynchronous Processing**: By leveraging asynchronous processing, the chatbot can manage a high volume of concurrent requests efficiently. This approach ensures optimal resource utilization and consistent performance.

- **Significance of Database Optimization**: Database optimization techniques proved critical for minimizing response times. Indexing and optimized data structures ensured fast data access, even with large datasets, allowing the chatbot to handle more queries while maintaining performance.

### **In Summary**

The chatbot’s performance and scalability were optimized through comprehensive testing, thoughtful architecture, and strategic enhancements. Asynchronous processing and database optimizations collectively contribute to a scalable and robust system capable of meeting growing user demands. These strategies enable the chatbot to provide reliable, efficient support for a large and active user base, ensuring a positive experience for all customers.

---

<a name="integration-with-other-systems"></a>
# **Integration with Other Systems**

The chatbot was designed with interoperability in mind, allowing it to seamlessly integrate with multiple data sources and technologies. This integration enhances the chatbot’s functionality and enables it to provide comprehensive responses by pulling data from different external systems. Here’s an overview of the integration capabilities and how they are implemented in the code:

### **1. Integration with Data Storage (CSV Files for Customer, Product, and Order Data)**

**In Our Code:**
- The chatbot accesses and retrieves data from multiple **CSV files**—`customers.csv`, `orders.csv`, and `products.csv`—which serve as the primary data sources for customer information, order status, and product details.
- **Pandas** is used to load these datasets into DataFrames, providing efficient querying capabilities. Each dataset is preprocessed to ensure consistency, such as converting IDs to strings, which reduces the chance of mismatches during lookups.

**How It Works in Practice:**
- Each time the chatbot needs to retrieve customer details, order information, or product specifications, it can query the respective DataFrame efficiently. For instance, when a user asks for order status, the chatbot references the `orders_df` DataFrame to look up order details based on the provided `order_id`.
- This approach enables the chatbot to quickly access data, simulating a connection to a live database, but using CSV files for simplicity in the current setup. If needed, this could easily be extended to integrate with a full-fledged database (e.g., MySQL, PostgreSQL) with minimal adjustments.

### **2. Integration with Large Language Model (LLM) via Hugging Face’s Transformers Library**

**In Our Code:**
- The chatbot integrates with the **DialoGPT** model, a large language model from the **Hugging Face Transformers** library, to generate conversational responses. This integration allows the chatbot to handle general user inquiries and engage in free-form conversations that extend beyond structured data responses.
- Using the `transformers` library, the chatbot loads the pre-trained DialoGPT model and tokenizer. Each user input is encoded and processed through the model, generating human-like responses.

**How It Works in Practice:**
- By leveraging Hugging Face’s Transformers library, the chatbot can generate responses that are contextually relevant and conversational. This makes the chatbot adaptable to various user requests and enables it to answer open-ended questions effectively.
- The integration with DialoGPT allows the chatbot to go beyond structured answers (e.g., product prices) and engage users in natural conversations, adding value to the customer experience.

### **3. Interoperability with FastAPI for Web Service Capabilities**

**In Our Code:**
- The chatbot’s functionality is exposed through an **API** built with **FastAPI**, which allows it to handle requests and responses in a web-based environment.
- FastAPI’s asynchronous capabilities enable the chatbot to handle multiple requests at once, supporting scalable interactions. Key endpoints such as `/chat/`, `/feedback/`, and `/metrics/` were developed to enable specific functionalities, making the chatbot accessible to other applications or frontend interfaces.

**How It Works in Practice:**
- By exposing the chatbot’s capabilities through a RESTful API, it becomes interoperable with other systems, such as web applications or mobile apps, that can make HTTP requests to these endpoints. 
- For example, an e-commerce frontend could send user queries to the `/chat/` endpoint to retrieve product information or check order statuses, while feedback could be sent to the `/feedback/` endpoint. This flexibility allows the chatbot to be integrated into various platforms without modifying its core codebase.

### **4. Feedback and Metrics Collection for Integration with Analytics Systems**

**In Our Code:**
- The chatbot includes mechanisms for **collecting user feedback** and **tracking response times**. Feedback is gathered at the end of each chat session, allowing the chatbot to measure customer satisfaction directly. Response times are recorded for each query to assess performance metrics.
- These data points can be used to generate analytics and performance reports, providing insights into user satisfaction and chatbot efficiency over time.

**How It Works in Practice:**
- While feedback and metrics are currently stored in lists within the code, these could easily be extended to integrate with external analytics or monitoring systems (e.g., Google Analytics, Grafana) for real-time insights.
- By integrating performance and feedback data with analytics tools, the chatbot’s effectiveness can be continuously monitored, enabling data-driven improvements and refinements based on user interactions.

---

### **Conclusion**

The chatbot’s integration with multiple systems—including data sources (CSV files), language models (DialoGPT), web services (FastAPI), and feedback mechanisms—demonstrates strong interoperability with various technologies. This setup enables the chatbot to seamlessly interact with external systems, making it a flexible and scalable solution for enhancing customer support on e-commerce platforms. Each integration point can be further expanded, making this chatbot architecture suitable for more complex, real-time environments.

---

<a name="recommendations-for-strategic-enhancements"></a>

# Recommendations for Strategic Enhancements and Implementation Roadmap

To enhance the chatbot’s capabilities, efficiency, and scalability, here are some prioritized recommendations. Each recommendation is accompanied by a clear rationale and an implementation roadmap to guide future improvements.

### 1. Implement a Full-Scale Database for Data Management

- **Priority**: High
- **Rationale**: While the current setup relies on CSV files for data storage, a full-scale database (e.g., **PostgreSQL** or **MySQL**) would improve data handling efficiency, especially as the dataset grows. A dedicated database allows for faster, more reliable queries and provides better scalability options.
- **Implementation Roadmap**:
  - **Step 1**: Set up a cloud-based relational database and migrate the existing CSV data into it.
  - **Step 2**: Update the chatbot code to use SQL queries for retrieving and updating data instead of loading CSV files.
  - **Step 3**: Implement caching mechanisms for commonly requested data to further improve performance.

### 2. Integrate a Logging and Monitoring System

- **Priority**: High
- **Rationale**: Logging and monitoring are essential for tracking the chatbot’s health, performance, and error occurrences. Integrating tools like **Prometheus** for monitoring and **ELK Stack (Elasticsearch, Logstash, Kibana)** for logging will provide real-time insights and facilitate faster troubleshooting.
- **Implementation Roadmap**:
  - **Step 1**: Set up logging using a service like ELK or a lightweight logger in Python (e.g., `logging` library) for basic logs.
  - **Step 2**: Use Prometheus to track metrics like response time, request count, and system resource usage.
  - **Step 3**: Build dashboards in **Grafana** or **Kibana** to visualize the chatbot’s performance and identify areas for optimization.

### 3. Expand NLP Capabilities with Custom Intent Classification

- **Priority**: Medium
- **Rationale**: While regex-based intent detection is effective, it can be enhanced with a machine learning-based intent classifier to handle more nuanced queries. Using models trained on the platform’s specific user interactions can improve the chatbot’s accuracy in intent detection.
- **Implementation Roadmap**:
  - **Step 1**: Collect and label historical user queries to create a dataset for training an intent classifier.
  - **Step 2**: Experiment with NLP libraries such as **spaCy** or **NLTK** to build and evaluate different intent classification models.
  - **Step 3**: Integrate the classifier with the chatbot’s existing structure, allowing it to replace or supplement regex-based detection.

### 4. Optimize User Experience with Real-Time Feedback Processing

- **Priority**: Medium
- **Rationale**: Gathering feedback in real-time during conversations can provide insights into specific responses, rather than waiting until the end of a session. This could improve user satisfaction and allow for quicker adjustments to the chatbot’s responses.
- **Implementation Roadmap**:
  - **Step 1**: Create a prompt after each major response, asking the user if the information was helpful, and log the feedback.
  - **Step 2**: Store feedback in a structured database to analyze which responses need improvement.
  - **Step 3**: Implement a feedback loop where consistently low-rated responses are flagged for revision or rephrasing.

### 5. Enhance Personalization with Machine Learning Recommendations

- **Priority**: Low to Medium
- **Rationale**: Currently, recommendations are based on customer history and popular products. Implementing a machine learning-based recommendation engine, such as collaborative filtering or content-based filtering, could provide more personalized suggestions.
- **Implementation Roadmap**:
  - **Step 1**: Analyze customer behavior data to identify patterns and train a recommendation model.
  - **Step 2**: Integrate the model into the chatbot’s recommendation function, allowing it to generate more targeted product suggestions.
  - **Step 3**: Monitor the impact on user satisfaction and refine the model as needed based on feedback.

### 6. Upgrade Chatbot Infrastructure to Microservices Architecture

- **Priority**: Low
- **Rationale**: While the current architecture works well, transitioning to a microservices-based structure could improve scalability and maintenance. By isolating functionalities (e.g., intent detection, data retrieval) into separate services, each component can be scaled independently.
- **Implementation Roadmap**:
  - **Step 1**: Identify key components of the chatbot that can be separated into microservices (e.g., intent detection, response generation, data retrieval).
  - **Step 2**: Containerize each component using **Docker** and orchestrate them with **Kubernetes** or **Docker Compose**.
  - **Step 3**: Implement API communication between services and monitor performance to ensure minimal latency.

---

<a name="areas-for-further-research-and-enhancements"></a>
# Areas for Further Research and Potential Enhancements

This section identifies key areas for further research and potential improvements that could enhance the current chatbot solution’s capabilities, scalability, and user experience. Each area outlines possible research directions and advanced implementations to future-proof and extend the chatbot's functionality.

### **1. Advanced Natural Language Understanding (NLU)**

- **Area for Research**: As the chatbot's user base grows, the complexity and diversity of queries will increase, necessitating more robust NLU capabilities.
- **Enhancement**: Implement advanced NLU models, such as BERT or fine-tuned versions of GPT-4, to handle complex sentence structures, nuanced intent recognition, and multi-turn conversations. Exploring transformer models designed for specific customer service or retail domains could yield better results.
- **Benefits**: This enhancement would allow the chatbot to better interpret a wider range of user inputs, especially ambiguous or multi-faceted queries, leading to a more accurate and natural conversational experience.

### **2. Real-Time Sentiment Analysis for Adaptive Responses**

- **Area for Research**: Research into real-time sentiment analysis could allow the chatbot to adapt its tone and style based on the user's mood, creating a more empathetic and personalized interaction.
- **Enhancement**: Integrate a sentiment analysis module that assesses the emotional tone of each user input. This could enable the chatbot to respond differently based on the detected sentiment, providing a more customized experience.
- **Benefits**: An adaptive chatbot that adjusts responses according to sentiment could improve user satisfaction, as it would demonstrate empathy and awareness, especially during critical interactions or troubleshooting conversations.

### **3. Multi-Language Support**

- **Area for Research**: Supporting multiple languages could extend the chatbot's reach and inclusivity, especially in markets where English is not the primary language.
- **Enhancement**: Incorporate multi-language capabilities by integrating translation APIs, such as Google Translate or Microsoft Translator, or by training multi-language NLP models like mBERT. This would allow users to interact with the chatbot in their preferred language.
- **Benefits**: Multi-language support could significantly expand the chatbot’s usability across diverse geographic regions, making it accessible to a broader audience and improving user experience for non-English speakers.

### **4. Contextual Memory for Long-Term User Interaction**

- **Area for Research**: Enabling the chatbot to remember details across multiple sessions could foster a more personalized experience for repeat users.
- **Enhancement**: Implement a contextual memory system, possibly through a database or advanced machine learning, to store information about user preferences, past interactions, and frequently asked queries. This memory would be used in subsequent sessions to offer tailored responses.
- **Benefits**: This enhancement would improve continuity in user interactions, making the chatbot feel more like a personalized assistant rather than a static support tool, thus deepening user engagement and loyalty.

### **5. Enhanced Product Recommendation with Collaborative Filtering**

- **Area for Research**: Collaborative filtering techniques could be explored to enhance the chatbot's product recommendation capabilities, especially as user data grows.
- **Enhancement**: Develop a recommendation system using collaborative filtering or hybrid recommendation models. This could combine content-based and collaborative filtering to suggest products based on user preferences, behaviors, and similar users.
- **Benefits**: With advanced recommendation techniques, the chatbot could deliver more relevant and engaging product suggestions, ultimately increasing conversion rates and customer satisfaction.

### **6. Reinforcement Learning for Continuous Chatbot Improvement**

- **Area for Research**: Reinforcement learning (RL) presents an opportunity to train the chatbot dynamically, allowing it to learn from interactions and improve autonomously.
- **Enhancement**: Implement reinforcement learning, where the chatbot can adapt its responses based on feedback and rewards associated with successful interactions. Research could focus on RL algorithms specifically designed for dialogue systems, such as Q-learning or Proximal Policy Optimization (PPO).
- **Benefits**: This approach would enable the chatbot to optimize its responses over time, learning from successful interactions and gradually improving its performance without manual intervention.

### **7. Security and Privacy Enhancements**

- **Area for Research**: As the chatbot interacts with sensitive user data, ensuring privacy and security is crucial, especially with the rise of data privacy regulations like GDPR and CCPA.
- **Enhancement**: Implement advanced data encryption protocols, anonymize sensitive information, and integrate authentication mechanisms for secure access. Researching federated learning could also enable secure, decentralized learning from user interactions without compromising data privacy.
- **Benefits**: Enhanced security features would build trust with users and ensure compliance with data privacy regulations, protecting both the platform and its users from potential data breaches and misuse.

### **8. Improved Analytics for Customer Insights**

- **Area for Research**: Researching methods to extract actionable insights from chatbot interactions could enable the platform to understand user behavior and preferences more deeply.
- **Enhancement**: Integrate advanced analytics tools that analyze conversation patterns, identify common customer issues, and track sentiment trends. Applying NLP-based topic modeling could help uncover common themes and concerns among users.
- **Benefits**: Enhanced analytics would empower the platform to make data-driven decisions, identify improvement areas, and refine the chatbot’s responses to align better with user expectations.

### **Summary and Next Steps**

In conclusion, implementing these research-backed enhancements would enable the chatbot to offer a more engaging, secure, and personalized experience. By exploring advanced NLU, sentiment analysis, multi-language support, contextual memory, collaborative filtering, reinforcement learning, security measures, and customer insights, the chatbot can evolve into a highly sophisticated and valuable asset for the e-commerce platform. Each of these enhancements represents a potential area for deeper research and could significantly contribute to the chatbot’s long-term success and relevance.

---

# References

1. Customer support. (2017, August 15). *Introducing Answer Bot®*. Zendesk. Retrieved from [https://www.zendesk.com/sg/blog/introducing-answer-bot/](https://www.zendesk.com/sg/blog/introducing-answer-bot/)

2. Home. (2021, September 2). *The Best AI Chatbot Softwares & Apps for 2023 | Zendesk Singapore*. Zendesk. Retrieved from [https://www.zendesk.com/sg/service/messaging/chatbot/](https://www.zendesk.com/sg/service/messaging/chatbot/)

3. Drift Platform: Transform Conversations to Long-term Customer Relationship. (2024). *Salesloft.com; Salesloft*. Retrieved from [https://www.salesloft.com/platform/drift](https://www.salesloft.com/platform/drift)

4. 2024 Drift Chatbot Full Review: Features, Pros & Cons, and Pricing. (2024). *Gptbots.ai*. Retrieved from [https://www.gptbots.ai/blog/drift-chatbot](https://www.gptbots.ai/blog/drift-chatbot)

5. Customizable Chatbots, Custom Bots. (n.d.). *Intercom*. Retrieved from [https://www.intercom.com/customizable-bots](https://www.intercom.com/customizable-bots)

6. Fin AI Agent, more than a customer support chatbot. (2024). *Intercom*. Retrieved from [https://www.intercom.com/support-for-customers/ai-agent](https://www.intercom.com/support-for-customers/ai-agent)

7. How an Automated Chatbot Improves Customer Service? (2024). *Intercom*. Retrieved from [https://www.intercom.com/learning-center/automated-chatbot](https://www.intercom.com/learning-center/automated-chatbot)

8. Freddy | Agent Assist AI. (2024). *Freshworks.com*. Retrieved from [https://www.freshworks.com/freshdesk/freddy-ai-for-cx/agent-assist/](https://www.freshworks.com/freshdesk/freddy-ai-for-cx/agent-assist/)

9. Freddy AI - Freddy Copilot - Neo Platform Freshworks AI. (n.d.). *Freshworks*. Retrieved from [https://www.freshworks.com/platform/freddy-ai/](https://www.freshworks.com/platform/freddy-ai/)

10. *Manychat*. (2019). Retrieved from [https://manychat.com/](https://manychat.com/)

11. HubSpot. (2019). *Free Chatbot Builder Software | HubSpot*. HubSpot. Retrieved from [https://www.hubspot.com/products/crm/chatbot-builder](https://www.hubspot.com/products/crm/chatbot-builder)

12. Sales AI | Sales AI Assistants for Business. (n.d.). *Conversica*. Retrieved from [https://www.conversica.com/](https://www.conversica.com/)

13. Nguyen-Mau, T., Le, A.-C., Pham, D.-H., & Huynh, V.-N. (2023). *An information fusion based approach to context-based fine-tuning of GPT models*. Information Fusion, 104, 102202. Retrieved from [https://doi.org/10.1016/j.inffus.2023.102202](https://doi.org/10.1016/j.inffus.2023.102202)

14. Cobus Greyling. (2022, August). *Using DialoGPT For Conversational Response Generation*. Medium. Retrieved from [https://cobusgreyling.medium.com/using-dialogpt-for-conversational-response-generation-559e2a13b191](https://cobusgreyling.medium.com/using-dialogpt-for-conversational-response-generation-559e2a13b191)

15. Brewery, A. (2021, November 20). *Conversational Chatbot using Transformers and Streamlit*. Medium; Chatbots Life. Retrieved from [https://blog.chatbotslife.com/conversational-chatbot-using-transformers-and-streamlit-73d621afde9](https://blog.chatbotslife.com/conversational-chatbot-using-transformers-and-streamlit-73d621afde9)

16. DialoGPT. (n.d.). *Microsoft Research*. Retrieved from [https://www.microsoft.com/en-us/research/project/large-scale-pretraining-for-response-generation/](https://www.microsoft.com/en-us/research/project/large-scale-pretraining-for-response-generation/)

17. *Rasa: Open source conversational AI*. (2019). Rasa.com. Retrieved from [https://rasa.com/](https://rasa.com/)

18. Chatbots Using Python and Rasa. (2020, August 10). *GeeksforGeeks*. Retrieved from [https://www.geeksforgeeks.org/chatbots-using-python-and-rasa/](https://www.geeksforgeeks.org/chatbots-using-python-and-rasa/)

19. Datta, P. (2024, March). *Building a Chatbot from Scratch using Rasa Framework: A Comprehensive Guide*. Medium. Retrieved from [https://medium.com/@pinakdatta/building-and-deploying-a-chatbot-from-scratch-using-rasa-framework-a-complete-guide-for-beginners-4a5f87c40dda](https://medium.com/@pinakdatta/building-and-deploying-a-chatbot-from-scratch-using-rasa-framework-a-complete-guide-for-beginners-4a5f87c40dda)

20. Microsoft. (2020). *Microsoft Bot Framework*. Botframework.com. Retrieved from [https://dev.botframework.com/](https://dev.botframework.com/)

21. Rule-Based Chatbots: Rule-Based Chatbots Cheatsheet. (n.d.). *Codecademy*. Retrieved from [https://www.codecademy.com/learn/rule-based-chatbots/modules/rule-based-chatbots/cheatsheet](https://www.codecademy.com/learn/rule-based-chatbots/modules/rule-based-chatbots/cheatsheet)

22. Retrieval-Based Chatbots: Retrieval-Based Chatbots Cheatsheet. (n.d.). *Codecademy*. Retrieved from [https://www.codecademy.com/learn/retrieval-based-chatbots/modules/retrieval-based-chatbots/cheatsheet](https://www.codecademy.com/learn/retrieval-based-chatbots/modules/retrieval-based-chatbots/cheatsheet)

23. Lozano🦁, S. M. (2022, August 9). *Retrieval based Chatbots — Using NLTK & Keras*. Medium. Retrieved from [https://solozano0725.medium.com/retrieval-based-chatbots-using-nltk-keras-e4f86b262b17](https://solozano0725.medium.com/retrieval-based-chatbots-using-nltk-keras-e4f86b262b17)

---

# Appendices

## Appendix A: Chatbot Testing Scenarios

### **Customer-Related Queries:**

**Question 1**

- **User**: What’s the last login for **customer ID** 104511?

- **Bot**: Great news! We found the information for customer ID 104511. Customer 104511 last logged in 4 days ago on 2024-11-05 and their most recent checkout was 3 days ago on 2024-11-06.


**Question 2**

- **User**: Can you check the details for **customer ID** 20596?

- **Bot**: Great news! We found the information for customer ID 20596. Customer 20596 last logged in 64 days ago on 2024-09-06 and their most recent checkout was 329 days ago on 2023-12-16.


**Question 3**

- **User**: Tell me the last checkout date for **customer ID** 119330!

- **Bot**: Great news! We found the information for customer ID 119330. Customer 119330 last logged in 12 days ago on 2024-10-28 and their most recent checkout was 29 days ago on 2024-10-11.

**Question 4**

- **User**: When was the last login for **customer ID** 46400?

- **Bot**: Great news! We found the information for customer ID 46400. Customer 46400 last logged in 295 days ago on 2024-01-19 and their most recent checkout was 65 days ago on 2024-09-05.

---

### **Order-Related Queries:**

**Question 1**

- **User**: What is the status of **order ID** 123?

- **Bot**: Good news! Order 123 was placed on 2019-11-24 09:59:00. The order includes product 10372. 


**Question 2**

- **User**: Can you check the order status for **order ID** 987?

- **Bot**: Good news! Order 987 was placed on 2019-04-04 11:02:00. The order includes product 860.


**Question 3**

- **User**: Tell me the order time for **order ID** 928!

- **Bot**: Good news! Order 928 was placed on 2019-05-15 22:45:00. The order includes product 6540.


**Question 4**

- **User**: What product is included in **order ID** 65893?

- **Bot**: Good news! Order 65893 was placed on 2019-07-12 09:14:00. The order includes product 19596.

---

### **Product-Related Queries (Price):**

**Question 1**

- **User**: What’s **the price of** shoulder bag?

- **Bot**: I found the product you're looking for! The '1081 PU SLING BAG KULIT leather Casual Beg Tangan Wanita women Shoulder Wallet Purse Travel READY STOCK QQF WHOLESALE | Shopee Malaysia' is priced at 4.017214855598254


**Question 2**

- **User**: Can you find **the price of** wireless keyboard?

- **Bot**: I found the product you're looking for! The '10 inch Mini Bluetooth Wireless Keyboard And Mouse Set Air Slim Keyboard For Phone Android Windows Tablet 蓝牙无线键盘 | Shopee Malaysia' is priced at 3.422417927366264.


**Question 3**

- **User**: Tell me **the price of** slippers.

- **Bot**: I found the product you're looking for! The 'Shark Slipper Accessories EVA Material Is Applicable to Shark Thick Bottom Slippers Shark Fin | Shopee Malaysia' is priced at 1.8373308254286589.


**Question 4**

- **User**: How much is **the price of** shoes?

- **Bot**: I found the product you're looking for! The 'Fashion Women Flat Shoes Suede Leather Colth Soft Ladies Flat Heel Working Shoe Pure Colours | Shopee Malaysia' is priced at 5.6209866777944555.


**Question 5**

- **User**: Find **the price of** apple pencil!

- **Bot**: I found the product you're looking for! The 'Apple Pencil (2nd Generation) | Shopee Malaysia' is priced at 139.823989935164.


**Question 6**

- **User**: Tell us **the price of** belt!

- **Bot**: I found the product you're looking for! The 'Men Slimming Slim Singlet Vest Belt Slim n Body Fit Shaper | Shopee Malaysia' is priced at 2.7995939187463796. 

---

### **Product-Related Queries (Rating):**

**Question 1**

- **User**: What is **the rating of** shoulder bag?

- **Bot**: The '1081 PU SLING BAG KULIT leather Casual Beg Tangan Wanita women Shoulder Wallet Purse Travel READY STOCK QQF WHOLESALE | Shopee Malaysia' has a rating of 4.9 stars.


**Question 2**

- **User**: Can you find **the rating of** wireless keyboard?

- **Bot**: The '10 inch Mini Bluetooth Wireless Keyboard And Mouse Set Air Slim Keyboard For Phone Android Windows Tablet 蓝牙无线键盘 | Shopee Malaysia' has a rating of 4.9 stars.


**Question 3**

- **User**: What’s **the rating of** slippers?

- **Bot**: The 'Shark Slipper Accessories EVA Material Is Applicable to Shark Thick Bottom Slippers Shark Fin | Shopee Malaysia' has a rating of 5.0 stars.


**Question 4**

- **User**: Tell me **the rating of** shoes.

- **Bot**: The 'Fashion Women Flat Shoes Suede Leather Colth Soft Ladies Flat Heel Working Shoe Pure Colours | Shopee Malaysia' has a rating of 4.9 stars.


**Question 5**

- **User**: Find **the rating of** apple pencil!

- **Bot**: The 'Apple Pencil (2nd Generation) | Shopee Malaysia' has a rating of 4.9 stars.


**Question 6**

- **User**: Tell us **the rating of** belt!

- **Bot**: The 'Men Slimming Slim Singlet Vest Belt Slim n Body Fit Shaper | Shopee Malaysia' has a rating of 4.8 stars.

---

### **Follow-Up Product Queries:**

**Conversation 1**

- **User**: What’s **the price of** apple pencil?

- **Bot**: I found the product you're looking for! The 'Apple Pencil (2nd Generation) | Shopee Malaysia' is priced at 139.823989935164.

- **User**: What is its rating? *(User can also ask: What is the rating?)*

- **Bot**: The 'Apple Pencil (2nd Generation) | Shopee Malaysia' has a rating of 4.9 stars.


**Conversation 2**

- **User**: Tell me **the rating of** the shoulder bag.

- **Bot**: The '1081 PU SLING BAG KULIT leather Casual Beg Tangan Wanita women Shoulder Wallet Purse Travel READY STOCK QQF WHOLESALE | Shopee Malaysia' has a rating of 4.9 stars.

- **User**: How much is its price? *(User can also ask: What about its price?)*

- **Bot**: : I found the product you're looking for! The '1081 PU SLING BAG KULIT leather Casual Beg Tangan Wanita women Shoulder Wallet Purse Travel READY STOCK QQF WHOLESALE | Shopee Malaysia' is priced at 4.017214855598254.


**Conversation 3**

- **User**: What is **the price of** wireless keyboard?

- **Bot**: I found the product you're looking for! The '10 inch Mini Bluetooth Wireless Keyboard And Mouse Set Air Slim Keyboard For Phone Android Windows Tablet 蓝牙无线键盘 | Shopee Malaysia' is priced at 3.422417927366264.

- **User**: What about its rating? *(User can also ask: Tell me about its rating)*

- **Bot**: The '10 inch Mini Bluetooth Wireless Keyboard And Mouse Set Air Slim Keyboard For Phone Android Windows Tablet 蓝牙无线键盘 | Shopee Malaysia' has a rating of 4.9 stars.

---

### **Product Recommendation Queries:**

Please note that the answers in this section are randomized but are still based on the customer's purchase history. Products that have already been purchased will not be included.

**Note**: In the actual chatbot output, the product titles and prices are displayed in a continuous text format, side by side, rather than as separate lines or in a table. The layout follows a natural conversational flow, where product names and their prices are presented next to each other in a more compact, real-time manner. This format reflects how responses will appear in a live chatbot interaction.


**Question 1**

- **User**: Can you give product recommendations for **customer ID** 299?

- **Bot**: Great news! We found the information for customer ID 299. Customer 299 last logged in 1 days ago on 2024-11-08 and their most recent checkout was 9 days ago on 2024-10-31.
  Based on your purchase history, I recommend these products:
  
  title | price_actual
  
  Keychain Key Ring Cartoon Keychain Keyfob Portable Party Key chain Free Gift BABY CITY (Shopee Malaysia)  | 0.031141  
  HIGH CULTURED® Classic Oxford Regular Button-Down Long Sleeve Shirt - 267 (Shopee Malaysia) | 27.995939  
  10pcs (WHITE/GOLD) KIYOME KINOKI Cleansing Detox Foot Pads Pad Kaki Pembersih Detox (Shopee Malaysia)  | 0.155706

**Question 2**

- **User**: Please provide product recommendations for **customer ID** 126576!

- **Bot**: Great news! We found the information for customer ID 126576. Customer 126576 last logged in 20 days ago on 2024-10-20 and their  most recent checkout was 63 days ago on 2024-09-07.
  Based on your purchase history, I recommend these products:

  title | price_actual

  Ribena Cheerpack - Regular (330ml x 6) (Shopee Malaysia) | 4.655609  
  👍🏻Heavy Duty👍🏻 Car Tyre Tubeless Valve Aluminium /Kepala Tayar Tiub Angin Wheel Nut Sport Rim Nuts Tire Tube Valve TR48E (Shopee Malaysia) | 0.267814  
  Pashaphone Corded Phone KX-T504 with Big Button Landline Telephone TM Unifi Maxis Office Home Telefon 家用电话 (Shopee Malaysia) | 6.197099

**Question 3**

- **User**: Tell me the product recommendations for **customer ID** 105738.

- **Bot**: Great news! We found the information for customer ID 105738. Customer 105738 last logged in 30 days ago on 2024-10-10 and their most recent checkout was 32 days ago on 2024-10-08.
  Based on your purchase history, I recommend these products:

  title | price_actual
  
  Apple iPad 10.9-inch 10th Generation 2022 (Wi-Fi) (Shopee Malaysia) | 653.653797  
  (Random Color) 1 PCS Classic Pull Flywheel Flash Yo-Yo Toy Multicolor Light Color Flying Saucer Model Luminous (Shopee Malaysia) | 0.183733  
  Tshirt Dewasa Stand for Palestine / SAVE GAZA (S-XXL) Tshirt Lelaki Perempuan Cotton Lengan Pendek Murah (Shopee Malaysia) | 1.494778

---

### **General Queries (Fallback to DialoGPT):**

- **User**: "Hello!"
  
- **User**: "How are you today?"
  
- **User**: "What’s the weather like?"

---

### **Product Recommendation Queries:**

Please note that the answers in this section are randomized but are still based on the customer's purchase history. Products that have already been purchased will not be included.

**Note**: In the actual chatbot output, the product titles and prices are displayed in a continuous text format, side by side, rather than as separate lines or in a table. The layout follows a natural conversational flow, where product names and their prices are presented next to each other in a more compact, real-time manner. This format reflects how responses will appear in a live chatbot interaction.


**Question 1**

- **User**: Can you give product recommendations for **customer ID** 299?

- **Bot**: Customer 299 last logged in 1 day ago on 2024-10-26 and their most recent checkout was 2 days ago on 2024-10-25.  
  Based on your purchase history, I recommend these products:
  
  title | price_actual
  
  Keychain Key Ring Cartoon Keychain Keyfob Portable Party Key chain Free Gift BABY CITY (Shopee Malaysia)  | 0.031141  
  HIGH CULTURED® Classic Oxford Regular Button-Down Long Sleeve Shirt - 267 (Shopee Malaysia) | 27.995939  
  10pcs (WHITE/GOLD) KIYOME KINOKI Cleansing Detox Foot Pads Pad Kaki Pembersih Detox (Shopee Malaysia)  | 0.155706

**Question 2**

- **User**: Please provide product recommendations for **customer ID** 126576!

- **Bot**: Customer 126576 last logged in 20 days ago on 2024-10-07 and their most recent checkout was 180 days ago on 2024-04-30.  
  Based on your purchase history, I recommend these products:

  title | price_actual

  Ribena Cheerpack - Regular (330ml x 6) (Shopee Malaysia) | 4.655609  
  👍🏻Heavy Duty👍🏻 Car Tyre Tubeless Valve Aluminium /Kepala Tayar Tiub Angin Wheel Nut Sport Rim Nuts Tire Tube Valve TR48E (Shopee Malaysia) | 0.267814  
  Pashaphone Corded Phone KX-T504 with Big Button Landline Telephone TM Unifi Maxis Office Home Telefon 家用电话 (Shopee Malaysia) | 6.197099

**Question 3**

- **User**: Tell me the product recommendations for **customer ID** 105738.

- **Bot**: Customer 105738 last logged in 30 days ago on 2024-09-27 and their most recent checkout was 91 days ago on 2024-07-28.  
  Based on your purchase history, I recommend these products:

  title | price_actual
  
  Apple iPad 10.9-inch 10th Generation 2022 (Wi-Fi) (Shopee Malaysia) | 653.653797  
  (Random Color) 1 PCS Classic Pull Flywheel Flash Yo-Yo Toy Multicolor Light Color Flying Saucer Model Luminous (Shopee Malaysia) | 0.183733  
  Tshirt Dewasa Stand for Palestine / SAVE GAZA (S-XXL) Tshirt Lelaki Perempuan Cotton Lengan Pendek Murah (Shopee Malaysia) | 1.494778

---

### **General Queries (Fallback to DialoGPT):**

- **User**: "Hello!"
  
- **User**: "How are you today?"
  
- **User**: "What’s the weather like?"

---

## Appendix B: Technical Glossary

| Term                        | Definition                                                                                                                  | Type            | Range/Values                                                                                                 |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------|-----------------|--------------------------------------------------------------------------------------------------------------|
| **API (Application Programming Interface)** | A set of protocols and tools that allow different software systems to communicate, enabling the chatbot to retrieve or send data for processing. | N/A             | N/A                                                                                                          |
| **Chat History**            | A record of previous exchanges in a conversation, maintained by the chatbot to provide context-aware responses.            | List            | Sequence of user and chatbot messages                                                                        |
| **Chatbot**                 | A software application that conducts text-based conversations with users, designed to respond to specific queries and provide assistance. | N/A             | N/A                                                                                                          |
| **Context Management**      | The ability of the chatbot to retain and reference previous information within a conversation, allowing it to understand follow-up questions and provide relevant responses. | Boolean         | True/False                                                                                                   |
| **Customer Retention**      | The ability of the platform to retain customers over time, often supported by personalized engagement and timely support via the chatbot. | Percentage      | 0-100%                                                                                                       |
| **Data Synchronization**    | The process of ensuring that the data used by the chatbot (e.g., product details) is kept up-to-date with the main platform’s database. | Boolean         | True/False                                                                                                   |
| **Entity Extraction**       | The process of identifying key elements in a user’s query, such as product names, order IDs, or customer IDs, to accurately respond to specific requests. | Categorical     | Extracted entities like "product name," "order ID," or "customer ID"                                         |
| **Fallback Mechanism**      | A process where, if the chatbot cannot understand or respond to a query based on predefined intents or information, it defaults to a general response using the LLM. | Boolean         | True/False                                                                                                   |
| **FastAPI**                 | A modern web framework for building APIs with Python, known for its high performance and asynchronous capabilities, used here to build the chatbot's backend. | Framework       | N/A                                                                                                          |
| **Intent Detection**        | The process of identifying a user's goal or purpose in a query (e.g., asking about a product's price or checking an order's status). | Categorical     | Common intents include "product inquiry," "order status," and "general query."                               |
| **Intent Recognition Accuracy** | The ability of the chatbot to correctly identify the user's purpose (or intent) in a query, expressed as a percentage.        | Percentage      | 0-100%                                                                                                       |
| **Large Language Model (LLM)**       | A deep learning model trained on vast amounts of text data to generate human-like language, such as DialoGPT, used to produce conversational responses in the chatbot. | Model           | Examples include DialoGPT, BERT, and GPT-3                                                                   |
| **Machine Learning (ML)**   | A type of artificial intelligence that allows the chatbot to learn from historical data and make predictions or decisions based on patterns. | N/A             | N/A                                                                                                          |
| **Model Fine-Tuning**       | The process of adjusting a pre-trained model (like DialoGPT) on specific data to make it more responsive to domain-specific queries (e.g., e-commerce). | N/A             | N/A                                                                                                          |
| **Multilingual Support**    | The capability of the chatbot to understand and respond in multiple languages, enhancing accessibility for a global customer base. | Boolean         | True/False                                                                                                   |
| **Natural Language Processing (NLP)** | A field of artificial intelligence focused on the interaction between computers and humans using natural language, allowing the chatbot to understand and respond to human language. | N/A             | N/A                                                                                                          |
| **Order Tracking**          | The process by which the chatbot provides information on a customer’s order status based on an order ID.                   | Boolean         | True/False                                                                                                   |
| **Personalization**         | The chatbot's ability to tailor responses based on customer history, preferences, or past interactions, creating a customized experience. | Boolean         | True/False                                                                                                   |
| **Product Inquiry**         | A type of query where a user asks about details of a product, such as price or availability.                               | Categorical     | Price, rating, availability                                                                                  |
| **Product Recommendation**  | A feature where the chatbot suggests products to a customer based on their purchase history or similar customer profiles.    | Categorical     | Lists of recommended product names and prices                                                                |
| **Rate Limiting**           | A method of controlling the number of requests a user can make to the chatbot’s API within a certain timeframe to prevent server overload. | Integer         | Set limit of requests per minute or hour                                                                     |
| **Response Time**           | The time taken by the chatbot to generate and display a response after receiving a user’s input, used as a measure of efficiency. | Float (seconds) | Varies based on server load and query complexity                                                             |
| **Scalability**             | The chatbot's capability to handle an increasing number of users or interactions without a drop in performance, especially during peak usage times. | N/A             | N/A                                                                                                          |
| **Training Data**           | The dataset used to train the chatbot’s machine learning models to recognize intents, entities, and customer behavior patterns. | Dataset         | Product details, order data, customer interactions                                                           |
| **User Feedback**           | Information provided by users regarding their experience with the chatbot, used to refine responses and improve performance. | Integer (1-5)   | Rating scale from 1 (poor) to 5 (excellent)                                                                  |


## Dashboard