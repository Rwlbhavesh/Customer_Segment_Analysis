# Customer Segmentation Analysis

## About Dataset

This dataset is foundational for businesses aiming to apply data-driven insights for improved decision-making and customer-centric strategies. It encompasses essential features related to customer shopping preferences, gathering information necessary to enhance understanding of the customer base. The dataset contains **3900 customer shopping records** from the U.S. market. Features include customer age, gender, purchase amount, preferred payment methods, frequency of purchases, and feedback ratings. Additionally, data covers the type of items purchased, shopping frequency, preferred shopping seasons, and interactions with promotional offers. The dataset is used to derive business insights for marketing and discount strategies using Excel and Power BI without machine learning.

## Attributes Information

*   **Customer ID** - Unique identifier for each customer
*   **Age** - Age of the customer
*   **Gender** - Gender of the customer (Male/Female)
*   **Item Purchased** - The item purchased by the customer
*   **Category** - Category of the item purchased
*   **Purchase Amount (USD)** - The amount of the purchase in USD
*   **Location** - Location where the purchase was made
*   **Size** - Size of the purchased item
*   **Colour** - Colour of the purchased item
*   **Season** - Season during which the purchase was made
*   **Review Rating** - Rating given by the customer for the purchased item
*   **Subscription Status** - Indicates if the customer has a subscription (Yes/No)
*   **Shipping Type** - Type of shipping chosen by the customer
*   **Discount Applied** - Indicates if a discount was applied to the purchase (Yes/No)
*   **Promo Code Used** - Indicates if a promo code was used for the purchase (Yes/No)
*   **Previous Purchases** - The total count of transactions concluded by the customer at the store, excluding the ongoing transaction
*   **Payment Method** - Customer's most preferred payment method
*   **Frequency of Purchases** - Frequency at which the customer makes purchases (e.g., Weekly, Fortnightly, Monthly)

## Data Cleaning & Preprocessing

Based on the analysis, there were **no missing or null values** present in the dataset used for this project. Therefore, the data cleaning process was not required.

## Feature Engineering

1.  **Age Group Column:** Customers were divided into four categories: **18–25, 26–35, 36–45, and 46+**. This feature aids in accurately identifying which age group contributes the most to purchases and overall sales.
2.  **Customer Type Column:** This column was created to help determine whether a customer should be given offers or discounts. This approach supports revenue growth by preventing unnecessary spending and wastage of promotional budgets, while clearly identifying the target customers for discounts.

## Analysis & Insights

### 1. Discount Analysis

*   Customers who **did not receive a discount** had an average review rating of **3.8** and an average purchase amount of **$60.1**.
*   Customers who **received a discount** had a slightly lower average rating of **3.7** and an average purchase amount of **$59.3**.

### 2. Payment Method Analysis

*   **Bank Transfer** and **Cash** are primarily used by the **26–35 age group**, with average purchase amounts of $61.6 and $64.5, respectively.
*   The **18–25 age group shows higher usage** for card-based and digital payments: Credit Cards ($62.7), Debit Cards ($61.2), and PayPal ($62.0).
*   **Venmo** is most frequently used by the **46+ age group**, with an average purchase amount of $63.5.

### 3. Season Impact Analysis

*   The **Fall season recorded the highest total sales**, amounting to **$60,018.0**.
*   The Summer season had the lowest total sales, with $55,777.0.

### 4. Location Impact Analysis

The top five cities with the highest sales were highlighted:

1.  **Montana** (Highest Sales: **$5,784**)
2.  Illinois ($5,617)
3.  California ($5,605)
4.  Idaho ($5,587)
5.  Nevada ($5,514)

### 5. Segment Validation Analysis

Customers were segmented into three categories based on purchase behaviour:

| Customer Segment | Count / Percentage | Average Purchase Amount |
| :--- | :--- | :--- |
| **Occasional** | 2,223 (**81.50%**) | $60.1 |
| **Price Sensitive** | 1,563 (17.73%) | $56.6 |
| **High Value** | 114 (0.76%) | Significantly higher at **$95.5** |

## Conclusion

1.  **High-Value Focus:** **Footwear and Clothing categories are critical**, as they generate the highest average purchase value and are ideal candidates for targeted promotions.
2.  **Targeting Youth and Seasonality:** The **18–25 age group shows the highest spending potential**. Marketing efforts must be synchronised with the peak demand periods, which occur during the **Fall season**, followed by Spring.
3.  **Loyalty Opportunity:** The vast majority of the customer base—**73%—are non-subscribers**. This represents a strong, immediate opportunity to launch campaigns aimed at building long-term loyalty and repeat business.
4.  **Segmentation:** Understanding that customers fall into categories such as High-Value, Price-Sensitive, and Occasional buyers is crucial.

## Business Recommendations

1.  **Discount Strategy:** Businesses should focus on offering **selective discounts** specifically on high-performing categories, such as Footwear and Clothing.
2.  **Seasonal Marketing:** Launch targeted marketing and sales campaigns during the **peak demand periods of Fall and Spring**.
3.  **Loyalty Programmes:** To convert non-subscribers into consistent repeat customers, businesses must introduce dedicated **loyalty programmes**.
4.  **Targeted Payment Offers:** To further enhance revenue, businesses should implement **youth-focused digital payment offers**, leveraging the high spending potential of the 18–25 age group.

## Next Steps

1.  **Optimise Discount Strategy:** Focus on offering selective discounts specifically within the high-performing categories like Footwear and Clothing.
2.  **Launch Seasonal Campaigns:** Implement targeted marketing and sales campaigns during the peak demand periods of Fall and Spring.
3.  **Introduce Loyalty Programmes:** To convert the large segment of non-subscribers into consistent repeat customers, businesses must introduce loyalty programmes.
4.  **Leverage Payment Offers:** To maximise revenue from the high-potential youth segment, implement youth-focused digital payment offers.
