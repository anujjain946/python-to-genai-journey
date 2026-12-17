# 5. Pandas Filtering and GroupBy

Filtering selects rows that meet conditions; grouping summarizes rows that share category values. Both are common steps in data analysis.

```python
import pandas as pd

students = pd.DataFrame({
    "name": ["Maya", "Leo", "Ava", "Noah"],
    "score": [92, 78, 85, 88],
    "city": ["Pune", "Delhi", "Pune", "Delhi"],
})

passed = students[students["score"] >= 80]
print(passed[["name", "score"]])
print(students.loc[0, "name"])  # row label 0, name column
print(students.iloc[1, 1])       # second row, second column
```

## Filter rows with conditions

A comparison on a column returns a Boolean Series. Use it inside square brackets to keep rows where the result is `True`. Use `&` for “and” and `|` for “or”; wrap each condition in parentheses.

```python
high_scores = students[students["score"] >= 85]
pun_e_students = students[students["city"] == "Pune"]
high_score_pune = students[(students["score"] >= 85) & (students["city"] == "Pune")]
either_city = students[students["city"].isin(["Pune", "Delhi"])]
name_matches = students[students["name"].str.startswith("M")]
```

`.isin()` checks membership in a list of values. String methods are available through `.str`. Use `.between(low, high)` for an inclusive numeric range, or `.query()` for a readable expression on simple column names.

```python
mid_scores = students[students["score"].between(80, 90)]
also_mid_scores = students.query("score >= 80 and score <= 90")
```

## Sort results

`sort_values` sorts by one or more columns. Use `ascending=False` for descending order; `sort_index` sorts by row labels.

```python
by_score = students.sort_values("score", ascending=False)
by_city_then_score = students.sort_values(["city", "score"], ascending=[True, False])
```

## Group and aggregate

`groupby` follows a split-apply-combine pattern: split rows by group key, calculate a summary for each group, and combine the results. Common aggregations are `mean`, `sum`, `count`, `min`, `max`, and `size`. `count` excludes missing values; `size` counts rows.

```python
average_by_city = students.groupby("city")["score"].mean()
count_by_city = students.groupby("city")["name"].count()
print(average_by_city)
print(count_by_city)
```

Use `.agg()` to calculate several statistics at once or choose different calculations for different columns.

```python
summary = students.groupby("city")["score"].agg(["count", "mean", "min", "max"])
print(summary)

multiple_columns = students.groupby("city").agg(
    average_score=("score", "mean"),
    student_count=("name", "size"),
)
```

Grouping by more than one column creates a group for each combination. Set `as_index=False` when you want the group keys as ordinary columns in the result.

```python
students["class"] = ["A", "B", "A", "B"]
summary = students.groupby(["city", "class"], as_index=False)["score"].mean()
```

Remember that missing group-key values may be excluded by default. Handle missing values explicitly when they should form a group.

### Practice

1. Filter products above a chosen price and products in a selected set of categories.
2. Sort the filtered rows by price from highest to lowest.
3. Group products by category and calculate count, average, minimum, and maximum price.
