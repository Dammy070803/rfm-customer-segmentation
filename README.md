# Customer Segmentation with RFM Analysis (Python)

## Business problem
An online retailer cannot give every customer the same offer. Which customers should it reward, which should it try to win back, and where should it spend less? This project groups customers by **Recency** (days since last purchase), **Frequency** (number of orders) and **Monetary value** (net spend after returns) to answer that.

## Data
**Online Retail II**, UCI Machine Learning Repository: real transactions from a UK online retailer, December 2009 to December 2011 (two yearly sheets, about 1 million rows).

The data is not included in this repository. To reproduce the results, download it from the UCI repository and save it as `data/online_retail_II.xlsx`.

## Tools
Python, pandas, matplotlib, VS Code

## Method
1. Loaded both yearly sheets and combined them.
2. Cleaned the data: removed exact duplicates, rows with no Customer ID, non-product codes (such as postage) and zero-price rows.
3. Treated invoices starting with "C" as cancellations: excluded from order counts, but subtracted from net revenue.
4. Calculated R, F and M for each customer, using the day after the last sale as the snapshot date.
5. Scored each measure from 1 to 5 using quintiles (recency reversed, so recent customers score higher).
6. Assigned segments with business rules: Champions, Loyal, New or Promising, At Risk, Needs Attention, Hibernating.
7. Compared each segment's share of customers with its share of revenue.

## Results

### Segmented customers
I segmented **5,838 customers**, who generated **$16.4 million** in net revenue, into six groups. **Champions** made up just **21.8%** of customers but generated **69.0%** of revenue (about $8,900 per customer), so the business depends heavily on one in five customers. Together with **Loyal** customers, they account for **84.8%** of revenue. At the other end, **Hibernating** customers are the largest group (**31.1%** of customers) but contribute only **4.2%** of revenue, and they last bought an average of **443 days** before the end of the data. **At Risk** customers are worth watching: they ordered about 6 times on average (similar to Loyal customers) but have been silent for about **359 days**, and they hold **$1.36 million** (8.3%) of revenue.

| Segment | Customers | Customer % | Revenue % | Total revenue ($) | Avg. recency (days) | Avg. orders |
|---|---|---|---|---|---|---|
| Champions | 1,272 | 21.8% | 69.0% | 11,283,650 | 19.4 | 17.1 |
| Loyal | 1,404 | 24.0% | 15.8% | 2,591,486 | 70.3 | 5.4 |
| At Risk | 521 | 8.9% | 8.3% | 1,358,919 | 359.0 | 6.1 |
| Hibernating | 1,814 | 31.1% | 4.2% | 685,985 | 443.2 | 1.6 |
| New or Promising | 448 | 7.7% | 1.5% | 244,596 | 27.8 | 1.5 |
| Needs Attention | 379 | 6.5% | 1.2% | 196,935 | 105.6 | 1.4 |

![Share of customers vs share of revenue](outputs/segments.png)

### Proposed targeted retention actions
My recommended priority is: **protect Champions, win back At Risk customers, move Loyal customers up, and spend as little as possible on Hibernating customers.**

1. **Champions (1,272 customers, 69.0% of revenue): protect.** Losing even a small share would hurt revenue more than any other segment, so offer loyalty perks, early access to new products and a dedicated contact for the biggest accounts. Avoid blanket discounts, since these customers already buy often (about 17 orders each).
2. **At Risk (521 customers, $1.36M): win back, and do it first.** These customers used to buy regularly but have been silent for about a year, so the chance of winning them back falls with every month. Send a personal message that refers to what they used to buy, include a time-limited offer, and ask why they stopped.
3. **Loyal (1,404 customers, 15.8% of revenue): grow.** They buy about 5 times and are still active (about 70 days since their last order), but spend about $1,850 each against about $8,900 for Champions. Offer product bundles, recommendations based on past purchases and volume-based rewards to move them towards Champion behaviour.
4. **New or Promising (448 customers): convert.** They bought recently but only once or twice. Send a welcome message and a second-order incentive, because a second purchase is what turns a new customer into a loyal one.
5. **Needs Attention (379 customers): remind.** Send a time-limited reminder based on their past purchases while they are still reasonably recent (about 106 days).
6. **Hibernating (1,814 customers, 4.2% of revenue): low cost only.** This is the biggest group but the least valuable, so use a cheap email-only campaign and stop contacting customers who do not respond.

| Segment | Success measure |
|---|---|
| Champions | Repeat rate |
| At Risk | Reactivation rate |
| Loyal | Average order value |
| New or Promising | Second purchases |
| Needs Attention | Response rate |
| Hibernating | Cost per returning customer |

## Limitations
- The data is from 2009-2011, so this shows a method, not current customer behaviour.
- Many transactions have no Customer ID, so results cover identified customers only.
- The largest customer spent about £578,000 (net), which suggests some customers are wholesalers. A few very large accounts may be inflating the Champions figures, so check this before relying on the 69% share.
- Revenue is not profit.
- RFM describes past behaviour. It does not predict it or prove an offer will work. The next step would be an A/B test of the proposed actions.

## How to run
```bash
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1      Mac/Linux: source .venv/bin/activate
pip install pandas matplotlib openpyxl
python rfm.ipynb
```
Outputs are saved in the `outputs/` folder: `segments.png`, `segment_summary.csv` and `customer_segments.csv`.

## Project structure
```
rfm-project/
├── data/          (not tracked)
├── outputs/
├── rfm.ipynb
├── README.md
└── .gitignore

```
DONE BY: DAMANPREET SINGH
