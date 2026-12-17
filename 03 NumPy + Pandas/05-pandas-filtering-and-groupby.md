# 5. Pandas Filtering and GroupBy

Use boolean conditions to filter rows. `.loc` selects by labels; `.iloc` selects by integer position.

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

`groupby` groups rows by one or more columns so you can calculate summaries such as a mean, sum, or count.

```python
average_by_city = students.groupby("city")["score"].mean()
count_by_city = students.groupby("city")["name"].count()
print(average_by_city)
print(count_by_city)
```

### Practice

Filter products above a chosen price and calculate the average price for each category.
