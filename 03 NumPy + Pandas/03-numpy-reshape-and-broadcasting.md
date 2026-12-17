# 3. NumPy Reshape and Broadcasting

## Reshape

`reshape` changes an array's dimensions while keeping its values in order. The new shape must contain the same total number of elements.

```python
import numpy as np

values = np.arange(6)
matrix = values.reshape(2, 3)
print(matrix)
# [[0 1 2]
#  [3 4 5]]

column = values.reshape(6, 1)
```

## Broadcasting

Vectorized arithmetic applies an operation to all array elements. Broadcasting extends this to compatible shapes, such as a scalar applied everywhere or a 1D row applied to each row of a 2D array.

```python
scores = np.array([78, 92, 85])
print(scores + 5)  # [83 97 90]

table = np.array([[78, 92], [85, 88], [90, 81]])
adjustments = np.array([1, 2])
print(table + adjustments)  # add one adjustment per column
```

Comparing dimensions from right to left, each pair must be equal or one dimension must be `1`. Incompatible shapes raise a `ValueError`.

### Practice

Reshape 12 values into a 3-by-4 array. Add 10 to every value, then add `[1, 2, 3, 4]` by column.
