# 6. Pandas Merge and Missing Values

## Merge DataFrames

`merge` combines DataFrames using one or more columns as keys, similar to a database join. The key should identify the intended records. If a key appears more than once on both sides, the result can contain multiple combinations of those rows.

```python
import pandas as pd

students = pd.DataFrame({"name": ["Maya", "Leo", "Ava"], "score": [92, 78, 85]})
grades = pd.DataFrame({"name": ["Maya", "Leo", "Ava"], "grade": ["A", "C", "B"]})

combined = students.merge(grades, on="name", how="left")
print(combined)
```

### Join types

- `how="inner"`: keep only keys that appear in both tables.
- `how="left"`: keep every left-table row and add matching right-table values.
- `how="right"`: keep every right-table row.
- `how="outer"`: keep every key from either table and fill unmatched columns with missing values.

```python
left = pd.DataFrame({"id": [1, 2, 3], "name": ["A", "B", "C"]})
right = pd.DataFrame({"id": [2, 3, 4], "score": [80, 90, 70]})

inner = left.merge(right, on="id", how="inner")
left_join = left.merge(right, on="id", how="left")
outer = left.merge(right, on="id", how="outer")
```

When the key columns have different names, specify `left_on` and `right_on`. If both tables have other columns with the same name, Pandas adds suffixes; set `suffixes` to make them meaningful. `validate` can catch unexpected key duplication.

```python
result = left.merge(right, left_on="id", right_on="id", how="left", validate="one_to_one")
```

Use `pd.concat` to stack DataFrames with the same kind of columns, rather than joining them by key.

## Missing values

Pandas represents absent values with markers such as `NaN`, `None`, or `NaT` (for date/time data). Missing values propagate through many calculations, so identify them and choose a deliberate handling strategy.

```python
data = pd.DataFrame({"name": ["Maya", "Leo", "Ava"], "score": [92, None, 85]})

print(data.isna())
print(data.isna().sum())  # missing count in each column
data["score"] = data["score"].fillna(data["score"].mean())
# Alternative: data = data.dropna(subset=["score"])
```

### Common missing-value choices

- `isna()` / `notna()` identify missing and present values.
- `dropna()` removes rows or columns with missing values; `subset` limits which columns are checked, and `how="all"` removes only fully empty rows.
- `fillna(value)` replaces missing cells with a chosen value. Use a statistic such as a median only when it makes sense for the data.
- `ffill` or `bfill` propagates neighboring values, often for ordered time-series data.

```python
data = pd.DataFrame({
    "name": ["Maya", "Leo", "Ava", None],
    "score": [92, None, 85, None],
    "city": ["Pune", "Delhi", None, None],
})

data["score"] = data["score"].fillna(data["score"].median())
data["city"] = data["city"].fillna("Unknown")
complete_scores = data.dropna(subset=["score"])
```

Do not fill every missing value with zero automatically: zero can be a real measurement and can distort averages. First ask why the value is missing and whether the row should be retained.

### Practice

1. Merge product information with a stock table using a product ID. Compare inner, left, and outer joins.
2. Check missing counts in every column after the merge.
3. Fill a missing category with `"Unknown"` and decide what to do about missing numeric values.
