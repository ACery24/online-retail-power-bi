# Online Retail Sales Analysis (Power BI)

A Power BI report on a public online retail dataset. I cleaned the data with clear rules, looked at product, monthly and country sales, and checked the key numbers again in Python (pandas) and SQL.

This is a personal portfolio project, not work done for a company.

## Tools

- **Power BI**: Power Query for cleaning, DAX measures for calculations
- **Python (pandas)**: independent check of the key numbers
- **SQL (SQLite)**: independent check of the main findings

## Dataset

- **Source:** Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33
- **Licence:** CC BY 4.0
- **What it is:** transactions from a UK-based online gift retailer, 1 Dec 2010 to 9 Dec 2011, 541,909 rows
- **One row** = one product (StockCode) on one invoice (InvoiceNo). One invoice can have many rows.
- **Main fields:** InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice (GBP), CustomerID, Country

The data files are not included in this repository. See [How to run](#how-to-run).

## Questions

1. Is the data reliable? Which rows should be kept, excluded or reported separately?
2. Which products really sell well? Do cancelled orders distort the ranking?
3. Which months sell best, and is that because of more orders or bigger orders?

## Data cleaning

I kept the raw data as one table (`retail_raw`) and built a second table (`retail_sales`) for sales analysis. A row goes into `retail_sales` only if:

| Rule | Reason |
|---|---|
| Quantity > 0 | Cancellations and returns have negative quantities |
| UnitPrice > 0 | Zero-price rows are not real sales |
| InvoiceNo does not start with "C" | "C" means a cancelled invoice |

**Result:** 530,104 rows kept, 11,805 rows excluded. The raw data is not changed.

**Data quality checks (all data):**

| Check | Rows |
|---|---:|
| Negative quantity | 10,624 |
| Zero or negative price | 2,517 |
| Cancelled rows | 9,288 |
| Cancelled invoices | 3,836 |
| Missing CustomerID | 135,080 |
| Missing Description | 1,454 |

Some notes:

- The checks overlap, so they do not add up to 11,805. For example, every cancelled row also has a negative quantity.
- There are more cancelled rows than cancelled invoices because one cancelled invoice can have several products. I used `COUNTROWS` for rows and `DISTINCTCOUNT` for invoices.
- Rows with **missing CustomerID were kept**. They are still real sales; they just cannot be used for customer-level analysis.
- All 1,454 rows with missing Description have a price of 0, so they were already excluded.

**Product vs non-product:** 13 StockCodes are not products, such as postage (DOT, POST), carriage, manual adjustments, bank charges and gift vouchers. I labelled them with an `ItemType` column instead of deleting them, because they are real money received, but they should not appear in a product ranking.

| ItemType | Positive Transaction Amount (GBP) |
|---|---:|
| Product | 10,271,433.06 |
| Non-product | 395,251.48 |
| **Total** | **10,666,684.54** |

## Key findings

### 1. Cancelled orders can make a product look like a top seller

`retail_sales` keeps only positive sales, so a large order that was later cancelled still counts in full.

| Product | What happened | Result |
|---|---|---|
| 23843 | No. 2 product by positive sales (£168,469.60), all from one order of 80,995 units, fully cancelled 12 minutes later | Net quantity = 0 |
| 23166 | No. 1 by units sold in Jan–Nov 2011, mostly from one order of 74,215 units, fully cancelled 16 minutes later | Net quantity = 3,539, around 335th by net quantity |

To fix this, I added a measure on the raw table that includes cancellations:

```
Net Quantity = SUM(retail_raw[Quantity])
```

Top 5 products by Net Quantity (all data): 22197, 84077, 85099B, 85123A, 84879.

### 2. September to November made up about 40% of product sales

Product sales, Jan–Nov 2011 (Dec 2011 is excluded because it only has 9 days of data):

| Period | Invoices per month (average) | Average invoice amount (GBP) |
|---|---:|---:|
| Jan–Aug | 1,354 | 487.69 |
| Sep–Nov | 2,191 (about +62%) | 546.83 (about +12%) |

September to November made up **40.49%** of Jan–Nov product sales. The increase came mainly from **more orders**, not much bigger orders. A possible reason is Christmas shopping, but the data has no promotion or customer information to prove it.

### 3. The Netherlands result comes from one customer

The Netherlands ranked second by product sales, with only 87 invoices but about £3,027 per invoice, more than six times the UK average.

| | Invoices | Positive Transaction Amount (GBP) |
|---|---:|---:|
| Customer 14646 | 67 | 258,833.12 |
| Other 7 customers | 20 | 4,573.72 |
| **Total (8 customers)** | **87** | **263,406.84** |

One customer made up **98.26%** of Netherlands product sales. So this shows one big customer, not a strong market.

## Checking the numbers

I recalculated the key numbers from the raw data with pandas and SQL. All results matched Power BI.

| Check | Power BI | pandas | SQL |
|---|---:|---:|---:|
| Raw rows | 541,909 | 541,909 | 541,909 |
| Rows kept / excluded | 530,104 / 11,805 | 530,104 / 11,805 | 530,104 |
| Positive Transaction Amount (GBP) | 10,666,684.54 | 10,666,684.54 | – |
| Cancelled invoices | 3,836 | 3,836 | – |
| Non-product amount (GBP) | 395,251.48 | 395,251.48 | – |
| Nov 2011 product invoices | 2,751 | 2,751 | – |
| 23843 and 23166 cancelled orders | ✓ | – | ✓ |
| Netherlands: 8 customers, 14646 = £258,833.12 | ✓ | – | ✓ |

**Mistakes the checks caught:**

- In SQLite, dates are compared as text. Writing `'2011-1-1'` instead of `'2011-01-01'` gave the wrong result. I only found this because the SQL result did not match Power BI.
- Invoice counts by ItemType cannot simply be added up, because one invoice can contain both products and postage.

## Limitations

- The data is from one UK online retailer in 2010–2011, so it does not describe today's market.
- December 2011 only has data up to 9 December, so monthly comparisons use Jan–Nov 2011.
- There is no cost data, so profit cannot be calculated.
- The data can show trends but not their causes (no promotion or customer type information).
- Net Quantity includes zero-price rows whose reason is unknown, so it is not exactly "units sold".
- Power BI compares text without case sensitivity, so codes like `85123A` and `85123a` are grouped together.

## Report pages

1. **Data Quality**: row counts for each data issue
2. **Product Ranking**: positive sales vs net quantity, and the cancelled orders
3. **Product Overview**: my first ranking by amount and units sold (Jan–Nov 2011), before non-product codes were separated. Postage (DOT) ranked first here, which is why I added `ItemType`.
4. **Monthly Overview**: monthly invoices, sales and average invoice amount
5. **Country Overview**: sales by country and the Netherlands customer breakdown

## Files

| File | Description |
|---|---|
| `retail_project.pbix` | Power BI report |
| `code/retail_check.ipynb` | pandas check of the key numbers |
| `code/retail_sql.ipynb` | SQL (SQLite) check of the main findings |

## How to run

1. Download the dataset from the [UCI page](https://archive.ics.uci.edu/dataset/352/online-retail).
2. Save it as CSV at `data/online_retail.csv`. The notebooks read this file.
3. Open the notebooks in Jupyter and run the cells in order.
4. Open `retail_project.pbix` in Power BI Desktop.

## Use of AI

I built this project with an AI tutor. I chose the analysis questions, fields and filters, wrote the DAX measures and the pandas and SQL code, and interpreted the results. The AI explained concepts, gave hints, checked my code, and helped me write this README based on my answers.
