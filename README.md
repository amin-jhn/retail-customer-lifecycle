# Retail Customer Lifecycle

A five-stage analysis of online retail invoices. The workflow cleans transaction records, explores order behavior by time, compares geographic markets, scores customers by recency, frequency, and monetary value (RFM), and tracks repeat purchases by monthly cohort.

## Run

Use Python 3.11 or 3.12. Put the original course workbook at `data/sales.xlsx`. The notebooks expect the course column names, including `InvoiceNumber`, `InvoiceDate`, and `CustomerId`.

~~~sh
python -m pip install -r requirements.txt
jupyter lab
~~~

Run the notebooks in order. The first writes `data/preprocessed_sales.csv` for the other four. Reruns write generated charts, statistics, and customer segments to `outputs/`.

| Step | Notebook | Analysis |
| --- | --- | --- |
| 1 | [Clean sales](notebooks/01-clean-sales.ipynb) | Check missing values, duplicates, zero prices, and cancellations |
| 2 | [Explore orders](notebooks/02-explore-orders.ipynb) | Measure order volume, weekday activity, and order value over time |
| 3 | [Compare markets](notebooks/03-compare-markets.ipynb) | Group countries by customer counts and sales |
| 4 | [Segment customers with RFM](notebooks/04-segment-customers-rfm.ipynb) | Assign customer segments from purchase behavior |
| 5 | [Measure cohort retention](notebooks/05-measure-cohort-retention.ipynb) | Compare active customers by acquisition month and cohort age |

## Recorded results

The exploration notebook counted 19,213 orders between December 1, 2009 and December 9, 2010 after preprocessing. Archived plots include [orders by weekday](results/orders-by-weekday.png), [order value over time](results/monthly-order-value.png), and the [market comparison](results/market-study.png).

![Retention across monthly acquisition cohorts](results/retention-heatmap.jpg)
