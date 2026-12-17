# 4. Pandas Series and DataFrames

Pandas is a library for working with labeled, tabular data. A `Series` is a one-dimensional labeled sequence; a `DataFrame` is a two-dimensional table with row indexes and named columns. Install and import it with the conventional alias `pd`.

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

## Series: values and index labels

A Series contains values and an index. If you do not provide index labels, Pandas creates a default integer index. Use `.loc` to access a label and `.iloc` to access a position.

```python
scores = pd.Series([92, 78, 85], index=["Maya", "Leo", "Ava"], name="score")
print(scores.loc["Leo"])  # 78: by label
print(scores.iloc[0])     # 92: by position
print(scores.mean())
```

## Creating and inspecting a DataFrame

DataFrames can be created from dictionaries, lists of records, or files. Each dictionary value becomes a column, and columns must have compatible lengths.

```python
students = pd.DataFrame({
    "name": ["Maya", "Leo", "Ava"],
    "score": [92, 78, 85],
    "city": ["Pune", "Delhi", "Pune"],
})

print(students.head())       # first five rows
print(students.tail(2))      # last two rows
print(students.shape)        # (rows, columns)
print(students.columns)      # column names
print(students.index)        # row labels
print(students.dtypes)       # data type of each column
print(students.info())       # concise structure and non-missing counts
print(students.describe())   # summary statistics for numeric columns
```

## Select columns and rows

Selecting one column by its name returns a Series; selecting a list of columns returns a DataFrame. `.loc` uses labels and can select rows and columns together. `.iloc` uses integer positions.

```python
print(students["name"])                  # Series
print(students[["name", "score"]])       # DataFrame
print(students.loc[0, "name"])           # row label 0, one cell
print(students.loc[0:1, ["name", "score"]])
print(students.iloc[0, 1])                # first row, second column
print(students.iloc[:2, :])               # first two rows, all columns
```

## Add, update, and remove columns

Assign to a column name to create or update a column. Use `drop` to return a DataFrame without selected columns or rows; use `inplace=True` only when you explicitly want to mutate the existing object.

```python
students["passed"] = students["score"] >= 80
students["score_plus_five"] = students["score"] + 5
without_city = students.drop(columns=["city"])
```

## Read and write data

Pandas provides readers and writers for CSV, Excel, JSON, and other formats. For CSV, `index=False` prevents the row index from being written as an extra column.

```python
students = pd.read_csv("students.csv")
students.to_csv("students-output.csv", index=False)
# Excel files may require an additional engine package:
# table = pd.read_excel("students.xlsx")
```

### Practice

1. Create a Series with named index labels and retrieve a value by both label and position.
2. Create a DataFrame with product, category, and price columns. Inspect its shape, types, and summary statistics.
3. Add a Boolean column indicating whether price is above a chosen threshold.
