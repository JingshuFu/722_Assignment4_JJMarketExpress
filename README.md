# MMGMT 722 Assignment 4 — J&J Market Express

This project examines delays, cancellations and customer complaints at five J&J Market Express stores from September 7 to November 1, 2026. Across the five stores, 3,521 of the 37,733 non-cancelled orders with valid ready and promised times were ready late (9.33%).

## Files

| File | Contents |
| --- | --- |
| [Assignment4_Jingshu_Fu.ipynb](Assignment4_Jingshu_Fu.ipynb) | Completed analysis for Parts 1–4, including SQL queries, dashboard charts, model results and the AI appendix. |
| [jj_market_express.duckdb](jj_market_express.duckdb) | Original database with the six source tables. The notebook uses this file to reproduce the analysis. |
| [jj_market_express_clean.duckdb](jj_market_express_clean.duckdb) | Standalone database with the source tables and the saved `orders_clean`, `orders_context` and `order_snapshots` views. |
| [MMGMT722_Assignment4.pdf](MMGMT722_Assignment4.pdf) | The instructor’s assignment brief and grading requirements. |

## Analysis overview

1. **Clean the order data.** I checked unmatched store IDs, duplicate orders and inconsistent timestamps in SQL. The cleaned data contains 40,212 distinct orders. I then matched each order to staffing and weather at the time it was placed.
2. **Reconstruct the Elmsford dashboard.** I used Plotly Express to compare waits on October 10 with the previous four Saturdays and to track arrivals, open orders and staffing. At 7 p.m., 27 orders were open and three were already overdue. The memo sets out what the shift lead could do in the next 30 minutes.
3. **Predict outcomes for open orders.** I used five-minute snapshots to compare logistic regression and a decision tree with a simple baseline. I also estimated the time remaining until pickup and tested both tasks on orders from the final two weeks.
4. **Analyze customer reviews.** I fine-tuned DistilBERT to identify complaint reasons, compared its predictions with a sentiment model and used it to classify the 602 uncoded reviews. I then compared complaints across stores with their late-order counts and rates.

## Reproduce the analysis or inspect the results

To reproduce the analysis, open the notebook from the repository root and run the cells in order using a local copy of `jj_market_express.duckdb`. Part 1 creates `orders_clean` and `orders_context`. Part 3 creates `order_snapshots`. DuckDB saves these views in the local database.

To inspect the finished views directly, open `jj_market_express_clean.duckdb` from the repository root. This example returns the number of cleaned orders and five-minute snapshots.

```python
import duckdb

with duckdb.connect("jj_market_express_clean.duckdb", read_only=True) as con:
    print(con.execute("""
        SELECT
            (SELECT COUNT(*) FROM orders_clean) AS orders,
            (SELECT COUNT(*) FROM order_snapshots) AS snapshots
    """).fetchone())
```

The expected result is `(40212, 194512)`.

## Submission

The notebook and its commit history are in this repository. The separate PDF report presents the answers, charts and shift memo by part and question, with the AI appendix at the end.
