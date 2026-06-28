# Model Equations

## 1. Simple Regression Models

### Model 1: Marketing Spend

Regression Equation

monthly_sales = 560777.35 + 2.129575 * marketing_spend

**Business Interpretation**

* β₀ (Intercept): Represents the estimated sales when marketing spend is zero.
* β₁ (Marketing Spend): Measures the expected change in sales for every additional unit invested in marketing.

Business Insight

Marketing investment has a positive relationship with sales, but the model explains only a limited portion of sales variation (R² = 0.1672). This indicates that marketing activities alone are not sufficient to accurately predict store sales. 

---

### Model 2: Footfall

Regression Equation

monthly_sales = 446410.58 + 35.68 * footfall

Business Interpretation

* β₀ (Intercept): Expected sales when customer footfall is zero.
* β₁ (Footfall): Represents the increase in sales associated with each additional customer visiting the store.

Business Insight

Customer footfall is a strong driver of sales and explains a substantial proportion of sales variation (R² = 0.7363). This suggests that attracting customers into stores has a significant impact on business performance. 

---

## 2. Multiple Regression Model

### Regression Equation

Sales = β₀ + β₁(Marketing Spend) + β₂(Footfall) + β₃(Inventory Availability %) + β₄(Region North) + β₅(Region South) + β₆(Region West)

monthly_sales = 131460.31 + (1.185914)*marketing_spend + (33.870421)*footfall + (2818.206779)*inventory_availability_pct + (10547.379633)*region_North + (21940.488281)*region_South + (17491.371573)*region_West

### Explanation of Coefficients

* β₀ (Intercept): Baseline expected sales for stores in the reference region when all numerical variables are zero.
* β₁ (Marketing Spend): Expected change in sales resulting from an increase in marketing expenditure while keeping other factors constant.
* β₂ (Footfall): Expected change in sales associated with an increase in customer visits while holding other variables constant.
* β₃ (Inventory Availability %): Measures the impact of product availability on sales. Higher inventory availability is expected to improve sales by reducing stockouts.
* β₄ (Region North): Difference in sales between North-region stores and the reference region.
* β₅ (Region South): Difference in sales between South-region stores and the reference region.
* β₆ (Region West): Difference in sales between West-region stores and the reference region.

---

## 3. Dummy Variables

The variable **Region** is categorical and was converted into dummy variables:

* Region North
* Region South
* Region West

Each dummy variable takes:

* Value = 1 if the store belongs to that region
* Value = 0 otherwise

### Reference Category

**East Region** is used as the reference category because it is omitted from the model.

Therefore:

* Region North coefficient compares North versus East.
* Region South coefficient compares South versus East.
* Region West coefficient compares West versus East.

---

## 4. Final Model Selected

**Selected Model:** Multiple Regression Model

The model includes:

* Marketing Spend
* Footfall
* Inventory Availability %
* Region Dummies (North, South, West)

The model achieved an **R² of 0.8114**, meaning it explains approximately **81.14% of the variation in sales performance**. 

---

## 5. Reason for Selecting the Final Model

The multiple regression model was selected because it provides the most complete view of the factors influencing sales and delivers the highest explanatory power among all tested models. 

### Business Reasons

1. More Accurate Sales Forecasting

   * Sales are influenced by multiple operational and marketing factors rather than a single variable.

2. Better Decision-Making

   * The model identifies the combined impact of marketing investment, customer traffic, inventory management, and regional differences.

3. Actionable Insights

   * Marketing teams can optimize campaign spending.
   * Store operations can focus on increasing footfall.
   * Supply chain teams can improve inventory availability.
   * Regional managers can evaluate location-specific performance.

4. Higher Predictive Strength

   * The model explains over 81% of sales variation, substantially outperforming the individual-variable models.

### Business Conclusion

The analysis indicates that sales performance is driven by a combination of customer traffic, marketing activity, inventory availability, and regional characteristics. Therefore, management should use the multiple regression model as the primary forecasting and planning tool because it provides the most reliable and actionable insights for business growth.
