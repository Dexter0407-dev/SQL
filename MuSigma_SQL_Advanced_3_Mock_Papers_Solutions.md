# MU-SIGMA SQL Advanced -- 3 Mock Papers: Solutions and Explanations

**SQL dialect:** Microsoft SQL Server (T-SQL)\
**Companion file:** `MuSigma_SQL_Advanced_3_Mock_Papers_With_Schemas.md`

> These are model solutions. Other valid SQL Server queries may also
> produce the correct result. Read the question requirements carefully,
> especially date boundaries, ties, NULL handling and output ordering.

------------------------------------------------------------------------

# Mock Paper 1 -- Medium to Difficult

## Section A -- 2 Marks Each

### Q1. Department employee count

``` sql
SELECT
    d.DepartmentID,
    d.Name AS DepartmentName,
    COUNT(edh.BusinessEntityID) AS EmployeeCount
FROM HumanResources.Department AS d
JOIN HumanResources.EmployeeDepartmentHistory AS edh
    ON d.DepartmentID = edh.DepartmentID
WHERE edh.EndDate IS NULL
GROUP BY
    d.DepartmentID,
    d.Name
HAVING COUNT(edh.BusinessEntityID) >= 4
ORDER BY
    EmployeeCount DESC,
    d.DepartmentID ASC;
```

**Explanation:** `EndDate IS NULL` keeps active assignments. `GROUP BY`
calculates the count for each department, and `HAVING` filters
departments with at least four active employees.

### Q2. Employees hired in a date range

``` sql
SELECT
    BusinessEntityID,
    JobTitle,
    HireDate
FROM HumanResources.Employee
WHERE HireDate >= '2012-01-01'
  AND HireDate < '2013-01-01'
  AND JobTitle LIKE '%Engineer%'
ORDER BY HireDate ASC;
```

**Explanation:** The half-open date range includes all dates in 2012,
including any time component, without applying a function to `HireDate`.

### Q3. Pay-rate classification

``` sql
SELECT
    BusinessEntityID,
    Rate,
    CASE
        WHEN Rate >= 60 THEN 'High'
        WHEN Rate >= 30 THEN 'Medium'
        ELSE 'Low'
    END AS PayBand
FROM HumanResources.EmployeePayHistory
ORDER BY Rate DESC;
```

**Explanation:** `CASE` checks conditions from top to bottom. After the
`Rate >= 60` condition, the second condition covers rates from 30 up to
(but not including) 60.

### Q4. City filter

``` sql
SELECT DISTINCT
    City
FROM Person.Address
WHERE City LIKE 'S%'
ORDER BY City ASC;
```

**Explanation:** `DISTINCT` removes repeated city names. `LIKE 'S%'`
finds cities beginning with S.

### Q5. Employees above average vacation hours

``` sql
SELECT
    BusinessEntityID,
    JobTitle,
    VacationHours
FROM HumanResources.Employee
WHERE CurrentFlag = 1
  AND VacationHours > (
      SELECT AVG(VacationHours)
      FROM HumanResources.Employee
      WHERE CurrentFlag = 1
  )
ORDER BY VacationHours DESC;
```

**Explanation:** The scalar subquery calculates the average vacation
hours for current employees. The outer query returns current employees
whose value is greater than that average.

## Section B -- 5 Marks Each

### Q6. Department-wise latest pay ranking

``` sql
WITH LatestPay AS (
    SELECT
        BusinessEntityID,
        Rate,
        ROW_NUMBER() OVER (
            PARTITION BY BusinessEntityID
            ORDER BY RateChangeDate DESC
        ) AS PayRow
    FROM HumanResources.EmployeePayHistory
),
ActiveEmployees AS (
    SELECT
        edh.DepartmentID,
        edh.BusinessEntityID,
        lp.Rate
    FROM HumanResources.EmployeeDepartmentHistory AS edh
    JOIN LatestPay AS lp
        ON edh.BusinessEntityID = lp.BusinessEntityID
    WHERE edh.EndDate IS NULL
      AND lp.PayRow = 1
),
DepartmentRanking AS (
    SELECT
        d.Name AS DepartmentName,
        ae.BusinessEntityID,
        ae.Rate AS LatestRate,
        RANK() OVER (
            PARTITION BY ae.DepartmentID
            ORDER BY ae.Rate DESC
        ) AS PayRank
    FROM ActiveEmployees AS ae
    JOIN HumanResources.Department AS d
        ON ae.DepartmentID = d.DepartmentID
)
SELECT
    DepartmentName,
    BusinessEntityID,
    LatestRate,
    PayRank
FROM DepartmentRanking
WHERE PayRank <= 2
ORDER BY
    DepartmentName ASC,
    PayRank ASC,
    BusinessEntityID ASC;
```

**Explanation:** 1. `LatestPay` assigns row number 1 to each employee's
most recent pay record. 2. `ActiveEmployees` keeps only active
department assignments and each employee's latest rate. 3.
`DepartmentRanking` ranks employees within each department by latest
rate. 4. `RANK()` preserves ties. The final filter keeps ranks 1 and 2.

### Q7. Employees with no pay increase

``` sql
WITH PayOrder AS (
    SELECT
        BusinessEntityID,
        Rate,
        RateChangeDate,
        ROW_NUMBER() OVER (
            PARTITION BY BusinessEntityID
            ORDER BY RateChangeDate ASC
        ) AS FirstRow,
        ROW_NUMBER() OVER (
            PARTITION BY BusinessEntityID
            ORDER BY RateChangeDate DESC
        ) AS LatestRow,
        COUNT(*) OVER (
            PARTITION BY BusinessEntityID
        ) AS PayRecordCount
    FROM HumanResources.EmployeePayHistory
)
SELECT
    BusinessEntityID,
    MAX(CASE WHEN FirstRow = 1 THEN Rate END) AS FirstRate,
    MAX(CASE WHEN LatestRow = 1 THEN Rate END) AS LatestRate,
    MAX(PayRecordCount) AS PayRecordCount
FROM PayOrder
GROUP BY BusinessEntityID
HAVING MAX(PayRecordCount) >= 2
   AND MAX(CASE WHEN LatestRow = 1 THEN Rate END)
       <= MAX(CASE WHEN FirstRow = 1 THEN Rate END)
ORDER BY BusinessEntityID ASC;
```

**Explanation:** Two row numbers identify the earliest and latest
records by date. The conditional `MAX` expressions extract those rates.
`HAVING` keeps employees with at least two records whose latest rate is
not greater than their first rate.

### Q8. Department pay analysis

``` sql
WITH LatestPay AS (
    SELECT
        BusinessEntityID,
        Rate,
        ROW_NUMBER() OVER (
            PARTITION BY BusinessEntityID
            ORDER BY RateChangeDate DESC
        ) AS PayRow
    FROM HumanResources.EmployeePayHistory
),
EmployeeDepartmentPay AS (
    SELECT
        edh.DepartmentID,
        edh.BusinessEntityID,
        lp.Rate
    FROM HumanResources.EmployeeDepartmentHistory AS edh
    JOIN LatestPay AS lp
        ON edh.BusinessEntityID = lp.BusinessEntityID
    WHERE edh.EndDate IS NULL
      AND lp.PayRow = 1
)
SELECT
    d.Name AS DepartmentName,
    COUNT(*) AS EmployeeCount,
    CAST(AVG(edp.Rate) AS DECIMAL(10, 2)) AS AverageLatestRate,
    MAX(edp.Rate) AS HighestLatestRate
FROM EmployeeDepartmentPay AS edp
JOIN HumanResources.Department AS d
    ON edp.DepartmentID = d.DepartmentID
GROUP BY
    d.DepartmentID,
    d.Name
HAVING COUNT(*) >= 3
   AND AVG(edp.Rate) > 35
ORDER BY
    AverageLatestRate DESC,
    DepartmentName ASC;
```

**Explanation:** The first CTE selects one latest pay record per
employee. The second joins that rate to the employee's active
department. The final query aggregates employee-level latest rates, not
all historical pay records.

------------------------------------------------------------------------

# Mock Paper 2 -- Hard

## Section A -- 2 Marks Each

### Q1. Orders above online average

``` sql
SELECT
    SalesOrderID,
    OrderDate,
    CustomerID,
    TotalDue
FROM Sales.SalesOrderHeader
WHERE TotalDue > (
    SELECT AVG(TotalDue)
    FROM Sales.SalesOrderHeader
    WHERE OnlineOrderFlag = 1
      AND OrderDate >= '2013-01-01'
      AND OrderDate < '2014-01-01'
)
ORDER BY TotalDue DESC;
```

**Explanation:** The subquery calculates the average for online orders
in 2013. The outer query compares all sales orders against that average.

### Q2. Customers with repeat purchases

``` sql
SELECT
    CustomerID,
    COUNT(*) AS OrderCount
FROM Sales.SalesOrderHeader
WHERE OrderDate >= '2013-01-01'
  AND OrderDate < '2014-01-01'
GROUP BY CustomerID
HAVING COUNT(*) >= 5
ORDER BY
    OrderCount DESC,
    CustomerID ASC;
```

**Explanation:** Group orders by customer, then use `HAVING` to keep
customers with at least five orders.

### Q3. Products never sold

``` sql
SELECT
    p.ProductID,
    p.Name,
    p.ListPrice
FROM Production.Product AS p
WHERE p.FinishedGoodsFlag = 1
  AND p.SellEndDate IS NULL
  AND NOT EXISTS (
      SELECT 1
      FROM Sales.SalesOrderDetail AS sod
      WHERE sod.ProductID = p.ProductID
  )
ORDER BY
    p.ListPrice DESC,
    p.ProductID ASC;
```

**Explanation:** `NOT EXISTS` checks that no sales detail row exists for
the product. `SellEndDate IS NULL` means the product is still on sale.

### Q4. Product price band

``` sql
SELECT
    ProductID,
    Name,
    ListPrice,
    CASE
        WHEN ListPrice >= 2000 THEN 'Premium'
        WHEN ListPrice >= 500 THEN 'Standard'
        ELSE 'Budget'
    END AS PriceBand
FROM Production.Product
WHERE ListPrice > 0
ORDER BY ListPrice DESC;
```

**Explanation:** The ordered `CASE` conditions classify positive prices
into the three requested bands.

### Q5. Territory revenue

``` sql
SELECT
    TerritoryID,
    COUNT(*) AS OrderCount,
    SUM(TotalDue) AS TotalRevenue
FROM Sales.SalesOrderHeader
WHERE OrderDate >= '2013-01-01'
  AND OrderDate < '2014-01-01'
  AND TerritoryID IS NOT NULL
GROUP BY TerritoryID
HAVING COUNT(*) > 100
ORDER BY TotalRevenue DESC;
```

**Explanation:** Orders are grouped by territory. `HAVING` filters
groups with more than 100 orders. NULL territory IDs are excluded
because the output is territory-wise.

## Section B -- 5 Marks Each

### Q6. Customer spending compared with territory average

``` sql
WITH CustomerSpend AS (
    SELECT
        TerritoryID,
        CustomerID,
        SUM(TotalDue) AS CustomerSpend
    FROM Sales.SalesOrderHeader
    WHERE OrderDate >= '2013-01-01'
      AND OrderDate < '2014-01-01'
      AND TerritoryID IS NOT NULL
    GROUP BY
        TerritoryID,
        CustomerID
),
TerritoryAverage AS (
    SELECT
        TerritoryID,
        AVG(CustomerSpend) AS TerritoryAverageSpend
    FROM CustomerSpend
    GROUP BY TerritoryID
)
SELECT
    cs.TerritoryID,
    cs.CustomerID,
    CAST(cs.CustomerSpend AS DECIMAL(18, 2)) AS CustomerSpend,
    CAST(ta.TerritoryAverageSpend AS DECIMAL(18, 2))
        AS TerritoryAverageSpend
FROM CustomerSpend AS cs
JOIN TerritoryAverage AS ta
    ON cs.TerritoryID = ta.TerritoryID
WHERE cs.CustomerSpend > ta.TerritoryAverageSpend
ORDER BY
    cs.TerritoryID ASC,
    cs.CustomerSpend DESC;
```

**Explanation:** First calculate one total per customer per territory.
Then average those customer totals within each territory. Comparing the
two CTEs ensures the average is based on customer-level spend, not
individual orders.

### Q7. Top products by category, including ties

``` sql
WITH ProductRanking AS (
    SELECT
        pc.Name AS CategoryName,
        p.ProductID,
        p.Name AS ProductName,
        p.ListPrice,
        DENSE_RANK() OVER (
            PARTITION BY pc.ProductCategoryID
            ORDER BY p.ListPrice DESC
        ) AS PriceRank
    FROM Production.Product AS p
    JOIN Production.ProductSubcategory AS ps
        ON p.ProductSubcategoryID = ps.ProductSubcategoryID
    JOIN Production.ProductCategory AS pc
        ON ps.ProductCategoryID = pc.ProductCategoryID
    WHERE p.FinishedGoodsFlag = 1
      AND p.ListPrice > 0
)
SELECT
    CategoryName,
    ProductID,
    ProductName,
    ListPrice,
    PriceRank
FROM ProductRanking
WHERE PriceRank <= 2
ORDER BY
    CategoryName ASC,
    PriceRank ASC,
    ProductID ASC;
```

**Explanation:** `DENSE_RANK()` assigns the same rank to products with
the same price and does not skip the next rank. Filtering ranks 1 and 2
returns the top two distinct price levels, including ties.

### Q8. Territory growth analysis

``` sql
WITH Rev2012 AS (
    SELECT
        TerritoryID,
        SUM(TotalDue) AS Revenue2012
    FROM Sales.SalesOrderHeader
    WHERE OrderDate >= '2012-01-01'
      AND OrderDate < '2013-01-01'
      AND TerritoryID IS NOT NULL
    GROUP BY TerritoryID
),
Rev2013 AS (
    SELECT
        TerritoryID,
        SUM(TotalDue) AS Revenue2013
    FROM Sales.SalesOrderHeader
    WHERE OrderDate >= '2013-01-01'
      AND OrderDate < '2014-01-01'
      AND TerritoryID IS NOT NULL
    GROUP BY TerritoryID
),
Growth AS (
    SELECT
        r12.TerritoryID,
        r12.Revenue2012,
        r13.Revenue2013,
        (r13.Revenue2013 - r12.Revenue2012) * 100.0
            / NULLIF(r12.Revenue2012, 0) AS GrowthPct
    FROM Rev2012 AS r12
    JOIN Rev2013 AS r13
        ON r12.TerritoryID = r13.TerritoryID
)
SELECT
    TerritoryID,
    CAST(Revenue2012 AS DECIMAL(18, 2)) AS Revenue2012,
    CAST(Revenue2013 AS DECIMAL(18, 2)) AS Revenue2013,
    CAST(GrowthPct AS DECIMAL(10, 2)) AS GrowthPct
FROM Growth
WHERE GrowthPct >= 20
ORDER BY
    GrowthPct DESC,
    TerritoryID ASC;
```

**Explanation:** Each CTE calculates revenue for one year. The two
yearly totals are joined by territory. `NULLIF` protects against
division by zero. The query returns growth of at least 20%.

------------------------------------------------------------------------

# Mock Paper 3 -- Hard

## Section A -- 2 Marks Each

### Q1. Vendors with high purchase spend

``` sql
SELECT
    VendorID,
    SUM(TotalDue) AS TotalSpend
FROM Purchasing.PurchaseOrderHeader
GROUP BY VendorID
HAVING SUM(TotalDue) > 100000
ORDER BY TotalSpend DESC;
```

**Explanation:** `SUM(TotalDue)` calculates total spend per vendor.
`HAVING` filters vendors whose spend exceeds 100,000.

### Q2. Purchase order detail comparison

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

**Explanation:** `ANY` means the condition must be true for at least one
value returned by the subquery. Therefore, a row is selected when its
unit price is lower than at least one unit price for ProductID 1.

### Q3. Vendors with no purchase orders

``` sql
SELECT
    v.BusinessEntityID,
    v.Name
FROM Purchasing.Vendor AS v
WHERE NOT EXISTS (
    SELECT 1
    FROM Purchasing.PurchaseOrderHeader AS poh
    WHERE poh.VendorID = v.BusinessEntityID
)
ORDER BY v.BusinessEntityID ASC;
```

**Explanation:** `NOT EXISTS` returns vendors for whom no matching
purchase order header exists.

### Q4. Product subcategory average

``` sql
SELECT
    p.ProductID,
    p.Name,
    p.ProductSubcategoryID,
    p.ListPrice
FROM Production.Product AS p
WHERE p.ListPrice > (
    SELECT AVG(p2.ListPrice)
    FROM Production.Product AS p2
    WHERE p2.ProductSubcategoryID = p.ProductSubcategoryID
      AND p2.ListPrice > 0
)
AND p.ProductSubcategoryID IS NOT NULL
AND p.ListPrice > 0
ORDER BY
    p.ProductSubcategoryID ASC,
    p.ListPrice DESC;
```

**Explanation:** This is a correlated subquery. For each product, the
inner query calculates the average positive price for that same
subcategory. Products above their own subcategory average are returned.

### Q5. Purchase order status classification

``` sql
SELECT
    PurchaseOrderID,
    VendorID,
    Status,
    CASE
        WHEN Status = 1 THEN 'Pending'
        WHEN Status = 2 THEN 'Approved'
        WHEN Status = 3 THEN 'Rejected'
        WHEN Status = 4 THEN 'Complete'
        ELSE 'Other'
    END AS StatusLabel
FROM Purchasing.PurchaseOrderHeader
ORDER BY PurchaseOrderID ASC;
```

**Explanation:** `CASE` maps each status code to its requested text
label. Any code not listed is classified as `Other`.

## Section B -- 5 Marks Each

### Q6. Vendor spend and highest-value purchase order

``` sql
WITH VendorSpend AS (
    SELECT
        VendorID,
        SUM(TotalDue) AS TotalSpend
    FROM Purchasing.PurchaseOrderHeader
    GROUP BY VendorID
    HAVING SUM(TotalDue) > 200000
),
OrderRanking AS (
    SELECT
        poh.VendorID,
        poh.PurchaseOrderID,
        poh.TotalDue,
        ROW_NUMBER() OVER (
            PARTITION BY poh.VendorID
            ORDER BY poh.TotalDue DESC, poh.PurchaseOrderID ASC
        ) AS OrderRank
    FROM Purchasing.PurchaseOrderHeader AS poh
)
SELECT
    vs.VendorID,
    v.Name AS VendorName,
    vs.TotalSpend,
    orank.PurchaseOrderID,
    orank.TotalDue AS HighestOrderValue
FROM VendorSpend AS vs
JOIN Purchasing.Vendor AS v
    ON vs.VendorID = v.BusinessEntityID
JOIN OrderRanking AS orank
    ON vs.VendorID = orank.VendorID
WHERE orank.OrderRank = 1
ORDER BY
    vs.TotalSpend DESC,
    vs.VendorID ASC;
```

**Explanation:** `VendorSpend` identifies qualifying vendors.
`OrderRanking` ranks each vendor's purchase orders by value. The second
sort key, `PurchaseOrderID ASC`, selects the lowest ID when highest
order values tie. `ROW_NUMBER()` ensures one order per vendor.

### Q7. Product rejection analysis

``` sql
WITH ProductQuality AS (
    SELECT
        ProductID,
        SUM(OrderQty) AS TotalOrderedQty,
        SUM(RejectedQty) AS TotalRejectedQty
    FROM Purchasing.PurchaseOrderDetail
    GROUP BY ProductID
)
SELECT
    pq.ProductID,
    p.Name AS ProductName,
    pq.TotalOrderedQty,
    pq.TotalRejectedQty,
    CAST(
        pq.TotalRejectedQty * 100.0
        / NULLIF(pq.TotalOrderedQty, 0)
        AS DECIMAL(10, 2)
    ) AS RejectionPct
FROM ProductQuality AS pq
JOIN Production.Product AS p
    ON pq.ProductID = p.ProductID
WHERE pq.TotalOrderedQty >= 100
  AND pq.TotalRejectedQty * 100.0
      / NULLIF(pq.TotalOrderedQty, 0) > 5
ORDER BY
    RejectionPct DESC,
    pq.ProductID ASC;
```

**Explanation:** The CTE aggregates ordered and rejected quantities per
product. The percentage is calculated from the aggregated totals.
`NULLIF` prevents division by zero, and the outer query filters products
meeting both thresholds.

### Q8. Vendor performance ranking by year

``` sql
WITH VendorPerformance AS (
    SELECT
        poh.VendorID,
        v.Name AS VendorName,
        v.CreditRating,
        COUNT(*) AS OrderCount,
        SUM(poh.TotalDue) AS TotalSpend,
        AVG(poh.TotalDue) AS AverageOrderValue
    FROM Purchasing.PurchaseOrderHeader AS poh
    JOIN Purchasing.Vendor AS v
        ON poh.VendorID = v.BusinessEntityID
    WHERE poh.OrderDate >= '2013-01-01'
      AND poh.OrderDate < '2014-01-01'
    GROUP BY
        poh.VendorID,
        v.Name,
        v.CreditRating
),
VendorRanking AS (
    SELECT
        CreditRating,
        VendorID,
        VendorName,
        OrderCount,
        TotalSpend,
        AverageOrderValue,
        DENSE_RANK() OVER (
            PARTITION BY CreditRating
            ORDER BY TotalSpend DESC
        ) AS SpendRank
    FROM VendorPerformance
)
SELECT
    CreditRating,
    VendorID,
    VendorName,
    OrderCount,
    CAST(TotalSpend AS DECIMAL(18, 2)) AS TotalSpend,
    CAST(AverageOrderValue AS DECIMAL(18, 2)) AS AverageOrderValue,
    SpendRank
FROM VendorRanking
WHERE SpendRank <= 3
ORDER BY
    CreditRating ASC,
    SpendRank ASC,
    VendorID ASC;
```

**Explanation:** `VendorPerformance` calculates one row per vendor for
2013. `DENSE_RANK()` ranks vendors within each credit rating by total
spend. Filtering `SpendRank <= 3` includes ties at rank 3.

------------------------------------------------------------------------

## Important exam reminders

1.  **WHERE vs HAVING:** `WHERE` filters individual rows before
    grouping; `HAVING` filters grouped results.
2.  **Latest record:** Use `ROW_NUMBER()` ordered by the relevant date
    descending, then filter row number 1.
3.  **Ties:** Use `RANK()` or `DENSE_RANK()` when ties must be
    preserved. Use `ROW_NUMBER()` when exactly one row is required and a
    tie-breaker is specified.
4.  **NOT EXISTS:** Useful for finding records with no matching row in
    another table.
5.  **Date filtering:** Prefer `>= start_date AND < next_year_date`
    instead of applying `YEAR()` to the date column.
6.  **Division by zero:** Use `NULLIF(denominator, 0)`.
7.  **Aliases:** In SQL Server, an alias created in `SELECT` is
    generally not available in `WHERE` or `HAVING`. Use a CTE or repeat
    the expression.
8.  **Output requirements:** Match requested columns, aliases, rounding
    and sort order exactly.
