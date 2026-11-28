# Amazon-Sales-Data-Analysis
Amazon Product Sales Analysis
# Objective
Is free delivery associated with the number of units bought in the past month? The analysis also looks at coupons, discounts and review counts.
Dataset
Source: https://www.kaggle.com/datasets/shaanvishri/amazon-unclean-sales-data
Size after removing exact duplicates: 41,713 rows
Collection period: August 
Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy, statsmodels, scikit-learn, Jupyter Notebook
# Data Cleaning and Validation
Step
What was done
Listed price: "No Discount"
Where a current price was available, replaced the text with the current price (assumes no discount means both prices are equal)
Duplicates
Removed exact duplicate rows
Units bought
Converted text such as "100+ bought in past month" to numbers, including the K suffix
Selling price
Removed commas, converted to float, and renamed Current/discounted_price to Selling_price
Listed price
Removed commas, extracted the number and converted to numeric
Rating
Extracted the leading number from "x out of 5 stars" and treated 0 as missing
Variant price
Removed commas, extracted the first number and converted to numeric
Number of reviews
Removed commas before extracting and converting the number
Missing text
Filled sustainability_badges and buy_box_availability with "No information", and delivery_details with "Not available"
Best Seller
Yes only for the exact "Best Seller" badge, otherwise No
Free delivery
Yes if delivery details contain "FREE delivery", otherwise No (including unavailable details)
Coupon
Yes if the coupon text contains "with coupon", otherwise No (including missing values)
Delivery dates
Extracted standard and fastest delivery dates
# Discount=Listed_price - Selling_price (an amount, not a percentage)
Unused columns
Dropped product URL, image URL and the original badge and coupon columns
Collection time
Converted to datetime and derived calendar fields
Data quality issue: commas in numbers
The original review-count extraction stopped at the first comma, so 1,589 became 1. Removing commas first fixed this, including Indian-style grouping such as 1,19,218. After the fix, the review-count coefficient in the regression changed from negative to positive.
Analysis
# Exploratory data analysis
# OLS regression on units bought (raw and log scale), with standard errors clustered by product title
# Chi-square test of coupon status and Best Seller status
# Results
Free delivery, coupon, discount and reviews
Variable
Raw model (units)
Log model
Free delivery
-371 (p = 0.087)
about 8.3% lower (p = 0.435)
Coupon
-228 (p = 0.524)
about 77% higher (p = 0.008)
Discount (per currency unit)
-0.35 (p = 0.299)
not significant (p = 0.189)
Reviews
+118 per 1,000 reviews (p < 0.001)
about 26% higher per doubling, for large counts (p < 0.001)
Neither model found sufficient evidence, at the 5% level, of an association between free delivery and units bought.
The coupon result differed between the models. They differ in sales scale and in how review count enters (raw or log), so interpret it cautiously.
Log-model percentages refer to typical (geometric mean) units. Each estimate holds the other variables in that model fixed.
Neither model shown here includes Rating.
Both models use standard errors clustered by product title.
Coupon and Best Seller status
Best Seller status appeared in 0.36% of couponed rows (7 of 1,948) and 0.67% of non-couponed rows (268 of 39,765). The chi-square test (p = 0.094) found insufficient evidence of an association at the 5% level.
# Limitations
The data are observational, so the results do not show causation.
Values such as "100+" are thresholds. The analysis uses the lower number, not exact sales.
Many titles repeat. The regressions cluster by title, but the chi-square test assumes independent rows, so treat it as exploratory.
Units bought are highly skewed.
Product category is not controlled.
Rows with missing model variables are excluded. Selling price, needed for Discount, is missing for many rows, so the models may not represent all products.
Review counts may partly result from past sales.
A non-significant result does not prove there is no association.
Collection dates do not show when purchases happened, so they should not be read as sales trends.

Place the dataset where the notebook's file path expects it.
Open Amazon.ipynb and select Restart Kernel and Run Al
