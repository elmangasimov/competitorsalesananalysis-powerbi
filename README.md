Competitor Sales Analysis: Report Explained
A plain-language walkthrough of the Power BI report Competitor_Sales_Analysis.pbix.
What this report does
This report compares the sales of one company, Sintec, with 13 competitors that sell similar products. It answers three questions: how much is Sintec selling, is it growing, and what share of the market does it hold?
The data behind it
There is one big table of sales: about 914,000 rows, each with a product, date, ZIP code, units sold and revenue. It covers 2019-2021 and about $363M in total revenue. Smaller lookup tables describe each product (category, segment, price), each manufacturer (name and logo) and each location (city, state, country). Sales are linked to these so you can slice revenue by any of them. Sales cover six countries: USA, Canada, Mexico, Germany, Japan and Nigeria.
The four calculations
• PY Sales is revenue in the same period last year.
• % Growth is this period's revenue compared with last year's, as a percentage.
• Sintec Revenue is revenue from Sintec's products only.
• Sintec Market Share is Sintec's revenue divided by total revenue, so it shows Sintec's slice of the pie.
Page 1: Competitor Sales Analysis
This is the main dashboard.
• Logo and date slicers: Clicking a manufacturer's logo or picking a date range filters everything on the page.
• Gauge: Shows current revenue against last year's, so you can see whether you are ahead or behind.
• Market share card: Shows Sintec's share.
• Pie chart: Splits revenue by country.
• Line chart: Shows revenue over time. You can drill from year down to quarter, month and day, and hovering shows growth.
• Table: Lists revenue, last year's revenue and growth by product category, then segment, then individual product.
• Bookmark buttons: Jump to saved views, such as 2021 month-by-month revenue, revenue by category for the USA, and Sintec revenue by country.
Page 2: Insights
This page opens when you right-click a country on Page 1, already filtered to that country.
• Summary cards: Show total revenue, growth and last year's sales.
• Decomposition tree: Breaks revenue down step by step by category, segment and product, so you can see where the money comes from.
• Key influencers: An AI visual that finds which factors (manufacturer, time period, product type) are most associated with higher revenue.
