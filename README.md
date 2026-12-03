# Sales Analytics Dashboard

A Power BI sales analytics project for exploring sales performance across products, customers, regions, channels, and time.

## Project Contents

| File | Description |
|---|---|
| `sales dashboard new.pbix` | Interactive Power BI dashboard |
| `Sales.csv` | Sales order transactions |
| `Product.csv` | Product catalog and pricing/cost data |
| `Customer.csv` | Customer segments |

## Dataset Overview

The source data covers transactions from **January 1, 2023 through December 31, 2025**.

| Dataset | Records | Key fields |
|---|---:|---|
| Sales | 10,000 | Order ID, date, product, customer, region, channel, quantity, price, cost, discount |
| Customers | 1,000 | Customer key, segment |
| Products | 12 | Product key, category, name, unit price, unit cost |

### Dimensions

- **Regions:** East, North, South, West
- **Sales channels:** Online, Retail
- **Customer segments:** Consumer, Corporate, Small Business
- **Product categories:** Electronics, Fashion, Furniture, Home

### Data Summary

The transaction file contains 10,000 orders and 29,793 units sold. At the source-row level:

- Net sales: **258,962,285.00**
- Cost: **206,252,450.00**
- Profit: **52,709,835.00**

> Values are calculated as quantity × unit price × (1 − discount) for net sales and quantity × unit cost for cost.

## Data Model

Create the following relationships in Power BI:

```text
Product[ProductKey]  <--  Sales[ProductKey]
Customer[CustomerKey] <--  Sales[CustomerKey]
```

The relationship direction should be from the lookup tables (`Product` and `Customer`) to `Sales`. Mark an appropriate date table or the `Sales[OrderDate]` date field for time intelligence.

## Suggested Measures

Example DAX measures:

```DAX
Net Sales =
SUMX (
    Sales,
    Sales[Quantity] * Sales[Unit Price] * (1 - Sales[Discount])
)

Cost =
SUMX (
    Sales,
    Sales[Quantity] * Sales[Unit Cost]
)

Profit = [Net Sales] - [Cost]

Profit Margin = DIVIDE ([Profit], [Net Sales])

Units Sold = SUM (Sales[Quantity])

Average Order Value =
DIVIDE ([Net Sales], DISTINCTCOUNT (Sales[OrderID]))
```

## Dashboard Analysis Areas

The dashboard can be used to analyze:

- Net sales, cost, profit, and profit margin trends
- Monthly and yearly sales performance
- Regional and channel performance
- Customer segment contribution
- Category and product performance
- Top and bottom products by sales or profit
- Discount impact on revenue and profitability

## Getting Started

1. Install Microsoft Power BI Desktop.
2. Open `sales dashboard new.pbix`.
3. If prompted to update sources, set the source paths to the three CSV files in this folder.
4. Refresh the data model.
5. Use the report filters and slicers to explore the dashboard.

To rebuild or update the model directly:

1. Create one CSV source query for each file: `Sales`, `Product`, and `Customer`.
2. Define the relationships shown above.
3. Add date hierarchy fields or a dedicated date table.
4. Create or reuse the measures documented above.

## Data Field Reference

### Sales.csv

| Field | Description |
|---|---|
| `OrderID` | Unique sales order identifier |
| `OrderDate` | Date the order was placed |
| `ProductKey` | Product identifier, linked to `Product.csv` |
| `CustomerKey` | Customer identifier, linked to `Customer.csv` |
| `Region` | East, North, South, or West |
| `Channel` | Online or Retail |
| `Quantity` | Units sold |
| `Unit Price` | Sales price per unit |
| `Unit Cost` | Cost per unit |
| `Discount` | Percentage discount applied |

### Product.csv

Contains `ProductKey`, `Category`, `Product Name`, `Unit Price`, and `Unit Cost`.

### Customer.csv

Contains `CustomerKey` and `Segment` for each customer.

## Author
**[Tushar Subhash Walunj]**
