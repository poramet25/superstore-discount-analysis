# Superstore Discount Analysis

How do discounts relate to profit in retail sales data?

**Tools:** Python, pandas, Matplotlib, Jupyter Notebook, Claude (AI assistant)

## Key Findings
- 18.7% of the 9,977 sales records lost money.
- Discounts of 30% or more lost money on average, while discounts up to 20% were profitable on average.
- A 20% discount cap could raise profit by an estimated 47–77%, assuming costs and other sales stay the same.

## Limitations
- The data shows a relationship, not proof that discounts cause losses.
- There are no dates or customer IDs, so customer reactions cannot be measured.

## Use of AI
I used Claude to help choose the analysis approach, write and simplify code, draft the text, and check the results.

## Files
- `superstore_discount_analysis.ipynb`: the analysis
- `SampleSuperstore.csv`: the data (9,994 rows before removing 17 duplicates)

## How to Run
1. Run `pip install pandas matplotlib notebook`
2. Keep both files in the same folder.
3. Open the notebook and choose **Run All**.

## Data Source
[SampleSuperstore dataset on Kaggle](https://www.kaggle.com/datasets/ibrahimelsayed182/superstore)
