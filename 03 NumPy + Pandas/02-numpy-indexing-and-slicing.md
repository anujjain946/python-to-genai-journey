# 2. NumPy Indexing and Slicing

NumPy uses zero-based indexes. For a two-dimensional array, specify `[row, column]`. A colon selects a range or all values along an axis.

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
```

### Practice

From a 3-by-4 array, select the value at row 3, column 2; the first two rows; and the last column.
