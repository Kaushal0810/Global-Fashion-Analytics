# Fashion report: fixed version (Power BI Project)

## How to get your .pbix
1. Unzip this folder anywhere.
2. In Power BI Desktop: File > Options > Preview features > enable "Power BI Project (.pbip) save option" and "Store semantic model using TMDL format" (skip if already on). Restart.
3. Open `Fashion.pbip`.
4. Home > Transform data > Manage parameters > set `SourceFolder` to the folder that holds your CSVs
   (default: C:\Users\Owner\Downloads\Zara Global Fashion Retail). It needs `products.csv`, `stores.csv`,
   `employees.csv`, `discounts.csv`, plus sub-folders `customers\` and `transactions\`.
5. Close & Apply, wait for the refresh, then File > Save as > .pbix.

## Data cleaning (Power Query)
| Table | Fix |
|---|---|
| transactions | Removed blank rows and exact duplicate rows; Date is now a date and Time a real time (was a 1899-12-30 datetime with floating-point seconds); null Discount set to 0; dropped Size/Color/Currency Symbol; text trimmed |
| customers | Removed the blank customer row; dropped Email, Telephone, Job Title (personal data, unused); Gender M/F/D mapped to Male/Female/Other; added Age and Age Group |
| products | Blank Color and Sizes set to "Not Specified"; Color in proper case; duplicates removed on Product ID |
| stores | Country and city names standardised in Power Query (Deutschland, Espana, Chinese names, Munchen, Koln, Lisboa, Sevilla) instead of a DAX calculated column; ZIP kept as text |
| employees | Employee ID and Store ID typed as whole numbers (Employee ID was text, so it could not relate to transactions) |
| discounts | Column "Discont" renamed to "Discount"; Duration (Days) added |

## Model fixes
* Added relationships transactions -> DateTable, customers, employees (the old model only had products and stores, so the Date slicers and every date-based measure did nothing).
* Replaced the 3 hidden auto date tables with one DateTable covering the full year (the old one stopped at 29-Dec and was never related).
* Disabled Auto date/time.
* Table "Measure" is now `_Measures`, with display folders.

## DAX fixes
| Measure | Problem | Fix |
|---|---|---|
| Total Revenue | Recomputed price x qty x (1 - discount), so returns were added instead of subtracted | Net revenue = SUM(Line Total), which is signed |
| Total Returns / Return Value | Used full price (overstated refunds on 2,965 lines) and duplicated each other | One measure on Line Total, shown positive |
| Return Rate % | Returns divided by a revenue figure that already contained returns | Returns / Gross Sales |
| Category Return Rate % | ALLEXCEPT on products with no benefit; one measure is enough | Removed, use Return Rate % |
| Line Revenue, Avg Basket Size | Same formula as Total Revenue | Removed duplicate; Avg Basket Size = items per sale invoice |
| AOV | Divided by return invoices too | Gross Sales / sale invoices |
| Customer Segment (column) | Had no relationship, so every customer counted every invoice and all 212,001 were "Repeat Customer" | Counts each customer's own sale invoices: Repeat, New, No Purchases |
| Revenue Growth % | DATEADD on an unrelated date table | Works through the new relationship |
| Top Catagory | Returned a table (error) and typo | Returns the category name |
| Revenue Share % card | Always 100% on a card | Card now uses Top Category Share % |
| Revenue (Promo/Regular), Sales Lift % | "Lift" compared days that had any promo line (78 days) with days that had a regular line (352), giving about -4% | Compares average daily revenue per sub-category on promo days vs non-promo days (about +143% on the loaded data). Descriptive, not causal |
| Total SKU | Counted Product ID, not SKU | Renamed Products Sold |

## Visual fixes
* All Date slicers: removed the hard-coded end date (24-Jan-2024), now filter DateTable.
* Trend charts use Month Year (sorted chronologically) instead of daily points; forecast removed.
* Customer Behavior line chart was empty: now Repeat vs New customers by month.
* Segment donut and Basket Size column chart now have proper values and axes.
* 100% stacked bar on Promotions now shows Promo vs Regular revenue by category (it had one measure and a missing field).
* Map colours follow revenue; heat map shows Promo Revenue by weekday and month.
* Filters that pointed at deleted LocalDateTable tables were removed.

## Things to know
* The file you sent only had store 1 (New York, USD, 2023) loaded. If you load all 35 stores, the Currency column mixes USD/EUR/GBP/CNY and revenue totals will need a currency conversion.
* 723 rows share an Invoice ID + Line with another row (34 of them are exact copies and are removed). The other 689 differ in other fields, so I kept them: please check the source.
* 11,507 transaction rows have a Customer ID that is not in customers.csv; they show as blank in customer splits.
* Not opened in Power BI Desktop here, so please run a refresh and check the measures once.
