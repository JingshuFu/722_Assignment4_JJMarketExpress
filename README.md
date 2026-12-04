# MMGMT 722 Assignment 4 — J&J Market Express

This project examines delays, cancellations and customer complaints at five J&J Market Express stores from September 7 to November 1, 2026. Across the five stores, 3,521 of the 37,733 non-cancelled orders with valid ready and promised times were ready late (9.33%). Counting 1,009 cancellations after the deadline as missed promises gives a broader measure of 11.69% (4,530 of 38,742).

## Files

| File | Contents |
| --- | --- |
| [Final report (PDF)](Assignment4_Jingshu_Fu_Report.pdf) | Answers for Parts 1–4, charts, the shift memo and the AI appendix. |
| [Assignment4_Jingshu_Fu.ipynb](Assignment4_Jingshu_Fu.ipynb) | Completed analysis for Parts 1–4, including SQL queries, dashboard charts, model results and the AI appendix. |
| [jj_market_express.duckdb](jj_market_express.duckdb) | Original database with the six source tables. The notebook uses this file to reproduce the analysis. |
| [jj_market_express_clean.duckdb](jj_market_express_clean.duckdb) | Standalone database with the source tables and the saved `orders_clean`, `orders_context` and `order_snapshots` views. |
| [MMGMT722_Assignment4.pdf](MMGMT722_Assignment4.pdf) | The instructor’s assignment brief and grading requirements. |

## Analysis overview

1. **Clean the order data.** I checked unmatched store IDs, duplicate orders and inconsistent timestamps in SQL. The cleaned data contains 40,212 distinct orders. I then matched each order to staffing and weather at the time it was placed.
2. **Reconstruct the Elmsford dashboard.** I used Plotly Express to compare waits on October 10 with the previous four Saturdays and to track arrivals, open orders and staffing on a shared time axis. At 7 p.m., 27 orders were open and three were already overdue. The memo sets out what the shift lead could do in the next 30 minutes.
3. **Predict outcomes for open orders.** I used five-minute snapshots to compare logistic regression and a decision tree with a simple baseline. I computed how many other orders were open at each check and added this feature to both models. Before the promise expired, decision-tree recall rose from 43.67% to 51.87%. Logistic regression with the queue caught 55.27% of failures. I used it to examine alert timing, and used a separate regression tree to estimate time until pickup.
4. **Analyze customer reviews.** I fine-tuned DistilBERT to identify complaint reasons, compared its predictions with a sentiment model and used it to classify the 602 uncoded reviews. I compared sentiment with the human complaint labels for 289 held-out reviews and linked store complaint patterns to both late readiness and order failure.

## Reproduce the analysis or inspect the results

To reproduce the analysis, open the notebook from the repository root and run the cells in order using a local copy of `jj_market_express.duckdb`. Part 1 creates `orders_clean` and `orders_context`. Part 3 creates `order_snapshots`. The final code cell closes DuckDB. The views can then be reopened from the database file in a new session.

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
