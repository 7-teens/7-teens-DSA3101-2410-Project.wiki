### Objective
This deliverable demonstrates how Natural Language Processing (NLP) can be applied to analyze customer reviews for the Alexa product. Customer reviews are invaluable sources of feedback that can guide product enhancements, improve customer service, and shape effective marketing strategies. By performing sentiment analysis and exploring common themes within this feedback, this analysis aims to understand customer satisfaction levels and uncover recurring issues or suggestions.

### Initial Classification
We began by classifying each review as **Positive**, **Mixed**, or **Negative**, based on the customer’s rating score:
* Ratings of **4 and 5** are categorized as "Positive."
* Ratings of **1 and 2** are classified as "Negative."
* Ratings of **3** are considered "Mixed."

This initial classification based on rating scores provides a quick overview of customer sentiment, offering insights into the overall mood toward the Alexa product. Visualizations of rating-based sentiment enable us to observe general satisfaction trends and set a baseline for further analysis.

![Picture1](https://github.com/user-attachments/assets/25692d98-ea72-4b6d-a9d5-81b9400c8762)

### Sentiment Analysis Metrics 
To gain a more refined understanding, we implemented a True Sentiment Analysis using VADER (Valence Aware Dictionary and sEntiment Reasoner), a pre-trained NLP tool specifically designed for sentiment analysis. The VADER model calculates a "true sentiment score" for each review text, capturing nuances such as sarcasm or mixed emotions that may not align with the rating score alone.
This True Sentiment Score ranges from negative to positive, providing a more objective measurement of sentiment. Here’s how the true sentiment analysis was conducted:
* Sentiment Calculation: Each review text was processed by VADER to generate a sentiment score.
* Classification Adjustment: If either the rating-based sentiment or the true sentiment score was negative, we classified the review as negative; otherwise, it was classified as positive.

![Picture2](https://github.com/user-attachments/assets/bc1d5c42-dea0-4be0-b464-58e8286b8278)
![Picture4](https://github.com/user-attachments/assets/a66ee378-2700-45bc-9c0a-7126b49f6d98)

The sentiment mismatch rate was calculated to be **11.1%**. This means that in over one-tenth of the cases, the rating-based sentiment (e.g., 1-5 star ratings) differed significantly from the true sentiment derived from the textual review content. This discrepancy suggests that relying solely on ratings may not fully capture customer sentiment. For instance, customers may rate a product highly but include negative comments in the text, reflecting issues or frustrations that the rating alone does not convey.

![Picture3](https://github.com/user-attachments/assets/75fb421d-96ca-403c-b08c-d7445a809d14)

For example, one review read, “The outlet does not work with it. Was disappointed in that,” yet had a high rating, indicating that the sentiment in the text was misaligned with the rating score. 
By identifying such mismatches, true sentiment analysis can help:
* Improve Sentiment Accuracy: Detect and correct cases where ratings may inaccurately reflect the written sentiment.
* Identify Customer Frustrations: Pinpoint instances of underlying dissatisfaction that might otherwise go unnoticed.
* Provide Richer Feedback Insights: Enable a deeper, more contextually aware understanding of customer feedback.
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


