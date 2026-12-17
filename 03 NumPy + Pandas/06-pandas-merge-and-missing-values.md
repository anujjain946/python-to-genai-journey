# 6. Pandas Merge and Missing Values

## Merge DataFrames

`merge` joins tables using matching key columns. An inner join keeps matching keys; a left join keeps every row from the left table; an outer join keeps keys from both tables.

```python
import pandas as pd

students = pd.DataFrame({"name": ["Maya", "Leo", "Ava"], "score": [92, 78, 85]})
grades = pd.DataFrame({"name": ["Maya", "Leo", "Ava"], "grade": ["A", "C", "B"]})

combined = students.merge(grades, on="name", how="left")
print(combined)
```

## Missing values

Use `isna` to find missing values, `dropna` to remove rows with missing data, or `fillna` to replace missing values. Select a replacement that suits the data.

```python
data = pd.DataFrame({"name": ["Maya", "Leo", "Ava"], "score": [92, None, 85]})

print(data.isna())
data["score"] = data["score"].fillna(data["score"].mean())
# Alternative: data = data.dropna(subset=["score"])
```

For numeric data, a mean or median may be appropriate. For categories, a label such as `"Unknown"` may be clearer.

### Practice

Merge product information with a stock table. Check for missing stock counts and choose whether to fill or remove them.
