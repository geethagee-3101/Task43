# E-Commerce Customer Segmentation (RFM Analysis)

## 1. Introduction
Customer segmentation divides customers into meaningful groups based on their purchasing behaviour. This project uses RFM analysis (Recency, Frequency and Monetary value) to understand customer activity and support targeted marketing decisions.

## 2. Objective
- Analyse real e-commerce transaction data.
- Calculate RFM measures and scores for each customer.
- Identify meaningful customer segments.
- Apply K-Means clustering to explore customer groups.
- Prepare visualizations and marketing recommendations.

## 3. Dataset
The project uses the UCI Online Retail dataset, containing 541,909 transaction records from a UK-based online retailer between 1 December 2010 and 9 December 2011.

It includes invoice number, product code, description, quantity, invoice date, unit price, customer ID and country.

## 4. Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Microsoft Excel
- Power BI

## 5. Methodology

### 5.1 Data Cleaning
- Remove duplicate records.
- Remove missing customer IDs and invalid records.
- Exclude cancelled invoices.
- Remove non-positive quantities and prices.
- Calculate revenue using Quantity × UnitPrice.

### 5.2 RFM Calculation
- Recency: Days since the customer's last purchase.
- Frequency: Number of distinct invoices per customer.
- Monetary: Total amount spent by each customer.

### 5.3 RFM Scoring and Segmentation
Each RFM measure is scored from 1 to 5 using quintiles. Lower Recency receives a higher score, while higher Frequency and Monetary values receive higher scores.

Customers are grouped into segments such as:
- Champions
- Loyal Customers
- New Customers
- At-Risk
- Lost
- Potential Loyalists
- Needs Attention

### 5.4 K-Means Clustering
K-Means clustering is applied using four clusters. RFM values are log-transformed and standardized before clustering.

Cluster profiles are analysed to understand customer purchasing behaviour.

## 6. Deliverables
- Customer-level RFM score table.
- Customer segment summary.
- K-Means cluster summary.
- Excel analysis workbook.
- Customer segmentation charts.
- Business recommendation report.

## 7. Business Recommendations
- Champions: Provide VIP rewards and referral benefits.
- Loyal Customers: Offer loyalty points and personalized offers.
- New Customers: Encourage repeat purchases through welcome offers.
- At-Risk: Send personalized win-back campaigns.
- Lost: Try low-cost reactivation campaigns.

## 8. Conclusion
This project converts transaction-level data into meaningful customer insights using RFM analysis and K-Means clustering.

The results help businesses understand customer behaviour, identify valuable customers and plan targeted marketing campaigns.

## 9. Dataset Reference
Chen, D. (2015). Online Retail Dataset. UCI Machine Learning Repository.
https://doi.org/10.24432/C5BW33

License: CC BY 4.0.
