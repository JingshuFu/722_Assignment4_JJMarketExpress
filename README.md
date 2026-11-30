# MMGMT 722 Assignment 4 — J&J Market Express

This project examines order readiness, cancellations, and customer complaints for J&J Market Express, an online grocery service operating at five stores. The data covers September 7 to November 1, 2026.

The assignment asks where delays occur, whether failures can be predicted while orders are still in progress, and what customers say about the service.

## Files

| File | Purpose |
| --- | --- |
| `Assignment4_Jingshu_Fu.ipynb` | Notebook for the assignment analysis. Currently initialized with a title and an empty code cell. |
| `jj_market_express.duckdb` | Local DuckDB database supplied for the assignment. |
| `MMGMT722_Assignment4.pdf` | Assignment instructions and grading requirements. |

## Planned analysis

1. **Explore and prepare the data with SQL.** Inspect tables and joins, check timestamp consistency, and create `orders_clean` and `orders_context`.
2. **Build the store dashboard.** Use Plotly Express to show the Elmsford store's position at 7:00 p.m. on October 10, 2026, then write a short operational memo.
3. **Predict outcomes for open orders.** Build snapshots at five-minute intervals, compare logistic regression and a tree-based model with a baseline, and predict remaining time until pickup.
4. **Analyze customer reviews.** Fine-tune DistilBERT to classify complaint reasons, compare it with a sentiment model, and examine complaint patterns across stores.

Parts 2–4 must use only information available at the relevant observation or prediction time.

## Working with the database

Run the notebook from this repository's root folder so that relative file paths resolve correctly. Connect to the local database from Python with `duckdb`.

```python
import duckdb

connection = duckdb.connect("jj_market_express.duckdb")
connection.sql("SHOW TABLES").show()
connection.close()
```

Tables and views created in this database are saved in the local `.duckdb` file. Follow the assignment instructions when preparing and querying the data.

## Submission

The final submission includes code in this GitHub repository with a commit history showing the work, and a PDF report organized by part and question. The report must end with an AI-use appendix describing the tools used, issues identified in their answers, and how the code and results were verified.
