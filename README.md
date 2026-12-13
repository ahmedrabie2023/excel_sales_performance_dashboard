# Sales performance dashboard (Excel)

![Dashboard preview](preview.png)

A sales dashboard built in Excel from three related tables: orders, customers and products. It reports revenue, order completion and payment behaviour across five countries, and it is built so the reader can filter by order month.

**File:** `sales_data.xlsx`

## What the project does

The workbook models a small retail business: 1,000 customers place 3,472 orders for 387 product variants. The analysis answers:

- How much did we sell, how many orders and units, and how many products moved?
- Which countries bring the revenue?
- Which payment method do customers prefer, and which one do they actually order with?
- What share of orders completes, and which products fail most often?
- How does volume and revenue move across the months?

The dashboard (`SALES PERFORMANCE DASHBOARD`) puts four KPI boxes, a month filter and seven charts on one page.

## Dataset

Three tables, loaded through Power Query into the workbook and related in the data model:

**Orders** (3,472 rows, table `Orders`): OrderID, CustomerID, ProductID, Quantity, Unit Price, Sales Man, OrderDate, Delivery Date, Status, Duration Days, Total Price. Orders run from 1 January 2018 to 1 December 2018, with 21 sales reps.

**Customers** (1,000 rows, table `Customers`): CustomerID, FirstName, LastName, Phone, Country, City, Rate, MonyTransfere, Email. Five countries: Saudi Arabia 348, Syria 224, United Arab Emirates 177, Iraq 136, Egypt 115. `Rate` runs from 1 to 10 and `MonyTransfere` records the payment method: Hawala, Debt Card, Master Card, Western Union.

**Products** (387 rows, table `Products`): ProductID, Item, Size, Color. Fourteen item types (T-Shirt, Jeans, Tie, Bag, Suit, Coat, Belt, Shoes, high heel shoes, Dress, Wallet, Hat, Skirt, Glasses) in sizes S, M, L and XL.

The tables and their relationships live inside the workbook, so the pivot tables and the dashboard work without any external file.

## Tools

- Power Query to load the three tables and keep them refreshable
- Power Pivot data model with relationships between Orders, Customers and Products
- 12 PivotTables on the `analysis` sheet covering totals, country, payment method, order completion, product and month
- 8 PivotCharts plus a dashboard sheet with a month slicer
- A derived `Complete Order` flag taken from `Status`, used for the completion analysis

## Key findings

**Totals**

| Metric | Value |
| --- | --- |
| Orders | 3,472 |
| Products sold | 387 variants |
| Units sold | 7,899 |
| Revenue | 14,461,529 |
| Customers who ordered | 964 of 1,000 |

**Revenue by country.** Saudi Arabia leads at 4,999,926, then Syria 3,468,905, United Arab Emirates 2,572,854, Iraq 1,968,111 and Egypt 1,451,733. Saudi Arabia alone is 35 percent of revenue.

**Payment method.** Hawala is the most used method both in the customer base (422 of 1,000) and in orders (1,443 of 3,472). Card payments are second: Master Card 729 orders from 201, and Debt Card 712 orders from 208. Western Union is smallest at 588 orders from 169 customers. Every method is used for repeat ordering, not one-off purchases.

**Order completion.** 2,630 orders completed and 842 did not, a 75.8 percent completion rate. The rate varies sharply by product: Hat 91.4 percent, T-Shirt 91.2 percent, Wallet 91.0 percent and Suit 90.4 percent at the top; Dress 69.2 percent, Belt 65.8 percent, Bag 62.6 percent and Skirt 61.5 percent in the middle; Glasses 53.8 percent and Coat 18.1 percent at the bottom. Coat is the clearest operational problem in the data: more than four out of five coat orders never complete.

**Volume.** Jeans (514 units), Tie (495) and Bag (430) are the most sold items, while Glasses (39) and Skirt (117) are the least. Revenue by month climbs steadily through the first half of 2018: 529,423 in January, 1,113,861 in February, 2,098,577 in March, 2,783,092 in April, 3,724,357 in May and 4,211,927 in June. December holds a single order, so the December figure is not comparable.

## How to open it

1. Open `sales_data.xlsx` in Excel 2016 or later. The data model needs the desktop version, not Excel for the web.
2. Go to the `dashboard` sheet and use the month list on the left to filter the page.
3. `analysis` holds the twelve pivot tables behind the charts. `Sheet1`, `Customers` and `Products` are the source tables. `charts` holds the chart versions used on the dashboard.

## Files

| File | Contents |
| --- | --- |
| `sales_data.xlsx` | Orders, Customers and Products tables, data model, 12 pivot tables, 8 charts, dashboard |
| `sales.mp4` | Recorded walkthrough of the workbook, in the shared Drive folder |

## Note on the data

The customer table is generated sample data, not real customer records. Names, phone numbers and email addresses are synthetic and the addresses use the `@email.com` pattern.

---

Part of the [Ahmed Rabie data analysis portfolio](https://github.com/ahmedrabie2023/ahmed-portfolio).
