# E-Commerce Sales Analysis

## Project Overview
This project analyzes retail sales and profit data using Python, Pandas, and Plotly. The objective is to understand monthly sales performance, product category and sub-category performance, customer segment behaviour, and profitability. The analysis uses tables and interactive visualizations to identify useful business insights.

## Business Problem
Retail and e-commerce businesses generate large amounts of order data. They need to understand how sales and profit change over time, which products perform well, and which customer segments contribute most to business performance.

This project explores a Sample Superstore dataset to answer key business questions and support data-driven decisions related to sales, product performance, and profitability.

## 📂 Project Workflow

# 1. Business Understanding
Defined business questions to analyze monthly sales, sales by product category and sub-category, monthly profit, profit by category and sub-category, customer segment performance, and the sales-to-profit ratio.

# 2. Data Loading and Inspection
Loaded the Sample Superstore CSV dataset into a Jupyter Notebook using Pandas. Reviewed the first records, dataset structure, descriptive statistics, column data types, and missing-value information.

# 3. Data Preparation
Converted the Order Date and Ship Date columns into datetime format. Created additional Order Month, Order Year, and Order Day of Week columns to support time-based analysis.

# 4. Exploratory Data Analysis (EDA)
Used descriptive statistics and Pandas group-by operations to examine sales, profit, quantity, discount, product categories, sub-categories, and customer segments.

# 5. Sales and Profit Analysis
Analyzed monthly sales and profit, compared sales and profit across product categories and sub-categories, and evaluated sales and profit for each customer segment.

# 6. Data Visualization
Created interactive charts using Plotly, including line charts, bar charts, and donut/pie charts. Used visualizations to compare performance and identify the highest- and lowest-performing areas.

# 7. Insights and Reporting
Summarized the results of the seven business questions and interpreted the findings from a business perspective.

## Tools Used
- Python
- Jupyter Notebook
- Anaconda Navigator
- Pandas
- Plotly Express
- Plotly Graph Objects
- Plotly I/O
- Plotly Colors
- Data Cleaning and Preparation
- Exploratory Data Analysis (EDA)
- Data Visualization

## Data Preparation
- Loaded the Sample Superstore dataset from a CSV file using `pandas.read_csv()`.
- Inspected the dataset using functions such as `head()`, `describe()`, and `info()`.
- Checked the dataset structure and missing-value information.
- The transcript reports 9,994 records and 21 columns, with no missing values identified during the initial inspection.
- Converted `Order Date` and `Ship Date` from object data types to datetime.
- Extracted `Order Month` and `Order Year` from `Order Date`.
- Created an `Order Day of Week` field using the order date to support date-based analysis.

## Analysis
The project addresses the following business questions:

1. **Monthly Sales Analysis**
   - Aggregated sales by order month.
   - Compared monthly sales using a line chart.
   - Identified November as the month with the highest sales and January as the month with the lowest sales.

2. **Sales by Product Category**
   - Grouped sales by category.
   - Compared Furniture, Office Supplies, and Technology using a donut chart.
   - Technology recorded the highest sales, followed by Furniture and Office Supplies.

3. **Sales by Sub-Category**
   - Aggregated sales by product sub-category.
   - Used a bar chart to compare sub-category performance.
   - Phones recorded the highest sales among the sub-categories discussed in the video.

4. **Monthly Profit Analysis**
   - Aggregated profit by order month.
   - Compared monthly profit using a line chart.
   - December recorded the highest profit, while January recorded the lowest profit.

5. **Profit by Category and Sub-Category**
   - Compared total profit across product categories and sub-categories.
   - Technology contributed the highest profit by category, followed by Office Supplies and Furniture.
   - Copiers recorded the highest profit among the sub-categories discussed.
   - Tables showed negative profit in the analysis.

6. **Sales and Profit by Customer Segment**
   - Aggregated both sales and profit by customer segment.
   - Compared Consumer, Corporate, and Home Office segments using visualizations.
   - Consumer customers contributed the highest sales and profit, followed by Corporate and Home Office.

7. **Sales-to-Profit Ratio**
   - Calculated the sales-to-profit ratio for each customer segment using total sales divided by total profit.
   - The ratios reported in the video were approximately:
     - Consumer: 8.6
     - Corporate: 7.6
     - Home Office: 7.1

## Key Insights
- November had the highest monthly sales, while January had the lowest.
- Technology was the leading product category by sales, followed by Furniture and Office Supplies.
- Phones recorded the highest sales among the sub-categories highlighted in the analysis.
- December had the highest monthly profit, while January had the lowest.
- Technology generated the highest profit by category. Office Supplies ranked ahead of Furniture in profit, even though Furniture had higher sales than Office Supplies.
- Copiers generated the highest profit among the sub-categories highlighted, while Tables showed a negative profit.
- The Consumer segment contributed the highest sales and profit, followed by Corporate and Home Office.
- The Consumer segment had the highest sales-to-profit ratio (approximately 8.6), followed by Corporate (7.6) and Home Office (7.1).

## Business Recommendations
- Review monthly sales trends and plan campaigns and inventory around periods of stronger and weaker sales.
- Continue monitoring Technology products because the category leads in both sales and profit in the analysis.
- Evaluate the profitability of Furniture products rather than relying on sales volume alone.
- Review the cost, pricing, and discount strategy for sub-categories with low or negative profit, especially Tables.
- Study the performance of Copiers and other profitable sub-categories when planning product-level strategies.
- Prioritize customer retention and relevant offers for the Consumer segment, while evaluating opportunities to grow Corporate and Home Office sales.
- Use both sales and profit metrics when making product and customer-segment decisions.

## How to Access
1. Open this GitHub repository.
2. Download the project files, including the Sample Superstore CSV dataset and Jupyter Notebook, if they are available in the repository.
3. Install Python and Jupyter Notebook. Anaconda Navigator can be used to launch Jupyter Notebook.
4. Install the required libraries:
   ```bash
   pip install pandas plotly
   ```
5. Place the CSV dataset in the notebook's working directory, or update the file path in the notebook.
6. Open and run the Jupyter Notebook cells in sequence.
7. Review the analysis tables and interactive Plotly visualizations.

## Conclusion
This project demonstrates how Python, Pandas, and Plotly can be used to analyze retail sales and profitability. By examining monthly trends, product categories, sub-categories, and customer segments, the analysis identifies areas of strong performance as well as products that may require further review. The findings can help businesses make more informed decisions about sales planning, product strategy, and customer-focused activities.

## Author
Kanumuri Venkata Sai Varma

GitHub: https://github.com/Varma1369

LinkedIn: https://www.linkedin.com/in/venkata-sai-varma-kanumuri-29b254274
