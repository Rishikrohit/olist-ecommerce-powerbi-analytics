# Data Model & DAX Documentation

## 1. Tables Overview

| Table | Role | Approximate Row Count / Notes |
| :--- | :--- | :--- |
| `olist_orders_dataset` | Core order header | 99,441 rows (`Order_Date` parsed with `dd-mm-yyyy`, English India locale) |
| `olist_order_items_dataset` | Line-item fact | ~112,650 rows (`price` used for item revenue, `freight_value` tracked separately) |
| `olist_order_payments_dataset` | Payment transactions | Used for `Payment Value`, payment types, and installment counts |
| `olist_customers_dataset` | Customer dimension | 99,441 rows / 96,096 unique customers (`customer_unique_id`), plus `Region` & `Country = "Brazil"` |
| `olist_products_dataset` | Product dimension | 32,951 rows; English category names merged in Power Query as `ProductCategory` |
| `olist_sellers_dataset` | Seller dimension | ~3,095 sellers |
| `review` | Order reviews | 1 review per order (`reviews_clean`, `Score = ROUND(reviews_clean, 0)`) |
| `Date` | Calendar table | `Year`, `MonthNo`, `Month`, `Quarter`, `YearMonth`, `YearQuarter`, `MonthStart` |
| `Targets` | Illustrative benchmarks | `Metric`, `Target` (`0.95` on-time, `4.3` review, `0.05` repeat rate) |
| `Table_measures` | Measure container | Holds all 25+ DAX measures |

> **Note:** The Olist geolocation CSV was intentionally excluded from the model; state and city attributes from `olist_customers_dataset` and `olist_sellers_dataset` cover geographic analysis cleanly.

---

## 2. Key Relationships (Many-to-One)

- `olist_orders_dataset[customer_id]` → `olist_customers_dataset[customer_id]`
- `olist_order_items_dataset[order_id]` → `olist_orders_dataset[order_id]` *(Cross-filter: Both)*
- `olist_order_items_dataset[product_id]` → `olist_products_dataset[product_id]`
- `olist_order_items_dataset[seller_id]` → `olist_sellers_dataset[seller_id]`
- `olist_order_payments_dataset[order_id]` → `olist_orders_dataset[order_id]`
- `review[order_id]` → `olist_orders_dataset[order_id]`
- `olist_orders_dataset[Order_Date]` → `Date[Date]`

---

## 3. Calculated Columns & DAX Safeguards

### `olist_orders_dataset`
- `Order_Date`, `DeliveryDays`, `DelayDays`
- `IsOnTime` (`1` if on time, `0` if late, `BLANK()` if not delivered)
- `IsLate` (`0` if blank/not delivered, `1` if late)
- `DeliveryStatus` (`On time`, `Late`, `Not delivered`)
- `DeliveryBucket` (`0-7`, `8-14`, `15-21`, `22+ days`, sorted by `DeliveryBucketNo`)
- `DelayBucket` (`On time`, `1-3`, `4-7`, `8+ days late`, `Not delivered`)
- `WeekdayName` & `WeekdayNo`

> **DAX `BLANK()` Trap Guard:** In DAX, `BLANK() = 0` evaluates to `TRUE`. Every on-time / late calculation explicitly checks `ISBLANK()` first so undelivered orders (~3%) are never miscounted as late deliveries.

---

## 4. Core Measures (`Table_measures`)

- **Revenue & Pricing:** `Total Revenue = SUM(olist_order_items_dataset[price])`, `Freight Revenue`, `Avg Order Value`, `Avg Item Price`, `Avg Freight Value`, `Freight % of Price`, `Payment Value`, `Revenue LY`, `Revenue YoY %` (Jan–Aug 2018 vs. Jan–Aug 2017)
- **Orders & Sellers:** `Total Orders = DISTINCTCOUNT(olist_orders_dataset[order_id])`, `Orders by Payment = DISTINCTCOUNT(olist_order_payments_dataset[order_id])`, `Items Sold`, `Active Sellers`, `Seller Share %`, `State Revenue Share`, `Top State Share`
- **Customers:** `Total Customers = DISTINCTCOUNT(olist_customers_dataset[customer_unique_id])`, `Repeat Customers` (>1 order), `Repeat Rate`, `New Customers = [Total Customers] - [Repeat Customers]`, `Orders per Customer`, `Revenue per Customer`
- **Delivery & Reviews:** `Avg Delivery Days`, `Avg Delivery Days (300+ orders) = IF([Total Orders] > 300, [Avg Delivery Days])`, `On-Time % = AVERAGE(IsOnTime)`, `Late % = 1 - [On-Time %]`, `Late Orders = SUM(IsLate)`, `Avg Delay Days`, `Avg Review Score`, `Five Star Share`
- **Targets Scorecard:** `Target Text` and `Actual Text` (`SWITCH` on `Targets[Metric]`)
