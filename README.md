# YouTube Channel Data Analysis

End-to-end exploratory analytics pipeline built on YouTube Studio CSV exports using a reproducible file-based workflow.

![Final Summary Dashboard](./youtube_final_summary.png)

## Pipeline
1. **Extract:** Collect exported YouTube Studio CSV files.
2. **Convert:** Normalize schemas and store data as Parquet for compact storage.
3. **Query:** Run analytical SQL queries with DuckDB.
4. **Visualize:** Generate regression, top-performer, and share summaries in Matplotlib (`simba's_yt.ipynb`).

## Tech Stack
- Python, Pandas
- DuckDB, Parquet
- Matplotlib (Google Colab)

## Notes & Limitations
- Raw CSV/Parquet exports are intentionally excluded from this repository.
- Metric definitions and viral outliers can skew linear fits, so results are best read alongside sample context.
