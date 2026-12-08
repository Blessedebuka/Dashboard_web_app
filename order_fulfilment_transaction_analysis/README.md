# Order Fulfillment & Transaction Analysis (Power BI)

## Overview
This project transforms a flat transaction dataset (`transaction.csv`, ~26,000 order records) into a normalized relational data model and interactive Power BI report. During exploratory analysis, a critical operational pattern emerged: roughly 6,000 orders include a populated `delivery_date`, while the remaining ~20,000 lack a delivery timestamp. Rather than dropping non-delivered rows, the data model preserves the full order history and introduces an explicit `order_status` dimension/attribute to distinguish total order demand from confirmed deliveries.

## Dataset Structure & Normalization
The original `transaction.csv` flat file was normalized into a structured fact-and-dimension model to eliminate data redundancy and support clean analytical drill-downs:

* **Fact Table:**
  * `orders` (~26,000 rows): Captures order transactions, `order_date`, `delivery_date`, foreign keys (`customer_id`, `product_id`), and the derived `order_status` column.
* **Dimension Tables:**
  * `customers`: Customer attributes and identifiers.
  * `products`: Product-level attributes linked to transactions and subcategories.
  * `product_subcategory`: Mid-level product groupings linked to categories.
  * `product_category`: Top-level product categories.

## Data Model & Relationships
In Power BI's **Model view**, the `orders` fact table connects to the normalized customer and product tables through one-to-many (`1:*`) relationships with single-direction cross-filtering flowing from dimensions into `orders`:

* `product_category` (`1`) → `product_subcategory` (`*`) on category ID
* `product_subcategory` (`1`) → `products` (`*`) on subcategory ID
* `products` (`1`) → `orders` (`*`) on product ID
* `customers` (`1`) → `orders` (`*`) on customer ID

![Power BI Model View Relationships](assets/model-view.png)

### Modeling Highlights
* **Predictable Filter Propagation:** Single-direction filtering allows selections in `product_category`, `product_subcategory`, `products`, or `customers` to filter `orders` cleanly without relationship ambiguity.
* **Preserved Transaction Grain:** Retaining all ~26,000 order rows in `orders` ensures demand volume, cancellation/pending gaps, and delivery conversion rates remain measurable.

## `order_status` Logic
To give report viewers control over whether metrics reflect total order activity or completed deliveries, an `order_status` column was created in the `orders` table:

* **Delivered:** Assigned when `delivery_date` is populated (non-blank).
* **Not Delivered:** Assigned when `delivery_date` is blank/null (representing pending, in-transit, or unfulfilled orders in the extract).

Placed as a top-level slicer in the Power BI report, `order_status` lets users switch dynamically between **all orders** (demand/funnel view) and **delivered orders** (fulfilled performance view), while protecting delivery-duration calculations from blank timestamps.

## Key Power BI Findings
* **Fulfillment Gap (~6k Delivered vs. ~26k Total):** Only ~23% of recorded orders have a confirmed `delivery_date`, highlighting a substantial gap between total order volume and completed deliveries.
* **Metric Sensitivity to Delivery Status:** Turnaround and fulfillment-speed KPIs apply strictly to delivered orders, whereas total order volume and demand trends require the full ~26k dataset.
* **Hierarchical Product Drill-Down:** Normalizing the product hierarchy enables seamless drill-down from **Product Category → Product Subcategory → Product** across both total and delivered order views.

## Dashboard Preview
![Power BI Order Transaction Analysis Dashboard](assets/dashboard-preview_exec_summary_details.png)

![Power BI Order Transaction Analysis Dashboard](assets/dashboard-preview_customer_details.png)

![Power BI Order Transaction Analysis Dashboard](assets/dashboard-preview_product_details.png)

## How to Use This Report
1. Clone or download this repository and open the `.pbix` file in **Power BI Desktop**.
2. If prompted, update the data source file paths to point to your local directory.
3. Use the **`order_status`** slicer at the top of the report canvas to toggle between *Delivered*, *Not Delivered*, or *All* orders.
4. Use the category, customer, and date filters to inspect fulfillment rates and order trends across segments.
