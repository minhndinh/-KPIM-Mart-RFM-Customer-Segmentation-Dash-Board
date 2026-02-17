# Project Details — KPIM Mart RFM Customer Segmentation

---

## Why RFM for KPIM Mart?

The Marketing team wanted to move away from blanket promotions and instead run more targeted campaigns — retaining high-value customers, re-engaging those who hadn't purchased in a while, and converting new customers into regulars.

KPIM Mart's product range spans everyday consumables — groceries, packaged food, beverages, frozen goods — alongside less-frequent purchases like household appliances and kitchen items. This mix naturally creates very different purchasing patterns: some customers buy frequently in small amounts, others buy rarely but spend a lot. Treating them all the same way in marketing would be both inefficient and ineffective.

I chose RFM because it directly reflects the three behaviors that matter most in retail: **how recently** a customer engaged, **how often** they come back, and **how much** they're worth. Unlike demographic-based segmentation, RFM is grounded in actual transaction behavior — making it a more reliable signal for who to prioritize and how.

---

## Data Preparation

Raw data loaded from **Excel** into Power BI. I added four calculated columns directly into `dim_customer` to compute the base R-F-M values per customer:

- `DateLastPurchase` — most recent order date per customer
- `Total Recency` — days between last purchase and the latest date in the dataset
- `Total Frequency` — distinct order count per customer
- `Total Monetary` — total spend per customer
---

## Data Model
![data-model](Data%20Model.png)

Star schema with `fact_sales` at the center. The custom `segment` table connects to `dim_customer` via the combined `Score R-F-M` key — this means segment labels are looked up dynamically rather than hardcoded, making it easy to update the segmentation logic later without touching the DAX.

---

## Scoring Logic

### Score Recency
Recency measures **days since last purchase** — so a higher number is actually worse. The scoring is inverted: most inactive customers score 1, most recently active score 4. I used `PERCENTILE.EXC` to split customers into 4 equal-sized groups based on the actual data distribution.

```dax
Score Recency = 
VAR Percentile_25 = PERCENTILE.EXC(dim_customer[Total Recency], 0.25)
VAR Percentile_50 = PERCENTILE.EXC(dim_customer[Total Recency], 0.5)
VAR Percentile_75 = PERCENTILE.EXC(dim_customer[Total Recency], 0.75)
RETURN
IF(dim_customer[Total Recency] = BLANK(), BLANK(),
    IF(dim_customer[Total Recency] >= Percentile_75, 1,
        IF(dim_customer[Total Recency] >= Percentile_50, 2,
            IF(dim_customer[Total Recency] >= Percentile_25, 3, 4))))
```

### Score Frequency
I deliberately avoided percentiles here. After observing the data, the vast majority of customers had only 1–2 orders — using percentiles would have compressed almost everyone into the bottom two scores, making the segmentation meaningless. A direct business rule (1 order = 1, 2 = 2, 3 = 3, 4+ = 4) produces a more honest and interpretable result.

```dax
Score Frequency = 
IF(dim_customer[Total Frequency] >= 4, 4,
    IF(dim_customer[Total Frequency] = 3, 3,
        IF(dim_customer[Total Frequency] = 2, 2,
            IF(dim_customer[Total Frequency] = 1, 1, BLANK()))))
```

### Score Monetary
Standard percentile scoring — higher spend = higher score. Direction is straightforward unlike Recency.

```dax
Score Monetary = 
VAR Percentile_25 = PERCENTILE.EXC(dim_customer[Total Monetary], 0.25)
VAR Percentile_50 = PERCENTILE.EXC(dim_customer[Total Monetary], 0.5)
VAR Percentile_75 = PERCENTILE.EXC(dim_customer[Total Monetary], 0.75)
RETURN
IF(dim_customer[Total Monetary] = BLANK(), BLANK(),
    IF(dim_customer[Total Monetary] >= Percentile_75, 4,
        IF(dim_customer[Total Monetary] >= Percentile_50, 3,
            IF(dim_customer[Total Monetary] >= Percentile_25, 2, 1))))
```

### Combining Scores & Assigning Segments

```dax
Score R-F-M = [Score Recency] & "-" & [Score Frequency] & "-" & dim_customer[Score Monetary]

Segment = IF(RELATED(segment[Segment]) = BLANK(), "Other", RELATED(segment[Segment]))
```

With 4×4×4 = 64 possible combinations, not all map cleanly to a named segment — ambiguous combinations (e.g. 2-2-3) are classified as "Other". This is intentional: forcing every customer into a named segment would dilute the meaning of each group.

---

## Segment Table
![segment](segment.png)

---

## Dashboard
![dashboard](RFM%20dashboard.png)

> **Note on the R-F-M score distribution charts**: the "Other" segment is excluded from the Recency, Frequency, and Monetary score column charts. Since percentile splits produce equal-sized groups by design, including "Other" would flatten the distribution and hide the actual variation within meaningful segments.

---

## Slicers
- **Gender**
- **Card Tier**
- **Income Group**
- **Occupation**
- **Education**
