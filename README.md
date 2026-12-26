# Sales Performance Dashboard | Power BI

## Project Overview
An interactive **Sales Performance Dashboard** built in Power BI Desktop to transform raw transactional data into clear, actionable business insights. The report tracks key KPIs, monthly sales trends, and state-wise performance with dynamic filtering to support data-driven decision-making.

## Dashboard Preview

### View 1: Overall Summary
![Dashboard View 1](./Dashboard1.png)

### View 2: Regional & Trend Analysis
![Dashboard View 2](./Dashboard2.png)

### View 3: Detailed Breakdown
![Dashboard View 3](./Dashboard3.png)

## Key Features
* **KPI Summary Cards:** Clean callout cards displaying exact figures for core metrics such as total quantity sold and overall sales performance.
* **Interactive State Slicer:** Dropdown filter enabling quick regional drill-downs across all visuals on the canvas.
* **Monthly Trend Analysis:** Bar chart comparing performance across months to spot seasonality and peak sales periods.
* **Data Cleaning & Transformation:** Standardized text-formatted dates (`DD-MM-YYYY`) into proper date types using Power Query Editor for accurate time-based analysis.

## Tech Stack
* **Power BI Desktop** — Data modeling, interactive visualization, and dashboard design
* **Power Query** — Data cleaning, type conversion, and preprocessing
* **DAX** — Calculated measures and KPI formatting

## Repository Structure
```text
├── dashboard.pbix       # Main Power BI Desktop report file
├── Orders.csv           # Orders dataset used for analysis
├── details.csv          # Additional order details dataset
├── Dashboard1.png       # Screenshot 1
├── Dashboard2.png       # Screenshot 2
├── Dashboard3.png       # Screenshot 3
└── README.md            # Project documentation
