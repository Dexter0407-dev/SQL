**SQL ADVANCED ASSESSMENT**

# All 2-Mark Questions & Simple Solutions

*Six previous batch papers \| 30 two-mark questions \| SQL Server
(T-SQL) \| Beginner-friendly revision guide*

| How to use this guide`<br>`{=html}1. Read the question first and try
  writing the query yourself.`<br>`{=html}2. Compare your attempt with
  the solution.`<br>`{=html}3. Focus on the SQL pattern and exact output
  columns.`<br>`{=html}4. Practise without looking at the answer before
  the assessment. \|

| --- \|

## Important SQL Server reminders

-   Use SQL Server syntax: no backticks. Write table names normally or
    use \[square brackets\].

-   Use TOP instead of LIMIT in SQL Server.

-   Use IS NULL / IS NOT NULL to check NULL values; do not use = NULL.

-   Use WHERE to filter rows before grouping and HAVING to filter
    aggregated groups.

-   For a full calendar year, prefer DateColumn \>= YYYY-01-01 AND
    DateColumn \< YYYY+1-01-01.

-   Use DISTINCT when the question asks for unique values or when a JOIN
    could create duplicate entities.

-   Check the requested output column names and sorting order carefully.

## Paper 1 -- Batch 1-A (HumanResources)

### Q1. Employee count by job title

**Task: **Count employees for each JobTitle. Show only job titles with
more than 3 employees.

**Display: **JobTitle, EmployeeCount

**Sort: **EmployeeCount DESC, JobTitle ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    JobTitle,
    COUNT(*) AS EmployeeCount
FROM HumanResources.Employee
GROUP BY JobTitle
HAVING COUNT(*) > 3
ORDER BY EmployeeCount DESC, JobTitle ASC;
```

**Remember: **COUNT(\*) counts rows; HAVING filters grouped results.

### Q2. Email domain and city filter

**Task: **Find employees whose email ends with 'adventure-works.com' and
whose City starts with 'S'.

**Display: **BusinessEntityID, FirstName, LastName, City, EmailAddress

**Sort: **City ASC, LastName ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    BusinessEntityID,
    FirstName,
    LastName,
    City,
    EmailAddress
FROM HumanResources.vEmployee
WHERE EmailAddress LIKE '%adventure-works.com'
  AND City LIKE 'S%'
ORDER BY City ASC, LastName ASC;
```

**Remember: **LIKE '%text' means ends with; LIKE 'text%' means starts
with.

### Q3. Pay history rate range

**Task: **Find EmployeePayHistory records where Rate is between 25 and
50 inclusive and PayFrequency = 2.

**Display: **BusinessEntityID, RateChangeDate, Rate, PayFrequency

**Sort: **Rate DESC

**Simple solution (SQL Server):**

``` sql
SELECT
    BusinessEntityID,
    RateChangeDate,
    Rate,
    PayFrequency
FROM HumanResources.EmployeePayHistory
WHERE Rate BETWEEN 25 AND 50
  AND PayFrequency = 2
ORDER BY Rate DESC;
```

**Remember: **BETWEEN includes both boundary values.

### Q4. Vacation hours classification

**Task: **Classify VacationHours as High (\>=80), Medium (40--79), or
Low (\<40).

**Display: **BusinessEntityID, VacationHours, VacationBand

**Sort: **VacationHours DESC

**Simple solution (SQL Server):**

``` sql
SELECT
    BusinessEntityID,
    VacationHours,
    CASE
        WHEN VacationHours >= 80 THEN 'High'
        WHEN VacationHours >= 40 THEN 'Medium'
        ELSE 'Low'
    END AS VacationBand
FROM HumanResources.Employee
ORDER BY VacationHours DESC;
```

**Remember: **CASE checks conditions from top to bottom.

### Q5. Departments with managers

**Task: **Find distinct Department names where at least one employee's
JobTitle contains 'Manager'.

**Display: **Department

**Sort: **Department ASC

**Simple solution (SQL Server):**

``` sql
SELECT DISTINCT
    Department
FROM HumanResources.vEmployeeDepartment
WHERE JobTitle LIKE '%Manager%'
ORDER BY Department ASC;
```

**Remember: **DISTINCT removes duplicate department names.

## Paper 1 -- Batch 1-C (HumanResources)

### Q1. Pay frequency summary

**Task: **Calculate total Rate and average Rate for each PayFrequency.
Show only groups with AverageRate \> 30.

**Display: **PayFrequency, TotalRate, AverageRate

**Sort: **AverageRate DESC

**Simple solution (SQL Server):**

``` sql
SELECT
    PayFrequency,
    SUM(Rate) AS TotalRate,
    AVG(Rate) AS AverageRate
FROM HumanResources.EmployeePayHistory
GROUP BY PayFrequency
HAVING AVG(Rate) > 30
ORDER BY AverageRate DESC;
```

**Remember: **Use HAVING for conditions on AVG(), SUM(), or COUNT().

### Q2. Selected job titles

**Task: **Find employees whose JobTitle is Design Engineer, Senior Tool
Designer, or Tool Designer.

**Display: **BusinessEntityID, FirstName, LastName, JobTitle

**Sort: **LastName ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    BusinessEntityID,
    FirstName,
    LastName,
    JobTitle
FROM HumanResources.vEmployee
WHERE JobTitle IN (
    'Design Engineer',
    'Senior Tool Designer',
    'Tool Designer'
)
ORDER BY LastName ASC;
```

**Remember: **IN is a shorter alternative to multiple OR conditions.

### Q3. Last name pattern

**Task: **Find employees whose LastName starts with S and ends with n.

**Display: **BusinessEntityID, FirstName, LastName, City

**Sort: **LastName ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    BusinessEntityID,
    FirstName,
    LastName,
    City
FROM HumanResources.vEmployee
WHERE LastName LIKE 'S%n'
ORDER BY LastName ASC;
```

**Remember: **In LIKE, % represents zero or more characters.

### Q4. Pay rate classification

**Task: **Classify Rate as Executive (\>=100), Senior (\>=40 and \<100),
or Junior (\<40).

**Display: **BusinessEntityID, Rate, PayBand

**Sort: **Rate DESC

**Simple solution (SQL Server):**

``` sql
SELECT
    BusinessEntityID,
    Rate,
    CASE
        WHEN Rate >= 100 THEN 'Executive'
        WHEN Rate >= 40 THEN 'Senior'
        ELSE 'Junior'
    END AS PayBand
FROM HumanResources.EmployeePayHistory
ORDER BY Rate DESC;
```

**Remember: **The second WHEN does not need an upper bound because the
first WHEN has already handled Rate \>= 100.

### Q5. Distinct US cities

**Task: **Find distinct cities for employees whose CountryRegionName is
'United States'.

**Display: **City

**Sort: **City ASC

**Simple solution (SQL Server):**

``` sql
SELECT DISTINCT
    City
FROM HumanResources.vEmployee
WHERE CountryRegionName = 'United States'
ORDER BY City ASC;
```

**Remember: **Apply the country filter in WHERE, then remove duplicate
cities with DISTINCT.

## Paper 2 -- Batch 2 (Sales & Production)

### Q1. Products priced above average

**Task: **Find products whose ListPrice is greater than the average
positive ListPrice across all products.

**Display: **ProductID, Name, Color, ListPrice

**Sort: **ListPrice DESC, Name ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    ProductID,
    Name,
    Color,
    ListPrice
FROM Production.Product
WHERE ListPrice > (
    SELECT AVG(ListPrice)
    FROM Production.Product
    WHERE ListPrice > 0
)
ORDER BY ListPrice DESC, Name ASC;
```

**Remember: **The inner query returns one value, so it is a scalar
subquery.

### Q2. Customers with online orders in 2013

**Task: **Find customers with at least one online order during 2013.
Each customer should appear once.

**Display: **CustomerID, AccountNumber, TerritoryID

**Sort: **TerritoryID ASC, CustomerID ASC

**Simple solution (SQL Server):**

``` sql
SELECT DISTINCT
    c.CustomerID,
    c.AccountNumber,
    c.TerritoryID
FROM Sales.Customer AS c
INNER JOIN Sales.SalesOrderHeader AS h
    ON h.CustomerID = c.CustomerID
WHERE h.OnlineOrderFlag = 1
  AND h.OrderDate >= '2013-01-01'
  AND h.OrderDate < '2014-01-01'
ORDER BY c.TerritoryID ASC, c.CustomerID ASC;
```

**Remember: **DISTINCT prevents customers with multiple qualifying
orders from appearing more than once. EXISTS is also a valid
alternative.

### Q3. Finished goods never sold

**Task: **Find finished goods that are currently on sale and have no
matching row in SalesOrderDetail.

**Display: **ProductID, Name, ProductNumber, Color, ListPrice

**Sort: **ListPrice DESC, ProductID ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    p.ProductID,
    p.Name,
    p.ProductNumber,
    p.Color,
    p.ListPrice
FROM Production.Product AS p
WHERE p.FinishedGoodsFlag = 1
  AND p.SellEndDate IS NULL
  AND NOT EXISTS (
      SELECT 1
      FROM Sales.SalesOrderDetail AS d
      WHERE d.ProductID = p.ProductID
  )
ORDER BY p.ListPrice DESC, p.ProductID ASC;
```

**Remember: **NOT EXISTS checks that no matching sales-detail row exists
for the product.

### Q4. Orders above maximum online order

**Task: **Find orders whose TotalDue is greater than the maximum
TotalDue among online orders.

**Display: **SalesOrderID, OrderDate, CustomerID, OnlineOrderFlag,
TotalDue

**Sort: **TotalDue DESC

**Simple solution (SQL Server):**

``` sql
SELECT
    SalesOrderID,
    OrderDate,
    CustomerID,
    OnlineOrderFlag,
    TotalDue
FROM Sales.SalesOrderHeader
WHERE TotalDue > (
    SELECT MAX(TotalDue)
    FROM Sales.SalesOrderHeader
    WHERE OnlineOrderFlag = 1
)
ORDER BY TotalDue DESC;
```

**Remember: **MAX() in the inner query returns a single value for the
outer comparison.

### Q5. Customers with 10+ orders and highest order

**Task: **For each customer with at least 10 orders, return one
highest-value order and the customer order count. Break ties by choosing
the lowest SalesOrderID. Use correlated subqueries only.

**Display: **CustomerID, SalesOrderID, OrderDate, TotalDue, OrderCount

**Sort: **OrderCount DESC, CustomerID ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    h.CustomerID,
    h.SalesOrderID,
    h.OrderDate,
    h.TotalDue,
    (
        SELECT COUNT(*)
        FROM Sales.SalesOrderHeader AS x
        WHERE x.CustomerID = h.CustomerID
    ) AS OrderCount
FROM Sales.SalesOrderHeader AS h
WHERE (
    SELECT COUNT(*)
    FROM Sales.SalesOrderHeader AS x
    WHERE x.CustomerID = h.CustomerID
) >= 10
AND h.SalesOrderID = (
    SELECT TOP 1 x.SalesOrderID
    FROM Sales.SalesOrderHeader AS x
    WHERE x.CustomerID = h.CustomerID
    ORDER BY x.TotalDue DESC, x.SalesOrderID ASC
)
ORDER BY OrderCount DESC, h.CustomerID ASC;
```

**Remember: **The TOP 1 subquery chooses one maximum order. SalesOrderID
ASC makes tie-breaking deterministic.

## Paper 2A & 2C -- Purchasing

### Q1. Purchase orders above average

**Task: **Find purchase orders whose TotalDue is greater than the
average TotalDue across all purchase orders.

**Display: **PurchaseOrderID, VendorID, TotalDue

**Sort: **TotalDue DESC

**Simple solution (SQL Server):**

``` sql
SELECT
    PurchaseOrderID,
    VendorID,
    TotalDue
FROM Purchasing.PurchaseOrderHeader
WHERE TotalDue > (
    SELECT AVG(TotalDue)
    FROM Purchasing.PurchaseOrderHeader
)
ORDER BY TotalDue DESC;
```

**Remember: **The subquery calculates one average value for comparison.

### Q2. Vendors with approved purchase orders

**Task: **Find vendors whose BusinessEntityID appears in a purchase
order header with Status = 4.

**Display: **BusinessEntityID, Name, CreditRating

**Sort: **Name ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    BusinessEntityID,
    Name,
    CreditRating
FROM Purchasing.Vendor
WHERE BusinessEntityID IN (
    SELECT VendorID
    FROM Purchasing.PurchaseOrderHeader
    WHERE Status = 4
)
ORDER BY Name ASC;
```

**Remember: **IN checks whether the vendor ID appears in the subquery
result.

### Q3. Vendors with no purchase orders

**Task: **Find vendors who have never placed a purchase order.

**Display: **BusinessEntityID, Name

**Sort: **BusinessEntityID ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    v.BusinessEntityID,
    v.Name
FROM Purchasing.Vendor AS v
WHERE NOT EXISTS (
    SELECT 1
    FROM Purchasing.PurchaseOrderHeader AS h
    WHERE h.VendorID = v.BusinessEntityID
)
ORDER BY v.BusinessEntityID ASC;
```

**Remember: **NOT EXISTS is a common pattern for finding records with no
matching child rows.

### Q4. Unit prices less than ANY price for ProductID 1

**Task: **Find purchase-order detail rows whose UnitPrice is less than
at least one UnitPrice for ProductID = 1.

**Display: **PurchaseOrderID, ProductID, UnitPrice

**Sort: **UnitPrice ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    PurchaseOrderID,
    ProductID,
    UnitPrice
FROM Purchasing.PurchaseOrderDetail
WHERE UnitPrice < ANY (
    SELECT UnitPrice
    FROM Purchasing.PurchaseOrderDetail
    WHERE ProductID = 1
)
ORDER BY UnitPrice ASC;
```

**Remember: **In SQL Server, \< ANY means less than at least one value
returned by the subquery.

### Q5. Vendor purchase order tax percentage

**Task: **Join purchase order headers with vendors and calculate TaxAmt
as a percentage of SubTotal.

**Display: **Name, PurchaseOrderID, TotalDue, TaxPercentage

**Sort: **TaxPercentage DESC

**Simple solution (SQL Server):**

``` sql
SELECT
    v.Name,
    h.PurchaseOrderID,
    h.TotalDue,
    CAST(h.TaxAmt * 100.0 / NULLIF(h.SubTotal, 0) AS DECIMAL(10,2))
        AS TaxPercentage
FROM Purchasing.PurchaseOrderHeader AS h
INNER JOIN Purchasing.Vendor AS v
    ON v.BusinessEntityID = h.VendorID
ORDER BY TaxPercentage DESC;
```

**Remember: **Multiply by 100.0 to calculate a percentage and avoid
integer division. NULLIF prevents division by zero.

## Paper 3 -- Batch 3 (Production)

### Q1. Product count and average price by color

**Task: **For finished goods with a non-NULL Color, count products and
calculate average ListPrice per color. Show colors with more than 5
products.

**Display: **Color, ProductCount, AverageListPrice

**Sort: **ProductCount DESC, Color ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    Color,
    COUNT(*) AS ProductCount,
    ROUND(AVG(ListPrice), 2) AS AverageListPrice
FROM Production.Product
WHERE FinishedGoodsFlag = 1
  AND Color IS NOT NULL
GROUP BY Color
HAVING COUNT(*) > 5
ORDER BY ProductCount DESC, Color ASC;
```

**Remember: **Filter NULL colors before grouping; HAVING filters colors
with more than five products.

### Q2. Products started in 2013 and still on sale

**Task: **Find products with SellStartDate in calendar year 2013,
SellEndDate NULL, and ListPrice \> 0.

**Display: **ProductID, Name, SellStartDate, ListPrice

**Sort: **ListPrice DESC, Name ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    ProductID,
    Name,
    SellStartDate,
    ListPrice
FROM Production.Product
WHERE SellStartDate >= '2013-01-01'
  AND SellStartDate < '2014-01-01'
  AND SellEndDate IS NULL
  AND ListPrice > 0
ORDER BY ListPrice DESC, Name ASC;
```

**Remember: **The date range is preferable to applying YEAR() to the
date column.

### Q3. Product price band

**Task: **For finished goods with ListPrice \> 0, classify products as
Premium (\>=1500), Standard (\>=500 and \<1500), or Budget (\<500).

**Display: **ProductID, Name, ListPrice, PriceBand

**Sort: **ListPrice DESC, ProductID ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    ProductID,
    Name,
    ListPrice,
    CASE
        WHEN ListPrice >= 1500 THEN 'Premium'
        WHEN ListPrice >= 500 THEN 'Standard'
        ELSE 'Budget'
    END AS PriceBand
FROM Production.Product
WHERE FinishedGoodsFlag = 1
  AND ListPrice > 0
ORDER BY ListPrice DESC, ProductID ASC;
```

**Remember: **CASE conditions are evaluated from top to bottom.

### Q4. Bikes with price above 2,000

**Task: **Find products in the Bikes category whose ListPrice is greater
than 2,000.

**Display: **ProductID, ProductName, SubcategoryName, CategoryName,
ListPrice

**Sort: **SubcategoryName ASC, ListPrice DESC, ProductID ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    p.ProductID,
    p.Name AS ProductName,
    ps.Name AS SubcategoryName,
    pc.Name AS CategoryName,
    p.ListPrice
FROM Production.Product AS p
INNER JOIN Production.ProductSubcategory AS ps
    ON ps.ProductSubcategoryID = p.ProductSubcategoryID
INNER JOIN Production.ProductCategory AS pc
    ON pc.ProductCategoryID = ps.ProductCategoryID
WHERE pc.Name = 'Bikes'
  AND p.ListPrice > 2000
ORDER BY ps.Name ASC, p.ListPrice DESC, p.ProductID ASC;
```

**Remember: **Join Product to Subcategory, then Subcategory to Category.

### Q5. Finished goods above average price

**Task: **Find finished goods whose ListPrice is greater than the
average ListPrice of finished goods.

**Display: **ProductID, Name, ListPrice

**Sort: **ListPrice DESC, Name ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    ProductID,
    Name,
    ListPrice
FROM Production.Product
WHERE FinishedGoodsFlag = 1
  AND ListPrice > (
      SELECT AVG(ListPrice)
      FROM Production.Product
      WHERE FinishedGoodsFlag = 1
  )
ORDER BY ListPrice DESC, Name ASC;
```

**Remember: **The outer and inner queries both restrict the comparison
to finished goods.

## Paper 6 -- Batch 4 (AdventureWorks \| SQL Assessment)

*Source-based questions from the uploaded Batch 4 paper. The five
questions below are the 2-mark section; solutions use SQL Server
(T-SQL).*

### Q1. Territory-wise sales summary

**Task: **Using Sales.SalesOrderHeader, summarise orders placed during
calendar year 2013 for each TerritoryID. Show only territories with more
than 500 orders.

**Display: **TerritoryID, OrderCount, TotalRevenue (SUM of TotalDue
rounded to 2 decimals), AvgOrderValue (AVG of TotalDue rounded to 2
decimals)

**Sort: **TotalRevenue DESC, TerritoryID ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    TerritoryID,
    COUNT(*) AS OrderCount,
    CAST(ROUND(SUM(TotalDue), 2) AS DECIMAL(18,2)) AS TotalRevenue,
    CAST(ROUND(AVG(TotalDue), 2) AS DECIMAL(18,2)) AS AvgOrderValue
FROM Sales.SalesOrderHeader
WHERE OrderDate >= '2013-01-01'
  AND OrderDate < '2014-01-01'
GROUP BY TerritoryID
HAVING COUNT(*) > 500
ORDER BY TotalRevenue DESC, TerritoryID ASC;
```

**Simple explanation: **WHERE first keeps only orders from 2013. GROUP
BY makes one group per territory. COUNT, SUM and AVG calculate the
requested measures. HAVING removes territories with 500 or fewer orders.

**Remember: **Use a start date and the next year's start date. Do not
use YEAR(OrderDate) in the WHERE clause.

### Q2. Identifying lapsed customers

**Task: **Find customers who placed at least one order before
01-Jan-2013 but have not placed any order on or after 01-Jan-2013. Use
EXISTS and NOT EXISTS with correlated subqueries.

**Display: **CustomerID, TerritoryID, AccountNumber

**Sort: **TerritoryID ASC, CustomerID ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    c.CustomerID,
    c.TerritoryID,
    c.AccountNumber
FROM Sales.Customer AS c
WHERE EXISTS (
    SELECT 1
    FROM Sales.SalesOrderHeader AS h
    WHERE h.CustomerID = c.CustomerID
      AND h.OrderDate < '2013-01-01'
)
AND NOT EXISTS (
    SELECT 1
    FROM Sales.SalesOrderHeader AS h
    WHERE h.CustomerID = c.CustomerID
      AND h.OrderDate >= '2013-01-01'
)
ORDER BY c.TerritoryID ASC, c.CustomerID ASC;
```

**Simple explanation: **The first EXISTS checks that the customer has an
older order. The NOT EXISTS checks that the same customer has no order
dated 1-Jan-2013 or later. Both subqueries are correlated through
CustomerID.

**Remember: **EXISTS means at least one matching row exists. NOT EXISTS
means no matching row exists.

### Q3. Product price comparison using ALL

**Task: **Find every product in the Accessories category whose ListPrice
is greater than the ListPrice of every product in the Helmets
subcategory. Use the ALL operator.

**Display: **ProductID, ProductName, SubcategoryName, ListPrice

**Sort: **ListPrice DESC, ProductID ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    p.ProductID,
    p.Name AS ProductName,
    ps.Name AS SubcategoryName,
    p.ListPrice
FROM Production.Product AS p
INNER JOIN Production.ProductSubcategory AS ps
    ON ps.ProductSubcategoryID = p.ProductSubcategoryID
INNER JOIN Production.ProductCategory AS pc
    ON pc.ProductCategoryID = ps.ProductCategoryID
WHERE pc.Name = 'Accessories'
  AND p.ListPrice > ALL (
      SELECT hp.ListPrice
      FROM Production.Product AS hp
      INNER JOIN Production.ProductSubcategory AS hs
          ON hs.ProductSubcategoryID = hp.ProductSubcategoryID
      WHERE hs.Name = 'Helmets'
  )
ORDER BY p.ListPrice DESC, p.ProductID ASC;
```

**Simple explanation: **The outer query selects products in Accessories.
The subquery returns the prices of all Helmets products. Greater than
ALL means the Accessories product's price must be greater than every
price returned by that subquery.

**Remember: **ALL compares the outer value against every value returned
by the subquery.

### Q4. Most recent order for store customers

**Task: **Consider only store customers (StoreID IS NOT NULL) who have
placed at least one order. Return their most recent order. If multiple
orders share the latest OrderDate, choose the highest SalesOrderID. Use
correlated subqueries; do not use TOP or window functions.

**Display: **CustomerID, StoreID, SalesOrderID, OrderDate, TotalDue,
TotalOrders

**Sort: **CustomerID ASC

**Simple solution (SQL Server):**

``` sql
SELECT
    c.CustomerID,
    c.StoreID,
    h.SalesOrderID,
    h.OrderDate,
    h.TotalDue,
    (
        SELECT COUNT(*)
        FROM Sales.SalesOrderHeader AS x
        WHERE x.CustomerID = c.CustomerID
    ) AS TotalOrders
FROM Sales.Customer AS c
INNER JOIN Sales.SalesOrderHeader AS h
    ON h.CustomerID = c.CustomerID
WHERE c.StoreID IS NOT NULL
  AND NOT EXISTS (
      SELECT 1
      FROM Sales.SalesOrderHeader AS newer
      WHERE newer.CustomerID = h.CustomerID
        AND (
            newer.OrderDate > h.OrderDate
            OR (
                newer.OrderDate = h.OrderDate
                AND newer.SalesOrderID > h.SalesOrderID
            )
        )
  )
ORDER BY c.CustomerID ASC;
```

**Simple explanation: **The outer query joins store customers to their
orders. The NOT EXISTS subquery looks for a better (more recent) order
for the same customer: a later OrderDate, or the same date with a higher
SalesOrderID. If no such order exists, the current order is the
customer's latest one. The COUNT subquery counts all orders for that
customer.

**Remember: **This avoids TOP and window functions while applying the
required tie-break rule.

### Q5. Product subcategory revenue contribution

**Task: **For orders placed in calendar year 2013, calculate the revenue
(SUM of LineTotal) of every product subcategory. Also calculate each
category's total revenue and each subcategory's percentage contribution
to its category. Use CTEs or derived tables.

**Display: **CategoryName, SubcategoryName, SubcategoryRevenue (2
decimals), CategoryRevenue (2 decimals), ContributionPct (2 decimals)

**Sort: **CategoryName ASC, ContributionPct DESC, SubcategoryName ASC

**Simple solution (SQL Server):**

``` sql
WITH SubcategorySales AS (
    SELECT
        pc.ProductCategoryID,
        pc.Name AS CategoryName,
        ps.Name AS SubcategoryName,
        SUM(d.LineTotal) AS SubcategoryRevenue
    FROM Sales.SalesOrderHeader AS h
    INNER JOIN Sales.SalesOrderDetail AS d
        ON d.SalesOrderID = h.SalesOrderID
    INNER JOIN Production.Product AS p
        ON p.ProductID = d.ProductID
    INNER JOIN Production.ProductSubcategory AS ps
        ON ps.ProductSubcategoryID = p.ProductSubcategoryID
    INNER JOIN Production.ProductCategory AS pc
        ON pc.ProductCategoryID = ps.ProductCategoryID
    WHERE h.OrderDate >= '2013-01-01'
      AND h.OrderDate < '2014-01-01'
    GROUP BY
        pc.ProductCategoryID,
        pc.Name,
        ps.Name
),
CategoryTotals AS (
    SELECT
        ProductCategoryID,
        SUM(SubcategoryRevenue) AS CategoryRevenue
    FROM SubcategorySales
    GROUP BY ProductCategoryID
)
SELECT
    s.CategoryName,
    s.SubcategoryName,
    CAST(ROUND(s.SubcategoryRevenue, 2) AS DECIMAL(18,2)) AS SubcategoryRevenue,
    CAST(ROUND(c.CategoryRevenue, 2) AS DECIMAL(18,2)) AS CategoryRevenue,
    CAST(ROUND(
        s.SubcategoryRevenue * 100.0 / NULLIF(c.CategoryRevenue, 0), 2
    ) AS DECIMAL(10,2)) AS ContributionPct
FROM SubcategorySales AS s
INNER JOIN CategoryTotals AS c
    ON c.ProductCategoryID = s.ProductCategoryID
ORDER BY
    s.CategoryName ASC,
    ContributionPct DESC,
    s.SubcategoryName ASC;
```

**Simple explanation: **The first CTE calculates 2013 revenue for each
subcategory. The second CTE adds those subcategory revenues to get the
total for each category. The final SELECT joins both results and
calculates the percentage: subcategory revenue × 100 ÷ category revenue.

**Remember: **NULLIF protects against division by zero. The date filter
includes all 2013 dates, even when OrderDate contains a time.

## Final 2-Mark Revision Checklist

-   [ ] SELECT columns in the exact order requested

-   [ ] WHERE with AND / OR and parentheses

-   [ ] LIKE patterns: starts with, ends with, contains

-   [ ] BETWEEN inclusive boundaries

-   [ ] IN and NOT IN

-   [ ] DISTINCT to remove duplicates

-   [ ] COUNT, SUM, AVG, MIN, MAX

-   [ ] GROUP BY and HAVING

-   [ ] CASE WHEN classification

-   [ ] INNER JOIN across related tables

-   [ ] Scalar subqueries using AVG and MAX

-   [ ] Correlated subqueries using outer-table aliases

-   [ ] EXISTS and NOT EXISTS

-   [ ] Date range filtering using \>= start and \< next period

-   [ ] RANK and window aggregates where included in a paper

-   [ ] Correct ORDER BY columns and ASC/DESC direction

-   [ ] SQL Server syntax: TOP, no backticks

## Exam strategy

For every 2-mark question, spend a few seconds identifying the required
table, output columns, filters, grouping (if any), and sorting. Then
write the query in this order: SELECT → FROM → JOIN → WHERE → GROUP BY →
HAVING → ORDER BY. Before submitting, check spelling of column names and
whether the question asks for distinct rows.
