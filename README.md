# Financial Dashboard 

An interactive Financial Dashboard built using Power BI to analyze and monitor key financial metrics such as Revenue, Gross Profit, EBITDA, Cash Flow, Budget vs Actuals, and Aging Analysis. The dashboard provides dynamic filtering, drill-down analysis, and business insights to support effective financial decision-making.

## Project Overview
This project was created as part of a financial case study to design a monthly-level interactive dashboard for monitoring business financial health. The dashboard integrates multiple datasets and presents insights through KPI cards, charts, slicers, and drill-down functionality.

## Tools & Technologies Used
- Power BI
- DAX (Data Analysis Expressions)
- Excel / CSV
- Data Modeling
- Data Cleaning & Transformation

## Dataset Includes
- Monthly P&L Data
- Revenue & Budget Data
- Cash Flow Data
- Product/Service Sales Data
- Region-wise Performance
- Receivables & Payables Aging Data

## Dashboard Features

### KPI Cards

### Interactive Visuals

### Slicers & Filters

### Drill-Down Functionality

## Key Insights
- Tracks business revenue and profitability trends over time
- Compares actual revenue against planned budgets
- Identifies top-performing products and regions
- Monitors receivables/payables aging risks
- Provides cash flow movement visibility

## DAX Measures Used

Total_Revenue = SUM('Data'[Revenue])

Gross_Margin % = DIVIDE([Gross_Profit], [Total_Revenue], 0)

EBITDA % = DIVIDE([Total_EBITDA], [Total_Revenue], 0)

Net_Cash = SUM('Data'[Cash Inflows]) - SUM('Data'[Cash Outflows])

## Dashboard 


<img width="1122" height="788" alt="Finance_Dashboard_Screenshot" src="https://github.com/user-attachments/assets/0e1be899-2bd2-4579-b9d3-4c3e40c0b1af" />




## Project Files
- Financial_Dashboard.pbix
- Financial_Dashboard_Documentation.docx
- Financial-Dashboard-Documentation.pptx
- Dashboard Screenshots
- Dataset CSV File

## How to Use
1. Download the .pbix file
2. Open in Power BI Desktop
3. Refresh dataset if required
4. Use slicers and drill-downs for interactive analysis

## Project Outcome
This dashboard helps businesses:
- Monitor financial performance efficiently
- Improve strategic decision-making
- Analyze trends and variances quickly
- Gain interactive insights through visualization

## Author
Shivani Bhatt
Data Analyst | Power BI Enthusiast | Python & AI Learner

GitHub: https://github.com/SHIVANI986
Linkedin: www.linkedin.com/in/shivanibhatt13
## Conclusion
This Financial Dashboard combines KPIs, charts, slicers, and drill-down features into a single interactive platform, enabling quick analysis and meaningful financial insights for better business decisions.
