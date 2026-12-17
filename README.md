# pandas for data analysts

8 hands-on Jupyter notebooks that teach pandas the way data analysts use it at work: loading and inspecting data, cleaning a messy export, `groupby` and pivot tables, joins with `merge`, dates and time series, and three short end-to-end analyses.

Every notebook runs on free synthetic datasets with an Indian business context (kirana stores, UPI, food delivery, HR, e-commerce, campus placements) and was executed before publishing, so the outputs you see are real.

## Notebooks

| # | Notebook | What you learn | Colab |
|---|---|---|---|
| 1 | [Load and inspect a dataset](notebooks/01-load-and-inspect-data.ipynb) | The first ten minutes with any new file: load it, check its shape, types, missing values and a few summary numbers. Dataset: synthetic UPI transactions. | [Open](https://colab.research.google.com/github/SikhoNow/pandas-for-data-analysts/blob/main/notebooks/01-load-and-inspect-data.ipynb) |
| 2 | [Clean a messy dataset](notebooks/02-clean-messy-data.ipynb) | A real-looking export with duplicates, three date formats, inconsistent city names and blanks. Dataset: synthetic kirana store sales (raw version). | [Open](https://colab.research.google.com/github/SikhoNow/pandas-for-data-analysts/blob/main/notebooks/02-clean-messy-data.ipynb) |
| 3 | [groupby and pivot tables](notebooks/03-groupby-and-pivot-tables.ipynb) | Answer business questions with `groupby`, `agg` and `pivot_table`. Dataset: synthetic kirana store sales (clean). | [Open](https://colab.research.google.com/github/SikhoNow/pandas-for-data-analysts/blob/main/notebooks/03-groupby-and-pivot-tables.ipynb) |
| 4 | [Join tables with merge](notebooks/04-merge-tables.ipynb) | Combine two related tables the way you would with a SQL join. Dataset: synthetic food delivery orders and restaurants. | [Open](https://colab.research.google.com/github/SikhoNow/pandas-for-data-analysts/blob/main/notebooks/04-merge-tables.ipynb) |
| 5 | [Dates and time series](notebooks/05-dates-and-time-series.ipynb) | Extract parts of dates, resample by day or month, and compute growth and rolling averages. Dataset: synthetic UPI transactions. | [Open](https://colab.research.google.com/github/SikhoNow/pandas-for-data-analysts/blob/main/notebooks/05-dates-and-time-series.ipynb) |
| 6 | [HR attrition analysis](notebooks/06-hr-attrition-analysis.ipynb) | A short end-to-end analysis: attrition rate overall and by segment, with a chart. Dataset: synthetic HR attrition data. | [Open](https://colab.research.google.com/github/SikhoNow/pandas-for-data-analysts/blob/main/notebooks/06-hr-attrition-analysis.ipynb) |
| 7 | [E-commerce returns root cause](notebooks/07-ecommerce-returns.ipynb) | Join orders with returns and find where returns come from. Dataset: synthetic e-commerce orders and returns. | [Open](https://colab.research.google.com/github/SikhoNow/pandas-for-data-analysts/blob/main/notebooks/07-ecommerce-returns.ipynb) |
| 8 | [Campus placement analysis](notebooks/08-placement-analysis.ipynb) | Combine students and offers to see what is associated with getting placed. Dataset: synthetic campus placement data. | [Open](https://colab.research.google.com/github/SikhoNow/pandas-for-data-analysts/blob/main/notebooks/08-placement-analysis.ipynb) |

## Run them

**In the browser (no install):** click any "Open" link above to run the notebook in Google Colab.

**On your laptop:**
```bash
git clone https://github.com/SikhoNow/pandas-for-data-analysts.git
cd pandas-for-data-analysts
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

The notebooks read the data straight from [SikhoNow/datasets](https://github.com/SikhoNow/datasets), so you need an internet connection the first time.

## How to learn from them

1. Read the question in each markdown cell and try to write the code yourself first.
2. Run the cell and compare.
3. Change something: a different column, a different grouping, a different chart.
4. Then take on a full project from [data analyst portfolio projects](https://github.com/SikhoNow/data-analyst-portfolio-projects).

## Related
- [pandas glossary terms with examples](https://github.com/SikhoNow/data-analytics-glossary/blob/main/terms/python.md)
- [Python for data analysis: 10 pandas examples](https://sikhonow.in/blog/python-for-data-analysis-pandas-10-examples)
- [pandas interview questions](https://sikhonow.in/blog/python-pandas-interview-questions-data-analysts)
- [Data analyst interview questions with answers](https://github.com/SikhoNow/data-analyst-interview-questions)

## License

[CC BY 4.0](LICENSE). Please credit: "pandas notebooks by SikhoNow (https://sikhonow.in)".

## About SikhoNow

[SikhoNow](https://sikhonow.in) teaches data analysis to Indian college students and freshers: Excel, SQL, Python, Power BI and using AI the smart way, in a live, small-batch program with real projects.

Free resources:
- [Free data analyst skill assessment](https://sikhonow.in/free-assessment): 10 minutes, AI-graded, with an honest report
- [SQL practice in the browser](https://sikhonow.in/sql-practice)
- [Portfolio projects with step-by-step guides](https://sikhonow.in/projects)
- [Free practice datasets](https://github.com/SikhoNow/datasets)
- [Data analytics glossary](https://sikhonow.in/glossary)
- [Free data tools](https://sikhonow.in/tools) and [blog](https://sikhonow.in/blog)
