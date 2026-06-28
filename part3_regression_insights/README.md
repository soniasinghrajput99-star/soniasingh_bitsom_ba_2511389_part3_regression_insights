# Part 3

## Student Details
- Student Name: Sonia Singh
- Student ID: bitsom_ba_2511389
- Repository Name: `soniasingh_bitsom_ba_2511389_part2_kpi_experiment`

# Task 1: Dataset Understanding

1. Dependent Variable: monthly_profit
2. Potential Independent Variables: marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, region, store_type, month.

3. Numerical Variables: marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, customer_rating, monthly_sales, monthly_profit.

4. Categorical Variables: store_id, region, store_type, holiday_flag, month.

5. Variables needing transformation: month, region, store_type, marketing_spend (check skew), footfall (check outliers).

7. Variables not useful: store_id. Raw month should be transformed.

Here is a complete `README.md` you can directly use:

# Monthly Sales Regression Analysis

## Business Problem Summary

The objective of this analysis is to identify the factors that are most strongly associated with monthly store sales and determine which operational and marketing variables leadership should prioritize to improve business performance.

The business wants to understand whether marketing investment, customer traffic, inventory availability, and regional differences influence monthly sales. The findings will support data-driven decision-making for marketing, operations, inventory planning, and growth strategies.

---

## Dataset Description

The dataset contains monthly store-level observations including sales performance, marketing activities, customer traffic, inventory conditions, and regional information.

### Variables Included

| Variable                   | Description                                    |
| -------------------------- | ---------------------------------------------- |
| monthly_sales              | Total monthly sales revenue (Target Variable)  |
| marketing_spend            | Marketing expenditure for the store            |
| footfall                   | Number of customers visiting the store         |
| inventory_availability_pct | Percentage of inventory available for purchase |
| region                     | Store geographic region                        |

The dataset was reviewed and cleaned before analysis.

### Data Quality Checks Performed

* Missing value assessment
* Duplicate user/store ID checks
* Validation of binary values
* Outlier review for revenue variables
* Group distribution checks
* Dataset consistency verification

---

## Dependent and Independent Variables

### Dependent Variable (Y)

**monthly_sales**

This variable represents the business outcome the organization wants to understand and improve.

### Independent Variables (X)

* marketing_spend
* footfall
* inventory_availability_pct
* region

These variables were selected because they represent key operational and business drivers that may influence sales performance.

---

## Regression Approach

Three regression models were developed and compared.

### Model 1: Simple Regression (Marketing Spend)

Equation:

monthly_sales = 560777.35 + 2.129575 * marketing_spend

Purpose:

To measure the individual relationship between marketing investment and sales.

---

### Model 2: Simple Regression (Footfall)

Equation:

monthly_sales = 446410.58 + 35.68 * footfall

Purpose:

To measure the individual relationship between customer traffic and sales.

---

### Model 3: Multiple Regression

Equation:

monthly_sales = 131460.31 + (1.185914)*marketing_spend + (33.870421)*footfall + (2818.206779)*inventory_availability_pct + (10547.379633)*region_North + (21940.488281)*region_South + (17491.371573)*region_West

Purpose:

To evaluate the combined impact of marketing, customer traffic, inventory availability, and regional effects on sales performance.

---

## Dummy Variable Approach

The variable **Region** is categorical and cannot be used directly in regression analysis.

To include region in the model, dummy variables were created:

* Region_North
* Region_South
* Region_West

Each dummy variable takes:

* 1 = Store belongs to the region
* 0 = Otherwise

### Reference Category

**East Region** was used as the reference category and therefore excluded from the regression equation.

The coefficients for North, South, and West indicate differences in sales relative to East-region stores.

---

## Model Comparison Summary

| Model               | Variables Included                                                  | R²     |
| ------------------- | ------------------------------------------------------------------- | ------ |
| Simple Regression 1 | Marketing Spend                                                     | 0.1672 |
| Simple Regression 2 | Footfall                                                            | 0.7363 |
| Multiple Regression | Marketing Spend, Footfall, Inventory Availability %, Region Dummies | 0.8114 |

### Interpretation

* Marketing spend alone explains approximately 16.7% of sales variation.
* Footfall alone explains approximately 73.6% of sales variation.
* The multiple regression model explains approximately 81.1% of sales variation.

The multiple regression model provides the strongest explanatory power and the most complete business understanding.

---

## Final Model Selected

### Selected Model

**Multiple Regression Model**

### Reason for Selection

The multiple regression model was selected because:

* It achieved the highest R² value (0.8114).
* It incorporates multiple business drivers simultaneously.
* It provides a more realistic representation of how sales are influenced in practice.
* It supports more effective decision-making than any single-variable model.

The model identifies marketing spend, customer footfall, and inventory availability as the primary factors associated with monthly sales performance.

---

## Business Recommendation

### Key Findings

The factors most strongly associated with monthly sales are:

1. Customer Footfall
2. Marketing Spend
3. Inventory Availability Percentage

### Recommended Actions

#### Increase Customer Traffic

Customer footfall shows the strongest relationship with sales performance. Leadership should invest in initiatives that attract more customers to stores.

#### Optimize Marketing Investment

Marketing expenditure is positively associated with sales and should be continuously evaluated to maximize return on investment.

#### Improve Inventory Availability

Inventory shortages can prevent sales opportunities. Better forecasting and replenishment processes should be implemented to reduce stockouts.

#### Monitor Regional Differences

Regional effects should be used for monitoring and operational planning but should not be the primary basis for strategic decisions.

---

## Assumptions and Limitations

### Regression Assumptions

The analysis assumes:

* Linear relationships between predictors and sales.
* Independent observations.
* Consistent variance of residuals.
* No severe multicollinearity among predictors.
* Reliable measurement of variables.

### Limitations

* Important variables such as pricing, promotions, competition, and seasonality were not included.
* Historical relationships may change over time.
* Regional coefficients may capture factors not directly measured in the dataset.
* Regression identifies associations rather than definitive cause-and-effect relationships.

### Causation Warning

Regression analysis shows how variables move together but does not automatically prove that one variable causes another. Additional experimentation and business validation are required before making major strategic decisions.

---

## Screenshots Included

The submission includes screenshots demonstrating:

1. Dataset structure and preparation
2. Data cleaning checks
3. Dummy variable creation
4. Simple regression results (Marketing Spend)
5. Simple regression results (Footfall)
6. Multiple regression results
7. Regression coefficient outputs
8. Model comparison results
9. Final recommendation and business interpretation

