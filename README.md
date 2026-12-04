# Superstore Sales & Profitability Analysis (2014–2017)

## Dashboard Preview
![Dashboard Top Section](dashboard_part1.png)
![Dashboard Bottom Section](dashboard_part2.png)

## About This Project
I built this interactive Excel dashboard using the Superstore retail dataset (`9,994` orders across `2014–2017`) to look past basic sales totals and find out where the business is actually making and losing money. 

Instead of just showing static charts, I set up interactive slicers for **Discount Tier**, **Region**, **Category**, **Segment**, and **Year** so anyone can test how pricing and promotional decisions affect profit in real time.

---

## Overall Numbers (4-Year Snapshot)
* **Total Sales:** `$2,296,919`
* **Total Profit:** `$286,409`
* **Profit Margin:** `12.5%`
* **Total Quantity Sold:** `37,871` units

---

## What I Found in the Data

### 1. High Sales Don't Always Mean High Profit
* **Furniture** brought in `$741,718` in sales—almost matching **Office Supplies** (`$719,047`)—yet it only made `$18,463` in profit (`2.5%` margin). 
* In comparison, **Office Supplies** made `$122,491` (`17.0%` margin) and **Technology** made `$145,455` (`17.4%` margin).

### 2. Discounts Over 20% Destroy Profit
* Orders with `0%–20%` discounts generated **`$421.8K` in profit**.
* The moment discounts crossed `30%` (up to `80%`), every single discount tier lost money—wiping out **`-$135.4K`** in total.
* Inside Furniture, heavy discounting on **Tables (`-$17,725` loss)** and **Bookcases (`-$3,473` loss)** caused the biggest damage, even though *Tables* actually make money when sold at `0%` discount.

### 3. The Central Region Isn't Bad at Selling—It's Over-Discounting
* The **Central** region had the lowest profit margin at `7.9%` (compared to `14.9%` in the **West** and `13.5%` in the **East**).
* Filtering by discount tiers showed that Central actually earns strong margins (`22%–24%`) across all customer segments when there is no discount—aggressive `30%+` promotional discounts were what pulled the region down.

---

## My Recommendations
1. **Cap Discounts at 20%:** Require manager approval before offering any discount above `20%` to stop avoidable losses.
2. **Stop Standalone Discounts on Tables & Bookcases:** Bundle loss-making furniture items with high-margin products like **Copiers (`+$55,618`)** and **Chairs (`+$26,602`)** instead of discounting them on their own.
3. **Audit Central Region Promotions:** Tighten promotional discount rules in the **Central** region to bring its `7.9%` margin closer to the `14%+` benchmark in West and East.

---

## How I Built It
* **Data Cleaning & Audit:** Checked for missing values, duplicate rows, and date formatting issues before modeling (documented in the `Data_Quality_Log` tab).
* **Feature Engineering:** Created a custom `Discount_Group` column (`No Discount (0%)`, `Safe (10%–20%)`, `Loss Making (30%+)`) so stakeholders can test discount impact with one click, and grouped dates into `Years + Months` for clean seasonality tracking.
* **Accurate KPI Math:** Used a weighted ratio (`SUM(Profit) / SUM(Sales)`) for Profit Margin instead of averaging row percentages, and linked all Pivot Tables to synchronized slicers so every KPI card and chart updates together.

---

## Files in This Repository
* `Sales_data.xlsx` — Complete workbook including raw data, data quality log, pivot tables, and interactive dashboard.
* `Sample - Superstore.csv` — Original raw dataset (`9,994` records).
* `dashboard_part1.png` — Top half of the dashboard (KPI cards, top filters, and category/region overview).
* `dashboard_part2.png` — Bottom half of the dashboard (discount tiers, top/bottom sub-categories, and monthly trend).
