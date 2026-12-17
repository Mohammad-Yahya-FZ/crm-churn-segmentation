# crm-churn-segmentation
# Customer Churn & Segmentation for a CRM (Telco dataset)

**Business question:** Which customers are likely to leave, why, and which retention action fits which customer group?

I worked on this as a small analyst project: first the business questions, then data cleaning, analysis, segmentation and a churn model, and finally recommendations for a marketing team.

**Tools:** Python, Pandas, Seaborn, scikit-learn (K-Means, logistic regression), Google Colab
**Data:** IBM Telco Customer Churn sample dataset (7,043 customers, 21 columns)
**Notebook:** see `churn_project.ipynb` in this repository

## 1. Business questions
1. Do men and women churn at different rates?
2. Do churners pay a different monthly charge than customers who stay?
3. Do customers with a short tenure churn more than long-term customers?
4. Which contract type has the highest churn rate?

## 2. Data and cleaning
- `TotalCharges` was stored as text. I converted it to numbers.
- 11 rows were blank. All of them have tenure 0 (new customers who have not paid yet), so I set them to 0.
- I turned `Churn` (Yes/No) into a 0/1 column. Overall churn rate: **26.5%**.
- I created `NumAddons`, the number of add-on services per customer.

## 3. Findings
| Question | Result |
|---|---|
| Contract type | Churn: month-to-month 42.7%, one year 11.3%, two years 2.8% |
| Gender | Women 26.9%, men 26.2%: no meaningful difference |
| Monthly charge | Churners pay 74.44 on average, customers who stay 61.27 |
| Tenure | Churn is 52.9% in months 0-6 and 9.5% after 48 months |

The first months are the most critical. The monthly charge result is an association, not proof that price causes churn.

## 4. Customer segments
I used K-Means on tenure, monthly charges and number of add-ons (scaled).

| Segment | Customers | Avg. tenure (months) | Avg. monthly charge | Churn |
|---|---|---|---|---|
| New high-spend, at risk | 2,373 | 15.1 | 77.6 | 47% |
| New low-spend | 1,521 | 10.2 | 29.6 | 24% |
| Loyal high-value | 2,158 | 56.9 | 90.6 | 15% |
| Loyal low-spend | 991 | 54.5 | 31.8 | 4% |

I chose k=4 for interpretability. Silhouette scores for k=2 to 6 were similar (0.36-0.41), so the segments are a practical grouping, not sharply separated clusters.

## 5. Churn model
Logistic regression with a 75/25 train/test split and class weights (churners are about a quarter of the customers).

| Metric | Result |
|---|---|
| ROC-AUC | 0.846 |
| Precision | 0.517 |
| Recall | 0.794 |

- The 20% of customers with the highest predicted risk contain **50.3% of all leavers**.
- Clearest signals: tenure and contract length protect against churn; fiber-optic internet pushes toward it. Monthly and total charges overlap with tenure and services, so their individual coefficients should not be over-interpreted.

## 6. Recommendations
1. **Focus on "new high-spend, at risk" first:** highest churn (47%) and the largest group.
2. **Offer month-to-month customers an upgrade** to a longer contract, since longer contracts churn far less.
3. **Start retention contact within the first six months**, when churn is highest.

## 7. Limits
- Sample data: the findings show associations, not causes.
- No purchase dates, so a classic RFM analysis was not possible.
- The segments are not sharply separated.
- The model was not tuned further, and the risk threshold was not set from the cost of an offer versus the value of a customer.

## Run it yourself
Open the notebook in Google Colab and select **Runtime → Run all**.
