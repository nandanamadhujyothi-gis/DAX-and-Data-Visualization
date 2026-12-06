# Power BI Data Analysis -- DAX and Data Visualization

## Project Overview

This project focuses on exploring datasets, performing basic data transformations, creating visualisations, and applying DAX calculations using Microsoft Power BI.

The assignment covers five tasks involving data visualisation, calculated columns, measures, and KPI cards to understand and present information effectively.

## Tools Used

- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- Excel and CSV datasets

## Question 1: Clustered Column Chart – Country-wise Order Placements

Objective: Identify the countries with the highest number of order placements.

Dataset: Amazingcart.xlsx – ListOfOrders table
Steps Performed:

1. Imported the Amazingcart.xlsx dataset into Power BI.
2. Selected the `ListOfOrders` table.
3. Added a Clustered Column Chart visual.
4. Placed `Country` on the X-axis.
5. Placed `Order ID` on the Y-axis and changed its aggregation to Count.
6. Added the chart title: *Country-wise Distribution of Order Placements*.

Thus, Created a column chart to compare the number of orders placed across different countries.

## Question 2: Line Chart – Daily Count of Orders

Objective: Visualise the number of orders received on each date.

Dataset: Customer_Data.xlsx – Customer Data table

Data Preparation:

1. Imported the Customer_Data.xlsx dataset.
2. Opened Power Query Editor using Transform Data.
3. Removed the first two rows.
4. Promoted the first row as column headers.
5. Changed the Date column data type to Date.
6. Applied the transformations using Close & Apply.

Visualisation Steps:

1. Added a Line Chart visual.
2. Placed `Date` on the X-axis.
3. Placed `Order ID` on the Y-axis.
4. Changed the aggregation of Order ID to Count.
5. Added the chart title: *Daily Count of Orders Received*.

Thus, Created a line chart showing the daily distribution of received orders.

## Question 3: Pie Chart – Distribution of Employee Layoffs by Location

Objective: Identify the distribution of employee layoffs across different locations.
Dataset: Employee_Layoffs.csv

Steps Performed:

1. Imported the Employee_Layoffs.csv dataset using the Text/CSV option.
2. Added a Pie Chart visual.
3. Placed `Location` in the Legend field.
4. Placed `Total_Laid_Off` in the Values field.
5. Set the aggregation to Sum.
6. Added the chart title: *Distribution of Employee Layoffs by Location*.
7. Enabled category and percentage data labels.

Thus, Created a pie chart to represent the distribution of employee layoffs by location.

## Question 4: Calculated Column – Total Price

Objective: Create a calculated column by multiplying Quantity by Price Per Unit.
Dataset: Customer Data table

Steps Performed:

1. Selected the Customer Data table.
2. Opened Table Tools and selected New Column.
3. Created a calculated column using a DAX expression to multiply Quantity by Price Per Unit.
4. Named the new column `Total Price (Calculated)`.
5. Compared the calculated values with the existing Total Price column.

**DAX Concept Used:**

Calculated Column

- Created a new column containing row-wise calculated total prices and compared the results with the original Total Price values.

## Question 5: Creating DAX Measures and Card Visualisations

Objective: Perform basic aggregations and statistical calculations using DAX measures.
Dataset: Customer Data table

### Measures Created

1. Total Quantity
2. Total Rows
3. Valid Records
4. Missing Values
5. Minimum Quantity
6. Maximum Quantity

### Visualisation of Measures

1. Created Card visuals in Report View.
2. Added each measure to the Value field of a separate Card.
3. Displayed the calculated results using six individual Cards.
4. Arranged the Cards on the report canvas for a clear overview.
