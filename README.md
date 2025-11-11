🚗 Uber Data Analysis Dashboard (Power BI)
📊 Project Overview

This project involves analyzing Uber trip data using Power BI to uncover insights into ride demand, revenue patterns, customer behavior, and time-based trends.
The dashboard provides an interactive and dynamic view of data to support business decision-making and operational improvements.

🧾 Dataset

File: uber.xlsx
The dataset contains records of Uber rides, including details such as:

Date/Time: Trip start and end times

Category: Ride type (UberX, UberPool, etc.)

Purpose: Business or personal trip

Distance (Miles): Distance covered per trip

Start and End Location: Pickup and drop-off points

Price ($): Fare charged per trip

🎯 Objectives

The main goals of this project are to:

Analyze trip demand patterns over time (daily, weekly, monthly).

Identify top-performing locations for rides.

Examine business vs personal usage.

Evaluate average fare, total revenue, and distance insights.

Provide a visually engaging dashboard for management reporting.

🛠 Tools & Technologies

Power BI – Data cleaning, modeling, and dashboard design

Excel – Data source

DAX (Data Analysis Expressions) – For calculated measures and KPIs

🧩 Dashboard Features

Interactive Filters: By date, purpose, and category

KPIs: Total Trips, Total Distance, Total Fare, Average Fare per Mile

Visuals:

Line chart – Trips trend over time

Donut chart – Trip purpose share

Map – Ride distribution across locations

Bar chart – Revenue by category

Cards – Key performance indicators

📈 Insights Derived

Business rides peak during weekdays, while personal rides increase on weekends.

UberX and UberPool are the most frequently used ride types.

Downtown and airport routes generate the highest trip frequency.

Average revenue per trip increases with trip distance.

🧮 Key DAX Measures
Total Fare = SUM(Uber[Price ($)])
Total Trips = COUNTROWS(Uber)
Average Fare per Mile = DIVIDE(SUM(Uber[Price ($)]), SUM(Uber[Distance (Miles)]))
Business Trips % = DIVIDE(CALCULATE(COUNTROWS(Uber), Uber[Purpose] = "Business"), [Total Trips])

📂 File Structure
Uber-PowerBI-Project/
│
├── uber.xlsx          # Source dataset
├── uber.pbix          # Power BI dashboard
└── README.md          # Project documentation

🚀 How to Use

Download both uber.pbix and uber.xlsx.

Open uber.pbix in Power BI Desktop.

Update the data source path to your local file location if needed.

Explore the dashboard visuals interactively.

📢 Conclusion

This Uber Power BI dashboard helps analyze key performance indicators, optimize routes, and understand customer trip behavior for data-driven decision-making.
