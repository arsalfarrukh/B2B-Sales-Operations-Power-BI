# B2B Commercial Sales & Fulfillment Analysis (Power BI & PL-300)

An end-to-end **Microsoft Power BI** portfolio project analyzing a 25,000-row Canadian B2B sales and order fulfillment dataset (`2024–2026`), built around **Kimball star-schema modeling**, **role-playing date relationships**, **explicit DAX measures**, and **Microsoft Power BI Data Analyst (PL-300)** design practices.

---

## Business Questions Answered

1. **Commercial Performance & Concentration (`Executive Overview`):** How are active net revenue and gross margin trending over time, where are revenue and order volume concentrated across Canadian sales regions and customer segments, and how much revenue is excluded once `Cancelled` orders are removed?
2. **Margin & Discounting Trade-Offs (`Margin & Discounting`):** How do discounting rates and product mix affect gross margin dollars and gross margin percentage across categories, customer segments, and account managers?
3. **Order Fulfillment & Pipeline Risk (`Fulfillment & Pipeline`):** How much revenue is currently tied up in `Pending` and `Backordered` orders, which open orders or regions carry the highest risk, and how does shipped revenue (`Ship_Date`) compare against booked revenue (`Order_Date`)?

---

## Data Model Architecture

* **Fact Table:** `Fact_Orders` (line-item grain across ~25,000 rows, with technical foreign keys hidden from report view).
* **Dimension Tables:** `Dim_Customer`, `Dim_Product`, `Dim_SalesRep`, and `Dim_Date` (marked as a Date Table with chronological sort columns).
* **Relationships & Cardinality:** One-to-many (`1:*`) single-direction cross-filtering from dimensions to `Fact_Orders`, with an **active** relationship on `Dim_Date[Date] -> Fact_Orders[Order_Date]` and an **inactive** role-playing relationship on `Dim_Date[Date] -> Fact_Orders[Ship_Date]` activated dynamically via `USERELATIONSHIP`.
* **Measures Organization:** All calculations centralized in a dedicated `_Measures` table using `VAR`/`RETURN` structure and safe `DIVIDE` handling.

![Star Schema Data Model](images/data_model_star_schema.png)

---

## Key DAX Measures

```dax
Net Revenue =
CALCULATE(
    SUMX(
        Fact_Orders,
        Fact_Orders[Quantity] * Fact_Orders[Unit_Price] * (1 - Fact_Orders[Discount_Pct])
    ),
    Fact_Orders[Order_Status] <> "Cancelled"
)

Gross Margin $ = [Net Revenue] - [Total COGS]

Gross Margin % = DIVIDE([Gross Margin $], [Net Revenue], 0)

% of Selected Revenue =
VAR CurrentRev = [Net Revenue]
VAR TotalFilteredRev =
    CALCULATE(
        [Net Revenue],
        ALLSELECTED(Fact_Orders)
    )
RETURN
    DIVIDE(CurrentRev, TotalFilteredRev, 0)

Shipped Revenue =
CALCULATE(
    [Net Revenue],
    USERELATIONSHIP(Dim_Date[Date], Fact_Orders[Ship_Date])
)
