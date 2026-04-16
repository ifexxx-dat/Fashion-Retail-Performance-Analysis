Fashion Retail Performance Dashboard (2024-2025)

Author: Okoli Ifechukwu Chinwe

Tools Used: Microsoft Excel (Power Query, Data Modeling, Pivot Tables, Advanced Formatting)

Project Objective

The goal of this project was to transform raw, unstructured transactional data from major fashion brands (Zara, H&M, Uniqlo, etc.) into an interactive, app-style executive dashboard. Rather than just showing sales volume, this tool was designed to highlight the "Why" behind the numbers specifically correlating revenue with product return rates and customer sentiment.

The Tech Stack & Process

This project was built entirely in Excel, but it relies on modern data practices to ensure the dashboard is dynamic and scalable, not just statically pasted data.

1. Data Ingestion & Cleaning (Power Query)

The Hurdle: The raw dataset was messy. Dates were formatted inconsistently, and the product categories lacked the grouping necessary for high-level seasonal analysis.

The Solution: Instead of using volatile cell formulas (like nested IFs or Text-to-Columns), I utilized Power Query to build a robust ETL pipeline.

• Standardized data types across all columns.
• Extracted date elements (Month, Year) to create custom "Season" and "Trend" columns.
• Built the logic so that any new data added to the source file can be cleaned instantly with a single Refresh click.

2. Data Aggregation
   
The Process: Loaded the cleaned data into the Excel Data Model. I built dedicated Pivot Tables for each specific Key Performance Indicator (KPI) to ensure the visuals wouldn't break when filtered.

• Created core metrics: Net Revenue, Average Transaction Value (ATV), Return Rate, and Total Orders.

3. UI/UX & Dashboard Design
   
The Hurdle: Standard Excel dashboards often look like... Excel. They are grid-heavy and visually cluttered. I wanted this to feel like a modern software interface.

The Solution: * Sidebar Navigation: Created a distinct left-hand navigation pane using a custom green palette to separate controls from data.

• Custom Interactive Slicers: Default Excel slicers broke the design. I reverse-engineered the Slicer Styles, stripping out the default borders, modifying the Whole Slicer background to be transparent, and changing the layout from lists to horizontal Buttons.

• Layering & Depth: Used borderless shapes with subtle outer drop-shadows beneath transparent charts to create a modern Card UI effect.

Key Business Insights

Connecting the slicers to the report revealed several actionable insights for a hypothetical merchandising team:

1. The Volume Trap: While brands like Zara drive the highest overall revenue, they also generate the highest volume of returns. High sales do not equal high efficiency.
   
2. Drivers of Returns: The Top Drivers visualization proved that Sizing Issues and Changed Mind outpaced Quality/Damage defects. Recommendation: The business needs to invest in better online sizing guides, not necessarily change manufacturers.
   
3. Category Weight: Outerwear and Shoes command the largest share of revenue, indicating where marketing spend should be focused leading into Q4.
   
Lessons Learned

This project was a masterclass in pushing Excel beyond its default capabilities. It reinforced that data preparation is 80% of the work. Using Power Query saved hours of manual formatting, and fighting through the strict visual formatting of Excel objects taught me the importance of patience in UI design.

Moving forward, I plan to integrate these cleaned datasets into a SQL database to query deeper insights before visualizing them in Power BI.
