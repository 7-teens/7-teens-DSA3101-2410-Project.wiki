# API documentation (Endpoints, Request/response formats, Usage examples)

## Integration of FastAPI and Streamlit for an Enhanced Chatbot Interface

For the full code implementation, please refer to the following files in the GitHub repository:

- [Chatbot API (`chatbot_api.py`)](https://github.com/7-teens/7-teens-DSA3101-2410-Project/blob/main/Chatbot/chatbot_api.py): Manages the backend API for the chatbot, including handling requests and responses.
- [Chatbot Interface App (`app.py`)](https://github.com/7-teens/7-teens-DSA3101-2410-Project/blob/main/Chatbot/app.py): Provides the Streamlit-based user interface for interacting with the chatbot.

These files offer a comprehensive view of both backend and frontend components.

---

The integration of FastAPI and Streamlit has transformed the chatbot into an interactive, efficient, and scalable web application. FastAPI provides the backend for asynchronous processing and structured API endpoints, while Streamlit offers an intuitive frontend for users to communicate with the chatbot in real-time. The chatbot handles diverse user queries, such as retrieving customer details, checking order status, and recommending products, while also collecting feedback and tracking performance metrics.

---

## 1. FastAPI Framework Setup

FastAPI was chosen for its speed and support for asynchronous operations, which makes it ideal for handling the chatbot’s interactions. Here’s how the FastAPI backend is set up:

- **Initialization**: Import necessary libraries and initialize the FastAPI app instance.
  
```python
    from fastapi import FastAPI
    from pydantic import BaseModel

    app = FastAPI()
```

This instance handles interactions through various API endpoints for seamless user experiences.

## 2. Loading Data for User Interactions

To support data-driven interactions, customer, order, and product datasets are loaded from CSV files. FastAPI uses these datasets to respond to user queries and recommendations.

- **Data Loading**: Load data into pandas DataFrames for quick querying.

```python
    import pandas as pd
    import os

    base_dir = os.path.dirname(os.path.abspath(__file__))
    customers_df = pd.read_csv(os.path.join(base_dir, "../Cleaned_Datasets/customers_sg.csv"))
    orders_df = pd.read_csv(os.path.join(base_dir, "../Cleaned_Datasets/orders.csv"))
    products_df = pd.read_csv(os.path.join(base_dir, "../Cleaned_Datasets/products.csv"))

    customers_df['customer_id'] = customers_df['customer_id'].astype(str)
```

These DataFrames allow fast access to data and form the basis of the chatbot's responses to specific queries.

## 3. Leveraging DialoGPT for Conversational Interaction

The chatbot uses a pre-trained DialoGPT model to handle general conversational queries. FastAPI’s asynchronous nature ensures quick responses.

- **Load DialoGPT Model**: This allows the chatbot to maintain conversation flow and context.

```python
    from transformers import AutoModelForCausalLM, AutoTokenizer
    import torch

    model_name = "microsoft/DialoGPT-medium"
    tokenizer = AutoTokenizer.from_pretrained(model_name)
    model = AutoModelForCausalLM.from_pretrained(model_name)
```

The model processes user inputs and generates responses based on conversation context.

## 4. Core API Endpoints

FastAPI hosts multiple endpoints, allowing the chatbot to handle different types of user queries.

- **`/chat/` Endpoint**: Handles user inputs, detects intent, and routes the query to the correct handler (e.g., checking order status, providing recommendations).

```python
    from fastapi import Request

    @app.post("/chat/")
    async def chat_with_bot(request: ChatRequest):
        intent, entities = detect_intent_and_entities(request.user_input)
        # Logic to route to appropriate function based on intent
        return {"response": response, "chat_history_ids": chat_history_ids}
```

- **`/feedback/` Endpoint**: Collects feedback ratings to evaluate and improve chatbot performance.

```python
    @app.post("/feedback/")
    async def collect_feedback(feedback: FeedbackRequest):
        feedback_scores.append(feedback.rating)
        return {"message": f"Thank you for your feedback! You rated this session {feedback.rating}/5."}
```

- **`/metrics/` Endpoint**: Provides metrics on average response time and feedback scores, enabling ongoing performance monitoring.

```python
    @app.get("/metrics/")
    async def get_metrics():
        return {"average_response_time": avg_response_time, "average_feedback_score": avg_feedback_score}
```

These endpoints support dynamic responses to user queries, feedback collection, and performance monitoring.

## 5. Example API Interaction Workflow

To illustrate the chatbot’s capabilities, here’s an example interaction workflow using the FastAPI integration:

**Example Workflow**: The user requests the "price of Apple Pencil."

1. **User Interaction**: The user inputs, "What is the price of Apple Pencil?"
2. **Intent Detection**: The `/chat/` endpoint detects a "product_price" intent and identifies "Apple Pencil" as the product.
3. **Data Querying**: The `get_product_info` function is called, querying the product dataset for the price of "Apple Pencil."
4. **Response Generation**: The bot responds with, "The Apple Pencil is priced at $139," or another relevant price based on the data.
5. **Feedback Collection**: If the user provides feedback on the interaction via the `/feedback/` endpoint, it is recorded for further analysis.

## 6. Using FastAPI and Streamlit for the Chatbot Interface

## Instructions for Running the Application

### **1. Open the First Terminal Window**

   - **Run the FastAPI server**:
     - Navigate to the directory where `chatbot_api.py` is located:
       ```bash
       cd /path/to/7-teens-DSA3101-2410-Project/Chatbot
       ```
     - Execute the following command to start the FastAPI server:
       ```bash
       uvicorn chatbot_api:app --reload
       ```

### **2. Open the Second Terminal Window**

   - **Run the Streamlit Application**:
     - In the second terminal, navigate to the same directory as above:
       ```bash
       cd /path/to/7-teens-DSA3101-2410-Project/Chatbot
       ```
     - Run the Streamlit app using:
       ```bash
       streamlit run app.py
       ```

*Note: Replace `/path/to/` with the actual path on your system.*

After these steps, the chatbot will be accessible via the Streamlit interface, where users can type their questions and interact with the bot.

## Post-Chat Actions

### **3. Submitting Feedback**
   - After using the chatbot, users can submit a rating by:
     - Opening the "Rate this session" section.
     - Using the slider to select a rating between 1 and 5.
     - Clicking "Submit Rating" to send the feedback to FastAPI.

### **4. Viewing Chatbot Metrics**
   - Users can view metrics like average response time and average feedback score by:
     - Clicking the "Show Chatbot Metrics" button in the sidebar.

### **5. Deleting Chat History**
   - To clear chat history, users can click the "Delete Chat History" button in the sidebar.

### **6. Shutting Down the Chatbot**
   - To close the application, go to each terminal window and press `CTRL+C` to stop the FastAPI and Streamlit servers.

---

## 7. Advantages of the FastAPI and Streamlit Integration

The integration of FastAPI and Streamlit brings several benefits:

1. **Seamless Backend-Frontend Integration**: The structure of FastAPI endpoints, combined with Streamlit’s intuitive UI, creates a smooth interface where backend data processing is instantly reflected on the frontend, offering an uninterrupted experience for users.

2. **Enhanced Performance and Responsiveness**: FastAPI’s asynchronous capabilities allow for real-time responses to user queries. This is particularly important for chat applications, where multiple interactions happen concurrently. The result is a faster response time, improving the user experience.

3. **User Feedback Loop**: Streamlit’s feedback section provides users with a way to rate their experience. This data is stored by FastAPI, enabling continuous refinement and improvements based on real user feedback.

4. **Scalability and Modularity**: FastAPI’s API-based structure allows for straightforward expansion of features. For example, additional endpoints (such as tracking returns or loyalty points) can be added without modifying the existing codebase, enhancing the chatbot’s functionality as business requirements grow.

5. **Comprehensive Metrics and Monitoring**: The `/metrics` endpoint offers real-time performance monitoring, which is accessible via Streamlit. Average response times and feedback scores give developers insights into the chatbot’s performance, highlighting areas for optimization.

6. **Contextual and Data-Driven Responses**: By leveraging both the customer, order, and product data loaded in FastAPI, the chatbot provides personalized responses that reflect a user’s history or preferences. Context tracking in Streamlit further enhances user experience by maintaining a continuous flow in conversations.

This FastAPI and Streamlit setup provides a user-friendly and scalable solution that can adapt to future needs, making it an effective framework for handling complex chatbot interactions.

---

# Instructions for running the Docker container
Follow these steps to set up and run the project using Docker.

## Prerequisites
- Ensure you have [Docker](https://docs.docker.com/get-docker/) installed.

## Step-by-Step Guide

### Step 1: Clone the Repository
Clone the repository to your local machine and navigate to the project directory:
```
git clone https://github.com/7-teens/7-teens-DSA3101-2410-Project/
cd 7-teens-DSA3101-2410-Project
```
### Step 2: Build the Docker Image
Build the Docker image by running the following command in the project directory:
```
docker build -t <image-name> .
```
Replace ```<image-name>``` with a descriptive name for the Docker image (e.g., ```project-image```).

### Step 3: Run the Docker Container
Run the Docker container with this command:
```
docker run -p 8888:8888 -v $(pwd):/app <image-name>
```
Explanation:
```-p 8888:8888``` maps port ```8888``` on your local machine to port ```8888``` inside the container.
```-v $(pwd):/app``` mounts the current directory (```$(pwd)```) to ```/app``` inside the container, allowing you to see any file changes in real-time.

### Step 4: Access the Application
Once the container is running, open a web browser and go to:
```
http://localhost:8888
```

# Monitoring and maintenance considerations

# Prophet model deployment
`forecast_next_n_months` was designed to extend the capabilities of the standard Prophet model for specific inventory forecasting needs. While the parameters here are placeholders, they can be adjusted to suit various forecasting scenarios, allowing flexibility in the demand modeling process.

---

#### Key Components and Setup
1. **Sales Event Dates**:
   - `sale_dates`: Default set to 'None'. A dictionary defining various promotional and seasonal sales dates, structured to impact the forecast. An example includes the following:
     - `high_priority_mega_sales_dates`: Key sales events anticipated to drive high demand.
     - `additional_mega_sales_dates`: Additional promotions that may moderately increase demand.
     - `other_seasonal_sales_dates`: Various seasonal events and holidays that could affect sales patterns.

2. **Forecasting Parameters**:
   - **Forecast Duration**: 
     - `number_of_months_to_forecast`: Default set to `1` here, specifying a one-month forecast period, but this can be adjusted as needed.
   - **Inventory and Cost Variables** (placeholders):
     - `current_stock`: Starting stock level.
     - `current_produce_cost`: Cost to produce each unit.
     - `current_holding_cost`: Holding cost per unit.
     - `lead_time`: Average time required to replenish stock.
     - `product_price`: Selling price of the product.

3. **Forecast Scenarios**:
   - **Future Forecast**:
     - `future_forecast`: Projects demand for the next month using the entire dataset (`sub_cat_df`), enabling proactive inventory management.
   - **Optimal Inventory Strategy**:
     - `plot_inventory_strategy`: Projects optimal inventory strategy for the next month using the forecasted dataset (`future_forecast`), enabling proactive inventory management.
    
```
from Prophet_Forecast import forecast_next_n_months
from Prophet_Forecast import plot_inventory_strategy

sale_dates = {'high_priority_mega_sales_dates':['2019-11-11', '2019-09-09', '2019-10-10', '2019-12-12'],
              'additional_mega_sales_dates':['2019-03-03', '2019-04-04', '2019-05-05', '2019-06-06', '2019-07-07', '2019-08-08'],
              'other_seasonal_sales_dates':['2019-02-05', '2019-05-01', '2019-06-05', '2019-08-09', '2019-08-11', '2019-10-27', '2019-12-02', '2019-12-25', '2019-11-29', '2019-12-31']}

number_of_months_to_forecast = 1
current_stock = 11
current_produce_cost = 2
current_holding_cost = 0.5
lead_time = 5
product_price = 20

future_forecast = forecast_next_n_months(sub_cat_df, lead_time, sale_dates, number_of_months_to_forecast)
plot_inventory_strategy(future_forecast, current_stock, current_produce_cost, current_holding_cost, lead_time, product_price)
```
---

#### Insights
The `forecast_next_n_months` function, customized from Prophet, enhances forecasting accuracy by incorporating business-specific variables like promotional events and lead time. This flexibility allows the function to adapt to varying inventory requirements and business cycles. By generating demand forecasts that align closely with actual sales patterns, the `plot_inventory_strategy` function helps businesses better manage stock levels, optimize costs, and respond to demand fluctuations more effectively.

#### Note
While the parameters here are placeholders, they demonstrate the function's adaptability. Users can adjust these inputs to reflect their specific inventory and cost structure, making `forecast_next_n_months` a versatile tool for tailored forecasting across different scenarios.
