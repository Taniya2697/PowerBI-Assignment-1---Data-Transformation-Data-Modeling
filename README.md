# PowerBI-Assignment-1---Data-Transformation-Data-Modeling

This project focuses on exploring e-commerce sales data using Microsoft Power BI. The objective is to import, transform, clean, merge, aggregate and model data to prepare it for further analysis.

Datasets used for analysis are 
1. List of Orders.csv
2. Order Details.csv
3. Sales target.csv

For Analysis I have imported the given files into Power Query Editor 

**Data Transformation**

1. Restricted the "List of Orders" table to only the first 500 rows by **Keep Top Rows**
2. Changed the data type of “Order Date” column in the “List of Orders” table to 'Date' data type.
3. Changed the data type of “Amount” and “Target” columns to ‘Fixed Decimal Number’.
4. Converted CustomerName into Proper Case to maintain consistent capitalization for each word
5. Combined City and State columns to create a new column named "Location" in the format City, State.
6. Created a custom column named "Profit Margin" using the formula [Profit] / ][Amount] and converted the data type to Fixed Decimal.
7. Created a Conditional Column named 'Profit Status' based on Profit values such as :
   Profit less than 0 – Loss
   Profit equal to 0 – Break-Even
   Profit greater than 0 – Profit

**Merging Data(Joins)**

1. Merged the "List of Orders" and "Order Details" tables into a new single table named "Orders Data" based on the "Order ID" relationship.
2. No missing values or errors were identified in the Orders Data table. Therefore, no missing value treatment was required."
3. Column Quality and duplicate checks were performed on the Orders Data table. All columns contained 100% valid values, with no errors or empty values.               No duplicate rows were identified. Therefore, no data removal was required.

**Sorting And Filtering Data**

   Performed sorting and filtering operations on the Orders Data table.
   Sorting: Sorted Order Date in descending order to identify the most recent orders.
   Filtering: Filtered the State column to display orders from Tamil Nadu for regional analysis.

**Grouping and Aggregating Data**

   Order Details:

  1. Order ID Count: Calculated the count of each Order ID using Count Rows.
  2. Average Profit by Category: Calculated the average Profit for each Category using Average.
  3. Total Amount by Sub-Category: Calculated the total Amount for each Sub-Category using Sum.

   Sales Target:
  
  1. Monthly Sales Target: Duplicated the Sales Target table and calculated the total Target Amount by Month of Order Date using Sum.

 **Data Modeling**

  Relationship 1: List of Orders and Order Details
  * Common Column: Order ID
  * Cardinality: One-to-Many (1:*)
  * Relationship Status: Active

  Relationship 2: Order Details and Sales Target
  * Common Column: Category
  * Cardinality: Many-to-Many (:) as automatically detected by Power BI.
  * Relationship Status: Active


  These operations helped to prepare the e-commerce sales data for further analysis and visualization in Power BI.


