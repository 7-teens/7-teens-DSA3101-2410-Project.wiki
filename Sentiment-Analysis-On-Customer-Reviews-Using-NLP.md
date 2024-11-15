## Objective
This deliverable demonstrates how Natural Language Processing (NLP) can be applied to analyse customer reviews of product. Customer reviews are invaluable sources of feedback that can guide product enhancements, improve customer service, and shape effective marketing strategies. By performing sentiment analysis and exploring common themes within this feedback, this analysis aims to understand customer satisfaction levels and uncover recurring issues or suggestions.

### Dataset
We are using a dataset of customer reviews specifically for the Amazon Alexa product, which allows for a more targeted and meaningful analysis. By focusing on a single product listing, this approach provides deeper insights into customer sentiment, satisfaction, and common concerns related to Amazon Alexa. Analysing reviews for a particular product, as opposed to a broader range of unrelated items, ensures the results are more contextually relevant and actionable for product improvement, marketing strategies, and customer service enhancements.

### Initial Classification
We began by classifying each review as **Positive**, **Mixed**, or **Negative**, based on the customer’s rating score:
* Ratings of **4 and 5** are categorized as "Positive."
* Ratings of **1 and 2** are classified as "Negative."
* Ratings of **3** are considered "Mixed."

This initial classification based solely on rating scores provides a quick overview of customer sentiment, offering insights into the overall mood toward the Alexa product. Visualizations of rating-based sentiment enable us to observe general satisfaction trends and set a baseline for further analysis.

![Picture1](https://github.com/user-attachments/assets/25692d98-ea72-4b6d-a9d5-81b9400c8762)

## True Sentiment Analysis: Combining Rating and Review Sentiment

To achieve a more refined and accurate understanding of customer sentiment, we combine two key sources of sentiment: the rating provided by the customer and the sentiment extracted from the review text itself. While the rating is a useful indicator of satisfaction, it doesn't always reflect the full picture of a customer's experience. A high rating may accompany a review expressing frustration or mixed emotions, and vice versa. 

To address this, we implemented a **True Sentiment Analysis** system that hat integrates both the rating-based sentiment and the sentiment extracted from the review text using Natural Language Processing. Specifically, we use**VADER (Valence Aware Dictionary and sEntiment Reasoner)** an NLP tool designed to analyse sentiment in short texts like customer reviews. VADER is a pre-trained sentiment analysis model capable of detecting nuances such as sarcasm, mixed emotions, and context-dependent sentiment—factors that a traditional rating alone cannot reveal.

#### How True Sentiment is Calculated

1. **Review Sentiment Calculation**: Each review text is processed by the VADER model, which calculates a sentiment score. This score quantifies the sentiment in the review text on a scale from negative to positive, capturing the tone, context, and emotional nuance of the language.
   
2. **Rating-Based Sentiment**: The sentiment inferred from the numeric rating is also considered. For example, a 5-star rating would typically suggest a positive sentiment, while a 1-star rating would indicate a negative sentiment.

3. **Combining Rating and Review Sentiment**: The core of True Sentiment lies in combining the rating-based sentiment with the sentiment derived from the review text. If there is a discrepancy between the two, such as a high rating paired with a negative or mixed review, we classify the True Sentiment as **Mixed** or **Negative**, depending on the analysis of both elements. This ensures that the final sentiment classification reflects a more balanced and comprehensive understanding of the customer's experience.

This method of combining the rating and the review sentiment allows us to classify the **True Sentiment** of each review in a way that more accurately reflects the customer's full emotional response, capturing nuances such as satisfaction, frustration, and ambiguity.

![Picture2](https://github.com/user-attachments/assets/bc1d5c42-dea0-4be0-b464-58e8286b8278)
![Picture4](https://github.com/user-attachments/assets/a66ee378-2700-45bc-9c0a-7126b49f6d98)

The sentiment mismatch rate was calculated to be **11.1%**. This means that in over one-tenth of the cases, the rating-based sentiment (e.g., 1-5 star ratings) differed significantly from the true sentiment derived from the textual review content. This discrepancy suggests that relying solely on ratings may not fully capture customer sentiment. For instance, customers may rate a product highly but include negative comments in the text, reflecting issues or frustrations that the rating alone does not convey.

![Picture3](https://github.com/user-attachments/assets/75fb421d-96ca-403c-b08c-d7445a809d14)

For example, one review read, “The outlet does not work with it. Was disappointed in that,” yet had a high rating, indicating that the sentiment in the text was misaligned with the rating score. 
By identifying such mismatches, true sentiment analysis can help:
- **Accounts for discrepancies**: It addresses cases where a high rating does not align with negative or mixed sentiments expressed in the review text.
- **Provides a more nuanced view**: It allows us to capture complex customer emotions and experiences that a simple rating might miss.
- **Improves decision-making**: This more accurate sentiment classification can help businesses understand their customers' true feelings and make more informed decisions about product improvements and customer service.

## Identifying common issues and suggestions from customer feedback

To further enhance the insights, we examined the content of negative reviews to identify common issues or frequently mentioned themes. This analysis involved:
* Filtering with Custom Stop Words and N-Grams: This step ensured that only meaningful terms appeared in the analysis, filtering out generic words and phrases.
* Word Cloud Visualization: By visualizing key phrases in a word cloud, we highlighted frequently mentioned issues.

### Using Bigrams and Trigrams
Bigrams and trigrams reveal common phrases rather than single words

![Picture5](https://github.com/user-attachments/assets/277cb136-b75b-463b-ab89-d0ced23808c6)
![Picture6](https://github.com/user-attachments/assets/ef829b40-9c22-4e48-b0d6-30c56238e6f3)

For instance, one of the most common phrases observed was "sound quality," which suggests that sound quality could be a significant area of concern for customers. 

This insight has direct implications for product development, as it highlights aspects of Alexa that may benefit from improvement. Identifying these recurring issues allows product teams to:
* Target Specific Pain Points: By identifying common complaints or praised features, companies can identify on areas for improvement such as sound quality, volume. Feedback from sentiment analysis highlights which aspects of a product are most important to customers. This also allows product teams to prioritize high-impact improvements and address the most commonly cited issues first to maximize the impact on customer experience.
* Drive Competitive Advantage: Sentiment analysis offers a data-driven approach to staying attuned to market needs and responding swiftly. By continuously monitoring customer sentiment, companies can adapt to changes in customer expectations faster than competitors, strengthening their position in the market. As we can see,  “Google Home Mini” is commonly mentioned in the reviews, indicating that customers might be comparing Alexa’s features, specifically sound quality and functionality, to a competitor’s product.

### Limitations Acknowledgement
VADER is specifically designed for social media and product reviews, where text is often shorter and contains informal language. Hence, it is ideal for capturing the nuances in customer reviews
However, while VADER is effective for informal text, it may struggle with complex sentence structures or certain types of sarcasm. Additionally, VADER relies on a predefined dictionary, which may not capture product-specific vocabulary.

### Conclusions
Implementing sentiment analysis on customer reviews offers significant business advantages, particularly in understanding and responding to customer needs effectively and at scale. By automating the analysis of vast amounts of unstructured feedback, businesses gain insights into customer satisfaction, recurring issues, and emerging trends and with continuous monitoring of customer sentiment, the company will be able to stay attuned to evolving customer expectations and maintain a competitive edge in the market.


