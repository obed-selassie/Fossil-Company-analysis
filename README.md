# Fossil: Demand & Inventory Analysis

**Tools:** Power BI, Excel

A group project from the Blossom Academy data analytics programme.

## 1. Business question

How can Fossil align production with customer demand, so that both overproduction and stock-outs shrink?

## 2. Data

44,000+ rows of monthly sales and inventory by SKU and sales channel, 2016–2021:

- Starting inventory
- Sell-in
- Sell-out
- On-hand inventory
- Leftover inventory

> **Note:** There is no 2020 data, and 2021 covers January–October only.

## 3. Key findings

1. **Demand fell 41% from 2016 to 2019.** Items sold dropped from 2.00B to 1.18B.
2. **December carries the year.** It brings 20% of each year’s sales, and October–December brings 36%.
3. **Supply ran ahead of demand.** Only 63% of the stock supplied (sell-in) was actually sold.
4. **Inventory fell, but sales fell faster.** December inventory dropped 55% from 2016 to 2019.

## 4. Recommendations

1. Plan supply from what customers buy (sell-out), not from last year’s shipments.
2. Build stock month by month ahead of the December peak.
3. Keep sell-in below sales until on-hand inventory reaches a target level.
4. Track sell-in against sell-out every month, by channel.

## 5. Files

| File | What it is |
|---|---|
| `FOSSIL.pbix` | Power BI report |
| `Fossil Company.pptx` | Final presentation: problem, insights, recommendations |
| `Dataset.csv`, | Source data |
| `FOSSIL.xlsx`, `FOSSIL_produced.xlsx` | Working and produced workbooks |
| `DataDictionary.xlsx` | Column definitions |
| `fossil.docx` | Company and dataset brief |

## 6. How to open

Open `FOSSIL.pbix` in Power BI Desktop.
