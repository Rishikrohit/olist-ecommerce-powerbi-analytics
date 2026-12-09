# Olist E-Commerce Analytics — 5-Page Interactive Power BI Dashboard

An end-to-end Power BI analytics project exploring the **Brazilian E-Commerce Public Dataset by Olist** (`Sep 2016 – Aug 2018`, **99,441 orders**, **96,096 unique customers**, **R$ 13.59M** item revenue).

Designed as a 5-page executive and operational decision-support report (`1280 × 720` custom canvas backgrounds, star/relational data model, Power Query transformations, and 25+ DAX measures).

---

## Dashboard Pages & Previews

### 1. Executive Dashboard (Overview)
High-level marketplace performance across revenue, orders, customers, AOV, review scores, on-time delivery %, payment mix, state treemap, and top categories.

![Executive Dashboard](images/01_executive_dashboard.png)

### 2. Products and Sellers
Category and seller revenue concentration, price vs. freight relationship, category revenue trends, items per order distribution, review scores by category, and top-performing products.

![Products and Sellers](images/02_products_and_sellers.png)

### 3. Customers and Geography
Unique vs. new vs. repeat customer dynamics, regional concentration, top states and cities, weekday ordering patterns, payment installment behavior, and top customers.

![Customers and Geography](images/03_customers_and_geography.png)

### 4. Delivery and Reviews
Delivery speed trends, on-time vs. late breakdown, state-level late delivery rates, delivery time impact on review scores, review distribution, and slowest states (300+ orders).

![Delivery and Reviews](images/04_delivery_and_reviews.png)

### 5. Insights and Actions
Executive synthesis, illustrative Targets vs. Actual scorecard, YoY revenue comparison, state delivery speed vs. review correlation, monthly order trajectory, methodology, and next steps.

![Insights and Actions](images/05_insights_and_actions.png)

---

## Key Verified Metrics & Findings

- **Scale & Revenue:** **R$ 13.59M** total item revenue (excluding freight) across **99,441 orders**, **113K items sold**, **96,096 unique customers**, and **3.10K active sellers** (`Avg Order Value: R$ 136.68`, `Avg Item Price: R$ 120.65`, `Avg Freight: R$ 19.99` / `16.6%` of item price).
- **Growth & Seasonality:** **137.3% YoY revenue growth** comparing `Jan–Aug 2018` (`R$ 7.39M`) vs. `Jan–Aug 2017` (`R$ 6.16M` full year). Peak month was **Nov 2017** (`R$ 1,010,271` across `7,544` orders).
- **Geographic Concentration:** **São Paulo (SP)** accounts for **38.28%** of revenue (`R$ 5.20M`), followed by **RJ** (`R$ 1.82M`) and **MG** (`R$ 1.59M`). The **Southeast** region holds **~68.6%** (`66K`) of unique customers.
- **Customer Retention:** Only **3.12%** (`2,997` buyers) are repeat customers (`1.03` orders per customer; `R$ 141.44` revenue per customer), highlighting retention as a major analytical focus area.
- **Delivery Impact on Reviews:** Overall **91.89%** on-time delivery (of delivered orders; **7,827** late orders averaging **8.87 delay days**) and **4.09 / 5** average review (`57.72%` 5-star). Orders delivered within **21 days** average **4.1–4.4 stars**, whereas **22+ days** drop sharply to **3.1 stars**.
- **Regional Bottlenecks:** Among the 8 largest states, **BA (14.0%)** and **RJ (13.5%)** record the highest late-delivery rates; among states with 300+ orders, **AL, PA, MA, SE, and CE** have the longest delivery times.

---

## Data Model, Power Query & DAX Highlights

- **Dataset:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Tables Loaded:** `olist_orders_dataset` (`99,441`), `olist_order_items_dataset` (`~112,650`), `olist_customers_dataset` (`99,441` / `96,096` unique), `olist_order_payments_dataset`, `olist_products_dataset` (`32,951`, with English category translation merged in Power Query), `olist_sellers_dataset` (`~3,095`), `review` (1 review per order), `Date` calendar table, `Targets` (illustrative benchmarks), and dedicated `Table_measures`.
- **Key Modeling & DAX Details:**
  - Explicit `ISBLANK()` guards on delivery status logic (`IsOnTime` / `IsLate`) so undelivered orders (`BLANK`) are never misclassified as `0` (late) in DAX comparisons.
  - Proper handling of single-direction relationship context for payment installments (`DISTINCTCOUNT(olist_order_payments_dataset[order_id])`) and continuous monthly date axis (`MonthStart`).
  - Currency formatted consistently in **Brazilian Real (`R$`)**; partial years (`2016` and `2018`) explicitly noted and stray post-Aug 2018 dates handled on trend visuals.

See [docs/data_model_and_dax.md](docs/data_model_and_dax.md) for the full schema, calculated columns, and measure logic.

---

## Repository Structure

```text
olist-ecommerce-powerbi-analytics/
├── README.md
├── .gitignore
├── assets/
│   └── olist_theme.json          # Power BI custom JSON theme
├── dashboard/
│   ├── Olist_Analytics.pbix      # Full Power BI Desktop report (~49.4 MB)
│   └── Olist_Dashboard.pdf       # Exported 5-page PDF presentation (~19.0 MB)
├── docs/
│   └── data_model_and_dax.md     # Tables, relationships, calculated columns & DAX notes
└── images/
    ├── 01_executive_dashboard.png
    ├── 02_products_and_sellers.png
    ├── 03_customers_and_geography.png
    ├── 04_delivery_and_reviews.png
    └── 05_insights_and_actions.png
```

---

## Tools Used
- **Power BI Desktop** (Interactive visuals, custom 1280×720 canvas UI, dynamic slicers & bookmarks)
- **Power Query (M)** (Data cleaning, `dd-mm-yyyy` English-India locale parsing, category translation merge)
- **DAX** (25+ measures for revenue, YoY growth, delivery SLA, repeat rate, and target scorecards)
