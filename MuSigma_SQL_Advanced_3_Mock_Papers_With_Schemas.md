# MU-SIGMA SQL Advanced -- Mock Assessment Papers

**SQL dialect:** Microsoft SQL Server (T-SQL)\
**Duration per paper:** 60 minutes\
**Total marks per paper:** 25\
**Structure:** Section A -- 5 questions × 2 marks = 10; Section B -- 3
questions × 5 marks = 15

## Instructions

-   Attempt each paper independently in 60 minutes.
-   Use only the tables and columns listed in that paper's schema.
-   Follow the requested output columns, aliases, sorting and
    restrictions exactly.
-   Use SQL Server syntax: `TOP`, `ISNULL`, `DATEADD`, `DATEDIFF`,
    `EXISTS`, CTEs and window functions where appropriate.
-   Unless a question explicitly asks otherwise, do not assume that IDs
    are unique across unrelated tables.
-   Questions are intentionally mixed: some are direct, some require
    multiple steps, and some are challenging.

------------------------------------------------------------------------

# Mock Paper 1 -- Medium to Difficult

**Duration:** 60 minutes \| **Marks:** 25

## Schema provided

### 1. `HumanResources.Employee`

  Column               Description
  -------------------- -----------------------------
  `BusinessEntityID`   Employee identifier (PK)
  `JobTitle`           Employee job title
  `BirthDate`          Date of birth
  `MaritalStatus`      Marital status
  `Gender`             Gender
  `HireDate`           Date hired
  `SalariedFlag`       Salary indicator
  `VacationHours`      Available vacation hours
  `SickLeaveHours`     Available sick leave hours
  `CurrentFlag`        Whether employee is current

### 2. `HumanResources.Department`

  Column           Description
  ---------------- ----------------------------
  `DepartmentID`   Department identifier (PK)
  `Name`           Department name
  `GroupName`      Department group
  `ModifiedDate`   Last modified date

### 3. `HumanResources.EmployeeDepartmentHistory`

  Column               Description
  -------------------- ------------------------------------------
  `BusinessEntityID`   Employee identifier (FK)
  `DepartmentID`       Department identifier (FK)
  `ShiftID`            Shift identifier
  `StartDate`          Assignment start date
  `EndDate`            Assignment end date; `NULL` means active

### 4. `HumanResources.EmployeePayHistory`

  Column               Description
  -------------------- --------------------------
  `BusinessEntityID`   Employee identifier (FK)
  `RateChangeDate`     Date pay rate changed
  `Rate`               Hourly pay rate
  `PayFrequency`       Pay frequency

### 5. `Person.Person`

  Column               Description
  -------------------- ----------------------------
  `BusinessEntityID`   Person identifier (PK)
  `PersonType`         Person type
  `FirstName`          First name
  `LastName`           Last name
  `EmailPromotion`     Email promotion preference

### 6. `Person.EmailAddress`

  Column               Description
  -------------------- ------------------------
  `BusinessEntityID`   Person identifier (FK)
  `EmailAddressID`     Email identifier (PK)
  `EmailAddress`       Email address

### 7. `Person.BusinessEntityAddress`

  Column               Description
  -------------------- ----------------------------
  `BusinessEntityID`   Person/business identifier
  `AddressID`          Address identifier
  `AddressTypeID`      Address type identifier

### 8. `Person.Address`

  Column              Description
  ------------------- ---------------------------
  `AddressID`         Address identifier (PK)
  `City`              City
  `StateProvinceID`   State/province identifier
  `PostalCode`        Postal code

## Section A -- Short SQL Questions (5 × 2 = 10 marks)

### Q1. Department employee count

Display each department's `DepartmentID`, department `Name` and number
of currently active employees. Include only departments having at least
4 active employees.

**Output:** `DepartmentID`, `DepartmentName`, `EmployeeCount`\
**Sort:** `EmployeeCount` descending, then `DepartmentID` ascending.

### Q2. Employees hired in a date range

Find employees hired during calendar year 2012 whose `JobTitle` contains
the word `Engineer`.

**Output:** `BusinessEntityID`, `JobTitle`, `HireDate`\
**Sort:** `HireDate` ascending.

### Q3. Pay-rate classification

Classify each pay-history record using `CASE`:

-   `High` when `Rate` \>= 60
-   `Medium` when `Rate` \>= 30 and \< 60
-   `Low` when `Rate` \< 30

**Output:** `BusinessEntityID`, `Rate`, `PayBand`\
**Sort:** `Rate` descending.

### Q4. City filter

Display distinct cities beginning with `S` from `Person.Address`.

**Output:** `City`\
**Sort:** `City` ascending.

### Q5. Employees above average vacation hours

Find employees whose `VacationHours` are greater than the average
`VacationHours` of all current employees.

**Output:** `BusinessEntityID`, `JobTitle`, `VacationHours`\
**Sort:** `VacationHours` descending.

## Section B -- Advanced SQL Questions (3 × 5 = 15 marks)

### Q6. Department-wise latest pay ranking

For every employee with an active department assignment, identify their
latest pay-history record using `RateChangeDate`. Then rank employees
within each department by their latest `Rate` using `RANK()`.

Return only employees whose rank is 1 or 2. Preserve ties.

**Output:** `DepartmentName`, `BusinessEntityID`, `LatestRate`,
`PayRank`\
**Sort:** `DepartmentName` ascending, `PayRank` ascending,
`BusinessEntityID` ascending.

**Requirements:** - Use a CTE or derived table. - Use `ROW_NUMBER()` or
an equivalent method to select the latest pay record per employee. - Use
`RANK()` for the department ranking.

### Q7. Employees with no pay increase

Identify employees who have at least two pay-history records but whose
latest pay rate is not greater than their earliest pay rate.

**Output:** `BusinessEntityID`, `FirstRate`, `LatestRate`,
`PayRecordCount`\
**Sort:** `BusinessEntityID` ascending.

**Requirements:** - Use a CTE or derived table. - Determine earliest and
latest rates based on `RateChangeDate`, not on the minimum or maximum
rate. - Handle employees with multiple pay records correctly.

### Q8. Department pay analysis

For each department, calculate: - Number of currently active
employees. - Average of each active employee's latest pay rate. -
Highest latest pay rate in that department.

Return only departments with at least 3 active employees and an average
latest pay rate greater than 35. Round the average to 2 decimal places.

**Output:** `DepartmentName`, `EmployeeCount`, `AverageLatestRate`,
`HighestLatestRate`\
**Sort:** `AverageLatestRate` descending, then `DepartmentName`
ascending.

**Requirements:** - Use active department assignments only
(`EndDate IS NULL`). - Use each employee's latest pay record only; do
not average all historical pay records. - Use CTEs or derived tables.

------------------------------------------------------------------------

# Mock Paper 2 -- Hard

**Duration:** 60 minutes \| **Marks:** 25

## Schema provided

### 1. `Sales.SalesOrderHeader`

  Column              Description
  ------------------- --------------------------------------
  `SalesOrderID`      Sales order identifier (PK)
  `RevisionNumber`    Revision number
  `OrderDate`         Order date
  `DueDate`           Due date
  `ShipDate`          Ship date
  `Status`            Order status
  `OnlineOrderFlag`   Online order indicator
  `CustomerID`        Customer identifier (FK)
  `SalesPersonID`     Salesperson identifier (nullable FK)
  `TerritoryID`       Territory identifier (nullable FK)
  `SubTotal`          Order subtotal
  `TaxAmt`            Tax amount
  `Freight`           Freight amount
  `TotalDue`          Final order amount

### 2. `Sales.SalesOrderDetail`

  Column                 Description
  ---------------------- ------------------------------
  `SalesOrderID`         Sales order identifier (FK)
  `SalesOrderDetailID`   Order detail identifier (PK)
  `OrderQty`             Quantity ordered
  `ProductID`            Product identifier (FK)
  `UnitPrice`            Unit price
  `UnitPriceDiscount`    Discount amount/rate
  `LineTotal`            Extended line total

### 3. `Sales.Customer`

  Column            Description
  ----------------- ---------------------------------
  `CustomerID`      Customer identifier (PK)
  `PersonID`        Person identifier (nullable)
  `StoreID`         Store identifier (nullable)
  `TerritoryID`     Territory identifier (nullable)
  `AccountNumber`   Customer account number

### 4. `Sales.SalesTerritory`

  Column                Description
  --------------------- ---------------------------
  `TerritoryID`         Territory identifier (PK)
  `Name`                Territory name
  `CountryRegionCode`   Country/region code
  `Group`               Territory group
  `SalesYTD`            Year-to-date sales
  `SalesLastYear`       Previous-year sales

### 5. `Production.Product`

  Column                   Description
  ------------------------ ----------------------------------------------
  `ProductID`              Product identifier (PK)
  `Name`                   Product name
  `ProductNumber`          Product number
  `MakeFlag`               Manufactured indicator
  `FinishedGoodsFlag`      Finished goods indicator
  `Color`                  Product color
  `SafetyStockLevel`       Safety stock
  `ReorderPoint`           Reorder point
  `StandardCost`           Standard cost
  `ListPrice`              List price
  `SellStartDate`          Start of sale date
  `SellEndDate`            End of sale date; `NULL` means still on sale
  `ProductSubcategoryID`   Subcategory identifier

### 6. `Production.ProductSubcategory`

  Column                   Description
  ------------------------ -----------------------------
  `ProductSubcategoryID`   Subcategory identifier (PK)
  `ProductCategoryID`      Category identifier (FK)
  `Name`                   Subcategory name

### 7. `Production.ProductCategory`

  Column                Description
  --------------------- --------------------------
  `ProductCategoryID`   Category identifier (PK)
  `Name`                Category name

## Section A -- Short SQL Questions (5 × 2 = 10 marks)

### Q1. Orders above online average

Display sales orders whose `TotalDue` is greater than the average
`TotalDue` of online orders (`OnlineOrderFlag = 1`) placed during 2013.

**Output:** `SalesOrderID`, `OrderDate`, `CustomerID`, `TotalDue`\
**Sort:** `TotalDue` descending.

### Q2. Customers with repeat purchases

Find customers who placed at least 5 orders during 2013.

**Output:** `CustomerID`, `OrderCount`\
**Sort:** `OrderCount` descending, then `CustomerID` ascending.

### Q3. Products never sold

Find finished goods that are still on sale but have never appeared in
`Sales.SalesOrderDetail`.

**Output:** `ProductID`, `Name`, `ListPrice`\
**Sort:** `ListPrice` descending, then `ProductID` ascending.

### Q4. Product price band

Classify products with `ListPrice` greater than 0:

-   `Premium` when `ListPrice` \>= 2000
-   `Standard` when `ListPrice` \>= 500 and \< 2000
-   `Budget` when `ListPrice` \< 500

**Output:** `ProductID`, `Name`, `ListPrice`, `PriceBand`\
**Sort:** `ListPrice` descending.

### Q5. Territory revenue

Calculate order count and total revenue per territory for orders placed
during 2013. Include only territories with more than 100 orders.

**Output:** `TerritoryID`, `OrderCount`, `TotalRevenue`\
**Sort:** `TotalRevenue` descending.

## Section B -- Advanced SQL Questions (3 × 5 = 15 marks)

### Q6. Customer spending compared with territory average

Using orders placed during 2013: 1. Calculate total spend per customer
within each territory. 2. Calculate the average customer spend for each
territory. 3. Return customers whose spend is greater than the average
spend of customers in their own territory.

**Output:** `TerritoryID`, `CustomerID`, `CustomerSpend`,
`TerritoryAverageSpend`\
Round monetary values to 2 decimal places.

**Sort:** `TerritoryID` ascending, `CustomerSpend` descending.

**Requirements:** - Use CTEs or derived tables. - Calculate the average
across customer-level totals, not across individual orders. - Exclude
orders where `TerritoryID` is `NULL`.

### Q7. Top products by category, including ties

For each product category, find the top 2 distinct `ListPrice` levels
among finished goods with `ListPrice` greater than 0. Include all
products tied at either of those two price levels.

**Output:** `CategoryName`, `ProductID`, `ProductName`, `ListPrice`,
`PriceRank`\
**Sort:** `CategoryName` ascending, `PriceRank` ascending, `ProductID`
ascending.

**Requirements:** - Join Product, ProductSubcategory and
ProductCategory. - Use `DENSE_RANK()` partitioned by category. - Include
ties and return ranks 1 and 2 only.

### Q8. Territory growth analysis

Compare total sales revenue (`SUM(TotalDue)`) for 2012 and 2013 per
territory. Return territories where 2013 revenue is at least 20% greater
than 2012 revenue.

**Output:** `TerritoryID`, `Revenue2012`, `Revenue2013`, `GrowthPct`\
Round revenue and growth percentage to 2 decimal places.

**Sort:** `GrowthPct` descending, then `TerritoryID` ascending.

**Requirements:** - Use two CTEs or equivalent derived tables for the
two years. - Use direct date ranges:
`>= '2012-01-01' AND < '2013-01-01'` and
`>= '2013-01-01' AND < '2014-01-01'`. - Avoid division-by-zero errors. -
Do not use `YEAR(OrderDate)` in the filtering condition.

------------------------------------------------------------------------

# Mock Paper 3 -- Hard

**Duration:** 60 minutes \| **Marks:** 25

## Schema provided

### 1. `Purchasing.PurchaseOrderHeader`

  Column              Description
  ------------------- --------------------------------
  `PurchaseOrderID`   Purchase order identifier (PK)
  `RevisionNumber`    Revision number
  `Status`            Purchase order status
  `EmployeeID`        Employee who created the order
  `VendorID`          Vendor identifier (FK)
  `ShipMethodID`      Shipping method identifier
  `OrderDate`         Order date
  `ShipDate`          Ship date
  `SubTotal`          Order subtotal
  `TaxAmt`            Tax amount
  `Freight`           Freight amount
  `TotalDue`          Total amount due

### 2. `Purchasing.PurchaseOrderDetail`

  Column                    Description
  ------------------------- ---------------------------------------
  `PurchaseOrderID`         Purchase order identifier (FK)
  `PurchaseOrderDetailID`   Purchase order detail identifier (PK)
  `DueDate`                 Due date
  `OrderQty`                Quantity ordered
  `ProductID`               Product identifier (FK)
  `UnitPrice`               Unit price
  `LineTotal`               Line total
  `ReceivedQty`             Quantity received
  `RejectedQty`             Quantity rejected
  `StockedQty`              Quantity stocked

### 3. `Purchasing.Vendor`

  Column                    Description
  ------------------------- ----------------------------
  `BusinessEntityID`        Vendor identifier (PK)
  `AccountNumber`           Vendor account number
  `Name`                    Vendor name
  `CreditRating`            Credit rating
  `PreferredVendorStatus`   Preferred vendor indicator
  `ActiveFlag`              Active vendor indicator

### 4. `Production.Product`

  Column                   Description
  ------------------------ --------------------------
  `ProductID`              Product identifier (PK)
  `Name`                   Product name
  `ProductNumber`          Product number
  `FinishedGoodsFlag`      Finished goods indicator
  `Color`                  Product color
  `StandardCost`           Standard cost
  `ListPrice`              List price
  `ProductSubcategoryID`   Subcategory identifier

### 5. `Production.ProductSubcategory`

  Column                   Description
  ------------------------ -----------------------------
  `ProductSubcategoryID`   Subcategory identifier (PK)
  `ProductCategoryID`      Category identifier (FK)
  `Name`                   Subcategory name

### 6. `Production.ProductCategory`

  Column                Description
  --------------------- --------------------------
  `ProductCategoryID`   Category identifier (PK)
  `Name`                Category name

### 7. `HumanResources.Employee`

  Column               Description
  -------------------- ----------------------------
  `BusinessEntityID`   Employee identifier (PK)
  `JobTitle`           Job title
  `HireDate`           Hire date
  `CurrentFlag`        Current employee indicator

## Section A -- Short SQL Questions (5 × 2 = 10 marks)

### Q1. Vendors with high purchase spend

Find vendors whose total purchase order spend (`SUM(TotalDue)`) is
greater than 100,000.

**Output:** `VendorID`, `TotalSpend`\
**Sort:** `TotalSpend` descending.

### Q2. Purchase order detail comparison

Find purchase order detail rows where `UnitPrice` is less than **any**
unit price paid for `ProductID = 1`.

**Output:** `PurchaseOrderID`, `ProductID`, `UnitPrice`\
**Sort:** `UnitPrice` ascending.

### Q3. Vendors with no purchase orders

Find vendors who have never placed/received a purchase order in
`Purchasing.PurchaseOrderHeader`.

**Output:** `BusinessEntityID`, `Name`\
**Sort:** `BusinessEntityID` ascending.

### Q4. Product subcategory average

Find products whose `ListPrice` is greater than the average positive
`ListPrice` of all products in the same subcategory.

**Output:** `ProductID`, `Name`, `ProductSubcategoryID`, `ListPrice`\
**Sort:** `ProductSubcategoryID` ascending, then `ListPrice` descending.

### Q5. Purchase order status classification

Classify purchase orders using `CASE`:

-   `Pending` when `Status` = 1
-   `Approved` when `Status` = 2
-   `Rejected` when `Status` = 3
-   `Complete` when `Status` = 4
-   `Other` for all remaining values

**Output:** `PurchaseOrderID`, `VendorID`, `Status`, `StatusLabel`\
**Sort:** `PurchaseOrderID` ascending.

## Section B -- Advanced SQL Questions (3 × 5 = 15 marks)

### Q6. Vendor spend and highest-value purchase order

For each vendor: 1. Calculate total spend across all purchase orders. 2.
Keep vendors whose total spend is greater than 200,000. 3. Find the
highest-value purchase order for each qualifying vendor. 4. If multiple
purchase orders have the same highest `TotalDue`, select the lowest
`PurchaseOrderID`.

**Output:** `VendorID`, `VendorName`, `TotalSpend`, `PurchaseOrderID`,
`HighestOrderValue`\
**Sort:** `TotalSpend` descending, then `VendorID` ascending.

**Requirements:** - Use a CTE or derived table for vendor spend. - Use a
correlated subquery or ranking method to identify the highest-value
order. - Do not return more than one purchase order per vendor.

### Q7. Product rejection analysis

For each product that appears in purchase order details, calculate: -
Total quantity ordered. - Total quantity rejected. - Rejection
percentage = rejected quantity / ordered quantity × 100.

Return products with at least 100 units ordered and a rejection
percentage greater than 5%.

**Output:** `ProductID`, `ProductName`, `TotalOrderedQty`,
`TotalRejectedQty`, `RejectionPct`\
Round `RejectionPct` to 2 decimal places.

**Sort:** `RejectionPct` descending, then `ProductID` ascending.

**Requirements:** - Use `Purchasing.PurchaseOrderDetail` and
`Production.Product`. - Aggregate detail records by product before
filtering the aggregate. - Prevent division-by-zero errors.

### Q8. Vendor performance ranking by year

For purchase orders placed during 2013, calculate each vendor's: -
Number of purchase orders. - Total spend. - Average purchase order
value.

Rank vendors within each `CreditRating` group by total spend using
`DENSE_RANK()`. Return vendors ranked in the top 3 spend positions in
their credit-rating group.

**Output:** `CreditRating`, `VendorID`, `VendorName`, `OrderCount`,
`TotalSpend`, `AverageOrderValue`, `SpendRank`\
Round monetary values to 2 decimal places.

**Sort:** `CreditRating` ascending, `SpendRank` ascending, `VendorID`
ascending.

**Requirements:** - Use a CTE or derived table for vendor-level
aggregation. - Use `DENSE_RANK()` partitioned by `CreditRating`. -
Include ties at rank 3. - Filter the purchase orders to 2013 using a
direct date range.

------------------------------------------------------------------------

## Suggested practice approach

1.  Attempt Paper 1 first under a 60-minute timer.
2.  Do not look at solutions while attempting; these papers
    intentionally contain no solutions.
3.  After each paper, test your queries against SQL Server and check
    output columns, aliases, ties, NULL handling and sorting.
4.  Prioritise correctness before trying to make a query shorter.

**Difficulty progression:** Paper 1 -- Medium to Difficult; Paper 2 --
Hard; Paper 3 -- Hard.
