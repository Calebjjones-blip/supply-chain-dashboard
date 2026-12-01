# Supply Chain Cost Optimization Dashboard (Power BI)

An end-to-end Power BI analysis of 180K+ supply chain orders that finds **why more than half of all deliveries arrive late** and **where $4M in profit is being lost**, then turns those findings into three concrete business recommendations.

![Delivery performance](01_delivery_performance.png)

---

## The business problem

A global retailer runs a 12% profit margin on about $32M in sales. On the surface, that looks healthy. This project asks two questions:

1. **Delivery:** Are orders arriving when customers were promised? If not, why?
2. **Profit:** Is the 12% margin hiding losses? If so, where do they come from?

## Data

- **Source:** [DataCo Smart Supply Chain dataset (Kaggle)](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)
- **Size:** 180,519 order-item rows, 53 columns, 2015–2018
- **Grain:** one row per item in an order, so one order can span several rows

> The raw CSV (~91 MB) isn't included in this repo. Download it from Kaggle to reproduce the analysis.

## Approach

**1. Data preparation (Power Query)**
- Trimmed 53 columns down to the 25 needed for the analysis
- Removed customer personal data (names, emails, passwords, addresses)
- Fixed data types and renamed columns for readable DAX
- Excluded `CANCELED` and `SUSPECTED_FRAUD` orders, which never became real sales

**2. Measures (DAX)**

| Measure | Formula |
|---|---|
| Total Sales | `SUM([Order Item Total])` |
| Total Profit | `SUM([Profit])` |
| Profit Margin % | `DIVIDE([Total Profit], [Total Sales])` |
| Total Orders | `DISTINCTCOUNT([Order Id])` |
| Late Delivery Rate | `AVERAGE([Late delivery flag])` |
| Avg Days Scheduled / Actual | `AVERAGE([Day shipping scheduled])` / `AVERAGE([Days shipping actual])` |
| Total Losses | `CALCULATE([Total Profit], [Profit] < 0)` |
| Loss-Making Order % | `DIVIDE(CALCULATE([Total Orders], [Profit] < 0), [Total Orders])` |

**3. Analysis.** I tested one hypothesis at a time and kept the ones the data supported.

**4. Dashboard.** Three pages, from problem to evidence to action, with synced slicers for Market, Department and Year.

---

## Key findings

### 1. Premium shipping is the least reliable
| Shipping mode | Late rate | Promised days | Actual days |
|---|---|---|---|
| First Class | **100%** | 1 | 2 |
| Second Class | **80%** | 2 | 4 |
| Same Day | 48% | 0 | 0.5 |
| Standard Class | 40% | 4 | 4 |

Every First Class order arrives late. The operation isn't failing. **The delivery promises are unrealistic:** premium modes consistently take about twice the promised time, while Standard Class hits its target. Second Class takes as long as Standard, even though customers pay more for it.

### 2. $4M in hidden losses
- **37.5%** of orders contain at least one item sold at a loss
- About **$4M in losses** cancels out roughly half of gross profit
- A small group of **10 products** accounts for most of the losses, led by the Field & Stream Sportsman 16 Gun Fire Safe (about $0.7M)

![Profitability](02_profitability.png)

### 3. What I tested and ruled out
- **Discounts:** about 20% of orders
