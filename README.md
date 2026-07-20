# Coffee Haven: Omnichannel Sales & Loyalty Analysis

## Overview
This project analyses the sales performance and customer behavior for "Coffee Haven," an "imaginary" retail coffee chain operating both physical Point of Sale (POS) locations and an online delivery platform. By merging and analyzing transactional, product, and customer data, this analysis uncovers peak purchasing trends, location profitability, and the revenue impact of the brand's loyalty program.

## Technologies used
* **Language:** Python
* **Libraries:** pandas, matplotlib, seaborn
* **Techniques:** Relational data merging, datetime manipulation, regex string cleaning, data normalization, categorical analysis.

## Process & Methodology
1. **Data Cleaning & Wrangling:** Combined 7 distinct CSV datasets containing relational data (transactions, products, customers, and loyalty points). Standardized columns, formatted datetime objects, and created categorical flags to differentiate between Online and POS channels. 
2. **Text Processing:** Utilized Regular Expressions (Regex) to clean product names (removing size modifiers) for accurate aggregate comparisons.
3. **Exploratory Data Analysis & Data Visualization:** Grouped and aggregated data to compare sales frequencies across hours, days, and months, applying normalization to ensure fair comparisons between datasets with different time spans. Created multiple visualizations using Matplotlib and Seaborn to compare sales trends, product performance, store performance, and loyalty behaviour.
4. **Feature engineering:** Deriving Hour, Day, Month, Online/POS flag for more advanced analysis.

## Key Findings

### 1. Sales Channels & Timing
* **Peak Hours:** Online orders peak during traditional commute and lunch hours (8:00 AM and 1:00 PM), while POS transactions, interestingly enough, have early traffic hours (4:00 AM and 11:00 AM). This pattern could tell us that the store serves customers working early-morning or night shifts
* **Channel Volume:** When normalized for fair comparison, the online platform generated a higher daily transaction frequency than physical stores on 16 out of 31 days in March.

### 2. Product Performance
* **Top Revenue Drivers:** Tumblers, Coffee Beans, Green Tea, Wraps, and Black Tea.
* **Category Breakdown:** Online sales outperformed POS across all major categories (Food, Merchandise, Tea, Coffee). While Medium and Small sizes generate similar total revenue to Large sizes, Large items are sold most frequently. Items like Mocha, Latte, and Cake were among the lowest-selling products, making them good candidates for future promotions to include them or for further investigation.

### 3. Location Profitability
* **Online Dominance:** The online delivery channel significantly outperforms all physical locations in revenue. 
* **Physical Stores:** Store 1 is the most profitable physical location. Store 5 generated noticeably lower sales than the other stores, suggesting there may be opportunities to improve its performance.

### 4. Loyalty Program Impact
* **Revenue Generation:** Loyalty members generate nearly double the total revenue of non-members across both Online and POS channels.
* **Customer Behavior:** While non-members have a slightly higher average spend per transaction, loyalty members drive significantly more value through high visit frequency (1,919 POS transactions vs. 1,073 for non-members). Loyalty members also heavily utilize Web, Mobile App, and Click-and-Collect channels.