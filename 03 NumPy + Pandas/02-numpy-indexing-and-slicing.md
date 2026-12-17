# 2. NumPy Indexing and Slicing

NumPy uses zero-based indexes: the first element is at index `0`, and negative indexes count from the end (`-1` is the last element). Indexing selects individual values; slicing selects a range. A slice has the form `start:stop:step`: `start` is included and `stop` is excluded.

```python
import numpy as np

scores = np.array([78, 92, 85, 88])
table = np.array([[78, 92], [85, 88], [90, 81]])

print(scores[0])       # 78, first element
print(scores[-1])      # 88, last element
print(scores[1:3])     # [92 85], stop index is excluded
print(table[0, 1])     # 92, first row and second column
print(table[1])        # [85 88], second row
print(table[:, 0])     # [78 85 90], first column from every row
print(table[0:2, :])  # first two rows, all columns
print(scores[::2])     # every second value
print(scores[::-1])    # reversed order
```

## Selecting 2D array values

For a 2D array, use `[row, column]`. A colon (`:`) means “all values” for that axis. You can combine slices to take a rectangular part of an array.

```python
data = np.array([
    [10, 11, 12, 13],
    [20, 21, 22, 23],
    [30, 31, 32, 33],
])

print(data[1, 2])       # 22: second row, third column
print(data[:, 1])       # [11 21 31]: second column
print(data[0, :])       # first row
print(data[:2, 1:3])    # first two rows, columns 2 and 3
print(data[-1, -1])     # 33: bottom-right value
```

## Boolean indexing

A comparison creates a Boolean array. Use it as a mask to select values that meet a condition. Combine multiple conditions with `&` (and), `|` (or), and parentheses around each condition.

```python
scores = np.array([78, 92, 85, 88, 67])
print(scores[scores >= 85])  # [92 85 88]

table = np.array([[78, 92], [85, 88], [90, 81]])
print(table[table >= 90])    # values >= 90, flattened selection
print(table[(table >= 80) & (table < 90)])
```

To update matching values, assign through the mask:

```python
scores[scores < 80] = 80  # set all scores below 80 to 80
```

## Views and copies

Basic slices generally return a *view* of the original array, so editing the slice can change the source. Use `.copy()` when you need an independent array. Boolean indexing returns a copy.

```python
values = np.array([1, 2, 3, 4])
part = values[1:3]
part[0] = 99
print(values)  # [1 99 3 4]

safe_part = values[1:3].copy()
```

### Practice

1. From a 3-by-4 array, select the value at row 3, column 2; the first two rows; and the last column.
2. Select all values in a score array that are at least 80, then replace values below 80 with 80.
3. Take a slice, change one value, and observe whether the original changed. Repeat with `.copy()`.
