# Housing Estate Sales Analysis & Interactive Dashboard

An end-to-end data analytics project exploring real estate sales performance, inventory status, and price retention using Power BI.

![Dashboard Page]  

https://github.com/user-attachments/assets/039c240a-791f-45fa-a53f-77f01cccc6cb


---

## Executive Summary
This project analyzes real estate portfolio metrics across key locations, evaluating average sales velocity, property status (Available, Sold, Pending), and pricing efficiency. 

As a beginner, this project helped me realize that data analysis isn't just about cleaning numbers or writing queries—it's about giving data meaning and translating raw metrics into actionable visual stories.

---

## Tool Evolution & Workflow Choice
Initially, the plan was to clean the raw data in **Microsoft Excel** and run exploratory queries using **SQL**. However, to streamline the workflow and leverage an all-in-one unified environment, I chose to perform the data transformation, data modeling, DAX calculations, and interactive visual design entirely within **Power BI Desktop**.

---

## Key Features of the Dashboard
- **Interactive Visual Cross-Filtering:** Dynamic drill-downs across tables, bar charts, and pie charts.
- **Synced Slicers:** Seamless filtering by **Listing Date** and **Location** across all report pages.
- **Custom Navigation & Pop-ups:** Page-switching buttons (**Home** and **Action**) combined with bookmark-driven insight pop-ups (**`i` icon**).
- **Layout Locking:** Canvas elements locked to ensure layout stability while maintaining full interaction.

---

## Dashboard Pages Overview

### Page 1: Home View (Overview & Inventory Metrics)
Tracks high-level KPIs including **Total Portfolio Value**, **Total Properties**, and **Average Sales Velocity**, alongside breaking down inventory by status (Available, Sold, Pending).

![Home Page]  <img width="1288" height="721" alt="real_estate 1" src="https://github.com/user-attachments/assets/7843350c-9b41-42b4-bea4-d1094adebd1c" />


### Page 2: Action View (Overdue Listings & Pricing Performance)
Focuses on operational decision-making, identifying overdue available listings, average days on market (DOM), and evaluating price variance against list price.

![Action Page]  <img width="1284" height="722" alt="real_estate 2" src="https://github.com/user-attachments/assets/702967bb-4585-4cfd-a3cb-bcbfd27c161e" />


---

## Repository Documentation
- [Data Transformation & Model Design](01_Data_Transformation.md)
- [Key Business Insights & Actionable Recommendations](02_Key_Insights.md)
