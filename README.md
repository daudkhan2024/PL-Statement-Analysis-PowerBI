# P&L Statement Analysis: Power BI

A Power BI finance view that rebuilds a company's **Profit & Loss statement** from transaction data and compares it year over year, with a focus on **pre-invoice deductions** (discounts agreed with customers before invoicing).

![P&L Statement dashboard](financial%20projecttt%2Cjpg-fotor-20251228195533.png)

---

## 🎯 Business problem

Finance needed to see how gross sales turn into net sales and gross margin, and how much each step of discounts and costs takes away, by market, customer and product segment.

## 📊 Dashboard contents

- **P&L statement**: gross sales → pre-invoice deduction → net invoice sales → post-invoice discounts and deductions → net sales → manufacturing, freight and other cost → gross margin and GM per unit
- Comparison to last year with **absolute and % YoY change**
- Monthly trend of pre-invoice deductions, selected year vs. previous year
- Breakdown by **market / customer** and by **segment / category**
- Slicers for fiscal year and quarter

## 💡 Key insights (fiscal year 2020 vs. 2019)

- **Gross sales grew about 156%** and **net sales about 141%**.
- **Pre-invoice deductions grew faster (about 163%)** than sales, so discounts are rising faster than revenue.
- **Gross margin % fell from 41.2% to 37.1%**, mostly because of higher deductions and manufacturing cost.
- Deductions peak in the **Oct–Dec quarter**, in line with seasonal promotions.

## 🛠️ What I did

- Modeled fact tables (sales, prices, costs) and dimensions (customer, product, date)
- Wrote DAX measures for each P&L line, YoY change and GM %
- Built a fiscal calendar (September–August) for year and quarter filtering

---

**Tools:** Power BI · DAX · Power Query · Data modeling  
**Author:** [Daud Khan](https://www.linkedin.com/in/muhammad-analytics/)
