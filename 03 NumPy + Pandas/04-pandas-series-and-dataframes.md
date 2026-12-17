# 4. Pandas Series and DataFrames

Pandas adds labels to data. A `Series` is a labeled one-dimensional sequence. A `DataFrame` is a table of rows and named columns.

```python
import pandas as pd

names = pd.Series(["Maya", "Leo", "Ava"], name="name")

students = pd.DataFrame({
    "name": ["Maya", "Leo", "Ava"],
    "score": [92, 78, 85],
    "city": ["Pune", "Delhi", "Pune"],
})

print(students.shape)      # (3, 3)
print(students.columns)    # column labels
print(students["score"])  # score Series
print(students.head(2))    # first two rows
```

Pandas also reads common file formats:

```python
# students = pd.read_csv("students.csv")
# students.to_csv("students-output.csv", index=False)
```

### Practice

Create a DataFrame with product, category, and price columns. Print its shape and select the price column.
