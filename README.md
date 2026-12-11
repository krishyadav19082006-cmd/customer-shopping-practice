# Customer Shopping Practice

A Jupyter notebook that uses pandas to load customer purchase records and SQLite to answer four questions about shopping behavior.

## Questions explored

- How many purchases are in each product category?
- Which category has the highest average purchase amount?
- How many purchases had a discount applied?
- How much did customers spend on clothing?

## Run the notebook

1. Install pandas and Jupyter Notebook.

   ```bash
   python -m pip install pandas notebook
   ```

2. Place your `customer_shopping_behavior.csv` beside the notebook. The CSV should contain `Category`, `Purchase Amount (USD)`, and `Discount Applied`. Use `Yes` for purchases with a discount.
3. Open [customer_shopping_practice.ipynb](customer_shopping_practice.ipynb) in Jupyter and run all cells.

The notebook loads the CSV with `pd.read_csv()`, copies it into an in-memory SQLite table with `to_sql()`, and returns query results as pandas DataFrames. The queries use `WHERE`, `GROUP BY`, `COUNT`, `AVG`, and `SUM`. SQLite is included with Python.
