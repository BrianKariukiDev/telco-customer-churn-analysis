# Telco Customer Churn Analysis

## Project Overview

This project analyzes customer churn for a telecommunications company using the Telco Customer Churn dataset.

The objective is to identify customer segments associated with higher churn and provide data-driven recommendations that can support customer retention strategies.

## Business Problem

Customer churn can negatively affect recurring revenue and increase customer acquisition costs. The analysis investigates customer demographics, tenure, contracts, services, payment methods, and billing characteristics to identify high-risk customer segments.

## Dataset

The dataset contains:

* 7,043 customers
* 21 variables
* Customer demographic information
* Account and tenure information
* Service subscriptions
* Contract information
* Payment methods
* Monthly and total charges
* Customer churn status

## Tools & Technologies

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn

## Data Preparation

The dataset was inspected for:

* Number of rows and columns
* Data types
* Missing values
* Duplicate records
* Summary statistics

The `TotalCharges` field was converted from text to a numerical format. Eleven blank values were identified and handled appropriately.

After cleaning, the dataset contained no missing values and no duplicate records.

## Analysis Performed

The analysis investigated:

1. Customer demographics
2. Overall churn
3. Contract type and churn
4. Customer tenure and churn
5. Internet service and churn
6. Technical support and churn
7. Payment method and churn
8. Monthly charges and churn
9. Correlations between numerical variables

## Key Findings

### Contract Type

Month-to-month customers had a churn rate of **42.71%**, compared with **11.27%** for one-year contracts and **2.83%** for two-year contracts.

### Payment Method

Customers using electronic checks had the highest churn rate at **45.29%**.

### Internet Service

Fiber-optic customers had a churn rate of **41.89%**, compared with **18.96%** for DSL customers.

### Technical Support

Customers without technical support had a churn rate of **41.64%**, compared with **15.17%** among customers with technical support.

### Tenure

Customers who churned had an average tenure of **17.98 months**, compared with **37.57 months** among customers who stayed.

### Monthly Charges

The median monthly charge was **$79.65** among churned customers compared with **$64.43** among customers who stayed.

## Business Recommendations

1. Encourage month-to-month customers to adopt longer-term contracts through targeted incentives.
2. Strengthen onboarding and engagement for customers during their early tenure.
3. Investigate pricing, service quality and customer experience among fiber-optic customers.
4. Investigate the high churn rate among electronic-check users and encourage suitable alternative payment methods.
5. Increase awareness and adoption of technical-support services.

## Project Deliverables

* Jupyter Notebook containing the analysis
* Dataset Inspection Report
* Business Understanding Report
* Business Presentation

## Conclusion

The analysis identified substantial differences in churn across customer segments. Month-to-month contracts, electronic-check payments, fiber-optic service, lack of technical support, and shorter customer tenure were associated with higher churn.

These findings can help management prioritize customer retention initiatives and develop more targeted strategies rather than applying a uniform approach to the entire customer base.
