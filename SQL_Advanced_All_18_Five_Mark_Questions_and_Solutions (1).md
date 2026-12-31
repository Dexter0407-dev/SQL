SQL ADVANCED ASSESSMENT

# All 18 Five-Mark Questions & Simple Solutions

Six previous batch papers · SQL Server (T-SQL) · Beginner-friendly
explanations

# How to use this guide

-   There are 3 five-mark questions in each of the 6 papers: 6 × 3 = 18
    questions.

-   Try each question before reading the solution.

-   Read the explanation to understand what each CTE, JOIN, subquery or
    window function does.

-   Practise rewriting the query without looking at the answer.

# Important reminders

-   Use SQL Server syntax: no backticks; use TOP instead of LIMIT.

-   WHERE filters rows; HAVING filters grouped results.

-   Use date ranges: DateColumn \>= start date AND DateColumn \< next
    period start.

-   RANK and DENSE_RANK preserve ties; use a deterministic tie-breaker
    when only one row is required.

-   Use NULLIF(denominator, 0) to protect percentage calculations from
    division by zero.

# Paper 1 -- Batch 1-A (HumanResources)

## Q6. Departments with no active employees

Task: Find departments with no currently active employee assignment.
Active means EndDate IS NULL.

Display: DepartmentID, Name

Sort: DepartmentID ASC

Simple solution (SQL Server):

``` sql
SELECT d.DepartmentID, d.Name
FROM HumanResources.Department AS d
WHERE NOT EXISTS (
    SELECT 1
    FROM HumanResources.EmployeeDepartmentHistory AS edh
    WHERE edh.DepartmentID = d.DepartmentID
      AND edh.EndDate IS NULL
)
ORDER BY d.DepartmentID ASC;
```

How it works: For each department, NOT EXISTS checks whether an active
assignment is present. A department is returned only when no active
assignment exists.

Remember: The EndDate IS NULL condition belongs inside the NOT EXISTS
check.

## Q7. Highest latest pay rate in each active department

Task: For every employee with an active department assignment, find
their latest pay rate. Rank employees within each department by latest
Rate and show rank 1, including ties.

Display: Department, BusinessEntityID, Rate, PayRank

Sort: Department ASC

Simple solution (SQL Server):

``` sql
WITH LatestDate AS (
    SELECT BusinessEntityID, MAX(RateChangeDate) AS LatestRateDate
    FROM HumanResources.EmployeePayHistory
    GROUP BY BusinessEntityID
),
LatestPay AS (
    SELECT eph.BusinessEntityID, eph.Rate
    FROM HumanResources.EmployeePayHistory AS eph
    INNER JOIN LatestDate AS ld
      ON ld.BusinessEntityID = eph.BusinessEntityID
     AND ld.LatestRateDate = eph.RateChangeDate
),
RankedEmployees AS (
    SELECT d.Name AS Department, edh.BusinessEntityID, lp.Rate,
           RANK() OVER (
               PARTITION BY d.DepartmentID
               ORDER BY lp.Rate DESC
           ) AS PayRank
    FROM HumanResources.EmployeeDepartmentHistory AS edh
    INNER JOIN HumanResources.Department AS d
      ON d.DepartmentID = edh.DepartmentID
    INNER JOIN LatestPay AS lp
      ON lp.BusinessEntityID = edh.BusinessEntityID
    WHERE edh.EndDate IS NULL
)
SELECT Department, BusinessEntityID, Rate, PayRank
FROM RankedEmployees
WHERE PayRank = 1
ORDER BY Department ASC;
```

How it works: LatestDate finds each employee's most recent pay-change
date. LatestPay gets the rate from that date. RankedEmployees joins
those rates to active departments and ranks employees within each
department. The final query keeps rank 1.

Remember: RANK keeps ties.

## Q8. Previous pay rate and rate change

Task: Use LAG to show each employee's previous pay rate and the
difference between current and previous rates. Exclude rows without a
previous rate.

Display: BusinessEntityID, RateChangeDate, Rate, PreviousRate,
RateChangeAmount

Sort: BusinessEntityID ASC, RateChangeDate ASC

Simple solution (SQL Server):

``` sql
WITH PayChanges AS (
    SELECT BusinessEntityID, RateChangeDate, Rate,
           LAG(Rate) OVER (
               PARTITION BY BusinessEntityID
               ORDER BY RateChangeDate
           ) AS PreviousRate
    FROM HumanResources.EmployeePayHistory
)
SELECT BusinessEntityID, RateChangeDate, Rate, PreviousRate,
       Rate - PreviousRate AS RateChangeAmount
FROM PayChanges
WHERE PreviousRate IS NOT NULL
ORDER BY BusinessEntityID ASC, RateChangeDate ASC;
```

How it works: LAG returns the previous rate for the same employee. The
outer query subtracts it from the current rate and removes the first row
for each employee.

Remember: PARTITION BY resets LAG for each employee.

# Paper 1 -- Batch 1-C (HumanResources)

## Q6. Average vacation hours by active department

Task: Calculate average VacationHours for active employees in each
department. Keep departments with an average above 40 and round to 2
decimals.

Display: Department, AvgVacationHours

Sort: AvgVacationHours DESC

Simple solution (SQL Server):

``` sql
SELECT d.Name AS Department,
       CAST(ROUND(AVG(CAST(e.VacationHours AS DECIMAL(10,2))), 2) AS DECIMAL(10,2))
           AS AvgVacationHours
FROM HumanResources.Employee AS e
INNER JOIN HumanResources.EmployeeDepartmentHistory AS edh
  ON edh.BusinessEntityID = e.BusinessEntityID
INNER JOIN HumanResources.Department AS d
  ON d.DepartmentID = edh.DepartmentID
WHERE edh.EndDate IS NULL
GROUP BY d.Name
HAVING AVG(e.VacationHours) > 40
ORDER BY AvgVacationHours DESC;
```

How it works: JOIN connects employees to their department history and
department. WHERE keeps active assignments. GROUP BY creates one group
per department; AVG calculates the mean and HAVING filters those means.

Remember: WHERE filters rows; HAVING filters groups.

## Q7. Combine active Sales and Marketing employees

Task: Use UNION ALL to combine active Sales and Marketing employees and
label their group. Keep duplicates.

Display: BusinessEntityID, Department, GroupTag

Sort: Department ASC, BusinessEntityID ASC

Simple solution (SQL Server):

``` sql
SELECT BusinessEntityID, Department, 'SalesTeam' AS GroupTag
FROM HumanResources.vEmployeeDepartmentHistory
WHERE Department = 'Sales' AND EndDate IS NULL
UNION ALL
SELECT BusinessEntityID, Department, 'MarketingTeam' AS GroupTag
FROM HumanResources.vEmployeeDepartmentHistory
WHERE Department = 'Marketing' AND EndDate IS NULL
ORDER BY Department ASC, BusinessEntityID ASC;
```

How it works: The first SELECT returns active Sales employees with a
SalesTeam label. The second returns active Marketing employees with a
MarketingTeam label. UNION ALL stacks both results and preserves
duplicates.

Remember: UNION removes duplicates; UNION ALL keeps them.

## Q8. Top two vacation-hour ranks per active department

Task: Rank employees by VacationHours within active departments. Show
ranks 1 and 2, including ties.

Display: Department, BusinessEntityID, VacationHours, VacationRank

Sort: Department ASC, VacationRank ASC

Simple solution (SQL Server):

``` sql
WITH VacationRanks AS (
    SELECT d.Name AS Department, e.BusinessEntityID, e.VacationHours,
           DENSE_RANK() OVER (
               PARTITION BY d.DepartmentID
               ORDER BY e.VacationHours DESC
           ) AS VacationRank
    FROM HumanResources.Employee AS e
    INNER JOIN HumanResources.EmployeeDepartmentHistory AS edh
      ON edh.BusinessEntityID = e.BusinessEntityID
    INNER JOIN HumanResources.Department AS d
      ON d.DepartmentID = edh.DepartmentID
    WHERE edh.EndDate IS NULL
)
SELECT Department, BusinessEntityID, VacationHours, VacationRank
FROM VacationRanks
WHERE VacationRank IN (1, 2)
ORDER BY Department ASC, VacationRank ASC;
```

How it works: DENSE_RANK assigns 1 to the highest vacation hours and 2
to the next distinct value within each department. The outer query keeps
both ranks, including ties.

Remember: DENSE_RANK does not leave gaps after ties.

# Paper 2 -- Batch 2 (Sales & Production)

## Q6. Top 20 products by revenue

Task: Summarise order details per product: total quantity, line count
and revenue. Join Product, replace NULL color, create demand bands and
return the 20 highest-revenue products.

Display: ProductID, Name, Color, TotalQty, LineCount, Revenue,
DemandBand

Sort: Revenue DESC, ProductID ASC

Simple solution (SQL Server):

``` sql
SELECT TOP 20
    p.ProductID, p.Name,
    ISNULL(p.Color, 'Not Specified') AS Color,
    s.TotalQty, s.LineCount,
    CAST(ROUND(s.Revenue, 2) AS DECIMAL(18,2)) AS Revenue,
    CASE
        WHEN s.TotalQty >= 3000 THEN 'High'
        WHEN s.TotalQty >= 1000 THEN 'Medium'
        ELSE 'Low'
    END AS DemandBand
FROM Production.Product AS p
INNER JOIN (
    SELECT ProductID, SUM(OrderQty) AS TotalQty,
           COUNT(*) AS LineCount, SUM(LineTotal) AS Revenue
    FROM Sales.SalesOrderDetail
    GROUP BY ProductID
) AS s ON s.ProductID = p.ProductID
ORDER BY s.Revenue DESC, p.ProductID ASC;
```

How it works: The derived table groups order details by ProductID and
calculates quantity, line count and revenue. The outer query adds
product details, replaces NULL color, classifies demand and returns the
top 20.

Remember: TOP 20 must be paired with ORDER BY.

## Q7. Territory revenue growth from 2012 to 2013

Task: Use CTEs to calculate revenue by territory for 2012 and 2013,
calculate growth percentage and classify the trend.

Display: TerritoryID, Revenue2012, Revenue2013, GrowthPct, Trend

Sort: GrowthPct DESC

Simple solution (SQL Server):

``` sql
WITH Rev2012 AS (
    SELECT TerritoryID, SUM(TotalDue) AS Revenue2012
    FROM Sales.SalesOrderHeader
    WHERE OrderDate >= '2012-01-01' AND OrderDate < '2013-01-01'
    GROUP BY TerritoryID
),
Rev2013 AS (
    SELECT TerritoryID, SUM(TotalDue) AS Revenue2013
    FROM Sales.SalesOrderHeader
    WHERE OrderDate >= '2013-01-01' AND OrderDate < '2014-01-01'
    GROUP BY TerritoryID
),
CompareYears AS (
    SELECT COALESCE(a.TerritoryID, b.TerritoryID) AS TerritoryID,
           ISNULL(a.Revenue2012, 0) AS Revenue2012,
           ISNULL(b.Revenue2013, 0) AS Revenue2013
    FROM Rev2012 AS a
    FULL OUTER JOIN Rev2013 AS b ON b.TerritoryID = a.TerritoryID
),
Growth AS (
    SELECT *,
           (Revenue2013 - Revenue2012) * 100.0
             / NULLIF(Revenue2012, 0) AS GrowthPct
    FROM CompareYears
)
SELECT TerritoryID,
       CAST(ROUND(Revenue2012,2) AS DECIMAL(18,2)) AS Revenue2012,
       CAST(ROUND(Revenue2013,2) AS DECIMAL(18,2)) AS Revenue2013,
       CAST(ROUND(GrowthPct,2) AS DECIMAL(10,2)) AS GrowthPct,
       CASE
         WHEN Revenue2012 = 0 AND Revenue2013 > 0 THEN 'Strong Growth'
         WHEN Revenue2012 = 0 THEN 'Flat'
         WHEN GrowthPct >= 50 THEN 'Strong Growth'
         WHEN GrowthPct > 0 THEN 'Growth'
         WHEN GrowthPct = 0 THEN 'Flat'
         ELSE 'Decline'
       END AS Trend
FROM Growth
ORDER BY GrowthPct DESC;
```

How it works: The first two CTEs calculate each year's revenue. FULL
OUTER JOIN keeps territories found in either year. Growth calculates
percentage change. CASE labels the trend. If 2012 revenue is zero,
percentage growth is undefined, so GrowthPct is NULL.

Remember: Growth % = (new revenue − old revenue) ÷ old revenue × 100.

## Q8. 2013 orders with more than 15 days to due date

Task: Using SalesOrderHeader only, find 2013 orders with TotalDue above
10,000 and DaysToDue greater than 15.

Display: SalesOrderID, CustomerID, OrderDate, DueDate, TotalDue,
DaysToDue

Sort: TotalDue DESC

Simple solution (SQL Server):

``` sql
WITH HighValueOrders AS (
    SELECT SalesOrderID, CustomerID, OrderDate, DueDate, TotalDue,
           DATEDIFF(DAY, OrderDate, DueDate) AS DaysToDue
    FROM Sales.SalesOrderHeader
    WHERE OrderDate >= '2013-01-01'
      AND OrderDate < '2014-01-01'
      AND TotalDue > 10000
)
SELECT SalesOrderID, CustomerID, OrderDate, DueDate, TotalDue, DaysToDue
FROM HighValueOrders
WHERE DaysToDue > 15
ORDER BY TotalDue DESC;
```

How it works: The CTE filters orders to 2013 and TotalDue above 10,000,
and calculates days between OrderDate and DueDate. The outer query keeps
rows where that difference is greater than 15.

Remember: DATEDIFF(DAY, start, end) counts day boundaries between the
two dates.

# Paper 2A & 2C -- Purchasing

## Q6. High-spend vendors and their largest purchase order

Task: Calculate total spend per vendor, keep vendors above 200,000 and
find each qualifying vendor's highest-value PurchaseOrderID using a
correlated subquery.

Display: VendorID, TotalSpend, PurchaseOrderID

Sort: TotalSpend DESC

Simple solution (SQL Server):

``` sql
SELECT v.VendorID, v.TotalSpend,
       (
         SELECT TOP 1 h.PurchaseOrderID
         FROM Purchasing.PurchaseOrderHeader AS h
         WHERE h.VendorID = v.VendorID
         ORDER BY h.TotalDue DESC, h.PurchaseOrderID ASC
       ) AS PurchaseOrderID
FROM (
    SELECT VendorID, SUM(TotalDue) AS TotalSpend
    FROM Purchasing.PurchaseOrderHeader
    GROUP BY VendorID
) AS v
WHERE v.TotalSpend > 200000
ORDER BY v.TotalSpend DESC;
```

How it works: The derived table calculates total spend for each vendor.
The outer WHERE keeps vendors above 200,000. For each vendor, the
correlated subquery sorts that vendor's orders by TotalDue and selects
the highest-value order.

Remember: TOP 1 returns one order; PurchaseOrderID breaks ties.

## Q7. Vendor order count and total spend using CTEs

Task: Create one CTE with order count per vendor and another with total
spend per vendor. Join them.

Display: VendorID, OrderCount, TotalSpend

Sort: TotalSpend DESC

Simple solution (SQL Server):

``` sql
WITH VendorOrderCounts AS (
    SELECT VendorID, COUNT(*) AS OrderCount
    FROM Purchasing.PurchaseOrderHeader
    GROUP BY VendorID
),
VendorOrderTotals AS (
    SELECT VendorID, SUM(TotalDue) AS TotalSpend
    FROM Purchasing.PurchaseOrderHeader
    GROUP BY VendorID
)
SELECT c.VendorID, c.OrderCount, t.TotalSpend
FROM VendorOrderCounts AS c
INNER JOIN VendorOrderTotals AS t ON t.VendorID = c.VendorID
ORDER BY t.TotalSpend DESC;
```

How it works: The first CTE counts purchase orders per vendor. The
second adds their TotalDue amounts. The final JOIN combines the two
summaries using VendorID.

Remember: Each CTE returns one row per VendorID.

## Q8. Rewrite a non-SARGable OR condition

Task: Rewrite YEAR(OrderDate) = 2011 OR Status = 4 using a SARGable date
range and UNION.

Display: PurchaseOrderID, OrderDate, Status, TotalDue

Sort: OrderDate ASC

Simple solution (SQL Server):

``` sql
SELECT PurchaseOrderID, OrderDate, Status, TotalDue
FROM Purchasing.PurchaseOrderHeader
WHERE OrderDate >= '2011-01-01'
  AND OrderDate < '2012-01-01'
UNION
SELECT PurchaseOrderID, OrderDate, Status, TotalDue
FROM Purchasing.PurchaseOrderHeader
WHERE Status = 4
ORDER BY OrderDate ASC;
```

How it works: The first SELECT gets orders in 2011 using a date range.
The second gets orders with Status 4. UNION combines the results and
removes duplicates when an order meets both conditions.

Remember: Applying YEAR() to the date column can make efficient index
use harder. UNION removes duplicates.

# Paper 3 -- Batch 3 (Production)

## Q6. Finished goods not used as current assembly components

Task: Find finished goods that are not currently used as a component. A
current BOM row has ProductAssemblyID not NULL and EndDate NULL.

Display: ProductID, Name, ProductNumber, ListPrice

Sort: ProductID ASC

Simple solution (SQL Server):

``` sql
SELECT p.ProductID, p.Name, p.ProductNumber, p.ListPrice
FROM Production.Product AS p
WHERE p.FinishedGoodsFlag = 1
  AND NOT EXISTS (
      SELECT 1
      FROM Production.BillOfMaterials AS b
      WHERE b.ComponentID = p.ProductID
        AND b.ProductAssemblyID IS NOT NULL
        AND b.EndDate IS NULL
  )
ORDER BY p.ProductID ASC;
```

How it works: The outer query starts with finished goods. NOT EXISTS
checks whether each product is listed as a component in a current
bill-of-materials row. Products with no such row are returned.

Remember: ComponentID identifies the component product.

## Q7. Products priced above their subcategory average

Task: Calculate average positive ListPrice per subcategory, then find
products priced above their own subcategory average.

Display: CategoryName, SubcategoryName, ProductID, ProductName,
ListPrice, SubcategoryAvgPrice, AmountAboveAvg

Sort: CategoryName ASC, SubcategoryName ASC, ListPrice DESC, ProductID
ASC

Simple solution (SQL Server):

``` sql
WITH SubcategoryAverages AS (
    SELECT ProductSubcategoryID, AVG(ListPrice) AS SubcategoryAvgPrice
    FROM Production.Product
    WHERE ListPrice > 0 AND ProductSubcategoryID IS NOT NULL
    GROUP BY ProductSubcategoryID
)
SELECT pc.Name AS CategoryName,
       ps.Name AS SubcategoryName,
       p.ProductID, p.Name AS ProductName, p.ListPrice,
       CAST(ROUND(a.SubcategoryAvgPrice,2) AS DECIMAL(18,2)) AS SubcategoryAvgPrice,
       CAST(ROUND(p.ListPrice-a.SubcategoryAvgPrice,2) AS DECIMAL(18,2)) AS AmountAboveAvg
FROM Production.Product AS p
INNER JOIN SubcategoryAverages AS a
  ON a.ProductSubcategoryID = p.ProductSubcategoryID
INNER JOIN Production.ProductSubcategory AS ps
  ON ps.ProductSubcategoryID = p.ProductSubcategoryID
INNER JOIN Production.ProductCategory AS pc
  ON pc.ProductCategoryID = ps.ProductCategoryID
WHERE p.ListPrice > a.SubcategoryAvgPrice
ORDER BY pc.Name, ps.Name, p.ListPrice DESC, p.ProductID ASC;
```

How it works: The CTE calculates one average price per subcategory. The
main query compares each product with the average for its own
subcategory, adds category names and keeps products above that average.
AmountAboveAvg is product price minus the average.

Remember: Join the CTE using ProductSubcategoryID.

## Q8. Highest-priced product in each category

Task: Find the highest ListPrice product or products in each category.
Include ties using RANK.

Display: CategoryName, ProductID, ProductName, ProductNumber, ListPrice

Sort: CategoryName ASC, ListPrice DESC, ProductID ASC

Simple solution (SQL Server):

``` sql
WITH ProductRanks AS (
    SELECT pc.Name AS CategoryName, p.ProductID,
           p.Name AS ProductName, p.ProductNumber, p.ListPrice,
           RANK() OVER (
               PARTITION BY pc.ProductCategoryID
               ORDER BY p.ListPrice DESC
           ) AS PriceRank
    FROM Production.Product AS p
    INNER JOIN Production.ProductSubcategory AS ps
      ON ps.ProductSubcategoryID = p.ProductSubcategoryID
    INNER JOIN Production.ProductCategory AS pc
      ON pc.ProductCategoryID = ps.ProductCategoryID
)
SELECT CategoryName, ProductID, ProductName, ProductNumber, ListPrice
FROM ProductRanks
WHERE PriceRank = 1
ORDER BY CategoryName ASC, ListPrice DESC, ProductID ASC;
```

How it works: RANK assigns rank 1 to the highest price within each
category. The outer query returns every row with rank 1, so products
tied for the highest price are all included.

Remember: Do not add ProductID to the RANK ordering, because equal
prices must remain tied.

# Paper 4 -- Batch 4 (AdventureWorks Sales Assessment)

## Q6. Customers spending above twice the average

Task: Using a CTE, calculate each customer's 2013 order count and total
spend. Return customers whose total spend is more than twice the average
customer spend.

Display: CustomerID, TerritoryID, OrderCount, TotalSpend,
AvgCustomerSpend

Sort: TotalSpend DESC, CustomerID ASC

Simple solution (SQL Server):

``` sql
WITH CustomerSpend AS (
    SELECT CustomerID, COUNT(*) AS OrderCount, SUM(TotalDue) AS TotalSpend
    FROM Sales.SalesOrderHeader
    WHERE OrderDate >= '2013-01-01'
      AND OrderDate < '2014-01-01'
    GROUP BY CustomerID
),
AverageSpend AS (
    SELECT AVG(TotalSpend) AS AvgCustomerSpend
    FROM CustomerSpend
)
SELECT cs.CustomerID, c.TerritoryID, cs.OrderCount,
       CAST(ROUND(cs.TotalSpend,2) AS DECIMAL(18,2)) AS TotalSpend,
       CAST(ROUND(a.AvgCustomerSpend,2) AS DECIMAL(18,2)) AS AvgCustomerSpend
FROM CustomerSpend AS cs
INNER JOIN Sales.Customer AS c ON c.CustomerID = cs.CustomerID
CROSS JOIN AverageSpend AS a
WHERE cs.TotalSpend > 2 * a.AvgCustomerSpend
ORDER BY cs.TotalSpend DESC, cs.CustomerID ASC;
```

How it works: CustomerSpend creates one row per customer with their 2013
order count and spend. AverageSpend calculates the average of those
customer totals. The final query joins territory information and keeps
customers whose spend exceeds twice the average.

Remember: The average is across customer totals, not individual orders.

## Q7. Customers purchasing from every product category

Task: Find customers who purchased from every product category. Do not
hard-code the category count. Calculate spend per customer and category
using a CTE.

Display: CustomerID, TerritoryID, CategoriesPurchased, TotalSpend

Sort: TotalSpend DESC, CustomerID ASC

Simple solution (SQL Server):

``` sql
WITH CustomerCategorySpend AS (
    SELECT h.CustomerID, pc.ProductCategoryID,
           SUM(d.LineTotal) AS CategorySpend
    FROM Sales.SalesOrderHeader AS h
    INNER JOIN Sales.SalesOrderDetail AS d ON d.SalesOrderID = h.SalesOrderID
    INNER JOIN Production.Product AS p ON p.ProductID = d.ProductID
    INNER JOIN Production.ProductSubcategory AS ps
      ON ps.ProductSubcategoryID = p.ProductSubcategoryID
    INNER JOIN Production.ProductCategory AS pc
      ON pc.ProductCategoryID = ps.ProductCategoryID
    GROUP BY h.CustomerID, pc.ProductCategoryID
),
CustomerTotals AS (
    SELECT CustomerID,
           COUNT(DISTINCT ProductCategoryID) AS CategoriesPurchased,
           SUM(CategorySpend) AS TotalSpend
    FROM CustomerCategorySpend
    GROUP BY CustomerID
),
CategoryCount AS (
    SELECT COUNT(*) AS TotalNumberOfCategories
    FROM Production.ProductCategory
)
SELECT ct.CustomerID, c.TerritoryID, ct.CategoriesPurchased,
       CAST(ROUND(ct.TotalSpend,2) AS DECIMAL(18,2)) AS TotalSpend
FROM CustomerTotals AS ct
INNER JOIN Sales.Customer AS c ON c.CustomerID = ct.CustomerID
CROSS JOIN CategoryCount AS cc
WHERE ct.CategoriesPurchased = cc.TotalNumberOfCategories
ORDER BY ct.TotalSpend DESC, ct.CustomerID ASC;
```

How it works: The first CTE calculates spend for each customer in each
category. The second counts the distinct categories bought and adds
spend across categories. The third counts all categories in the
database. The final filter keeps customers whose purchased-category
count equals the total category count.

Remember: This is relational division: the customer must have bought
from every category.

## Q8. Top-spending customer in every territory

Task: For 2013, calculate spend per customer in each territory. Then
calculate territory spend, highest customer spend and active customer
count. Include ties.

Display: TerritoryID, CustomerID, CustomerSpend, TerritorySpend,
SharePct, ActiveCustomers

Sort: TerritoryID ASC, CustomerID ASC

Simple solution (SQL Server):

``` sql
WITH CustomerTerritorySpend AS (
    SELECT TerritoryID, CustomerID, SUM(TotalDue) AS CustomerSpend
    FROM Sales.SalesOrderHeader
    WHERE OrderDate >= '2013-01-01'
      AND OrderDate < '2014-01-01'
    GROUP BY TerritoryID, CustomerID
),
TerritorySummary AS (
    SELECT TerritoryID,
           SUM(CustomerSpend) AS TerritorySpend,
           MAX(CustomerSpend) AS HighestCustomerSpend,
           COUNT(*) AS ActiveCustomers
    FROM CustomerTerritorySpend
    GROUP BY TerritoryID
)
SELECT cts.TerritoryID, cts.CustomerID,
       CAST(ROUND(cts.CustomerSpend,2) AS DECIMAL(18,2)) AS CustomerSpend,
       CAST(ROUND(ts.TerritorySpend,2) AS DECIMAL(18,2)) AS TerritorySpend,
       CAST(ROUND(cts.CustomerSpend*100.0/NULLIF(ts.TerritorySpend,0),2) AS DECIMAL(10,2)) AS SharePct,
       ts.ActiveCustomers
FROM CustomerTerritorySpend AS cts
INNER JOIN TerritorySummary AS ts ON ts.TerritoryID = cts.TerritoryID
WHERE cts.CustomerSpend = ts.HighestCustomerSpend
ORDER BY cts.TerritoryID ASC, cts.CustomerID ASC;
```

How it works: CustomerTerritorySpend calculates each customer's spend in
each territory. TerritorySummary totals spend, finds the largest
customer spend and counts customers with orders. The final query returns
customers equal to the territory maximum, preserving ties, and
calculates their percentage share.

Remember: CustomerTerritorySpend has one row per customer per territory,
so COUNT(\*) counts active customers.

# Final revision checklist

-   [ ] CTEs and multiple CTEs

-   [ ] Correlated subqueries

-   [ ] EXISTS and NOT EXISTS

-   [ ] GROUP BY and HAVING

-   [ ] Derived tables

-   [ ] RANK and DENSE_RANK

-   [ ] LAG and previous-row calculations

-   [ ] UNION versus UNION ALL

-   [ ] Date range filtering

-   [ ] Percentage calculations and NULLIF

-   [ ] Handling ties correctly

-   [ ] Exact output columns and ORDER BY

# A simple plan for any 5-mark question

1.  Identify the output columns and sorting first.

2.  Identify the base table and required joins.

3.  Build the grouped or filtered intermediate result using a CTE or
    derived table.

4.  Apply ranking, comparison or percentage calculations.

5.  Filter the final result and check ties, NULLs and date boundaries.
