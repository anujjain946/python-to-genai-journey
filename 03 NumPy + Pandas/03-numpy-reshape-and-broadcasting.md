# 3. NumPy Reshape and Broadcasting

Reshaping changes how an array is organized, while broadcasting lets arrays with compatible shapes participate in the same calculation.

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

Use `-1` for one dimension when NumPy can infer it from the element count. Only one dimension can be inferred this way. `.T` returns the transpose, swapping rows and columns for a 2D array.

```python
values = np.arange(12)
three_rows = values.reshape(3, -1)  # infer 4 columns
matrix = values.reshape(3, 4)
print(matrix.T.shape)  # (4, 3)
```

`reshape` preserves the order of the values; it does not sort or calculate new values. If the requested shape cannot contain all values, NumPy raises a `ValueError`.

## Combining and splitting arrays

`concatenate` joins arrays along an existing axis. The dimensions on the other axes must match.

```python
left = np.array([[1, 2], [3, 4]])
right = np.array([[5, 6]])
print(np.concatenate((left, right), axis=0))  # add a row
```

## Vectorized operations

Vectorization means applying arithmetic or comparisons to whole arrays without writing a Python loop. This is concise and takes advantage of NumPy's optimized implementation.

```python
scores = np.array([78, 92, 85])
curved = scores + 5
passed = curved >= 80
print(curved)  # [83 97 90]
print(passed)  # [ True  True  True]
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

### Broadcasting rules

Compare dimensions from right to left. Two dimensions are compatible when they are equal or one of them is `1`. Missing leading dimensions are treated as `1`. NumPy repeats values along size-1 dimensions conceptually; it usually does not create repeated copies in memory. If a pair of dimensions is incompatible, NumPy raises a `ValueError`.

```python
matrix = np.array([[10, 20, 30], [40, 50, 60]])  # shape (2, 3)
row = np.array([1, 2, 3])                         # shape (3,)
print(matrix + row)                              # row added to both rows

column = np.array([[100], [200]])                # shape (2, 1)
print(matrix + column)                           # value added to each row
```

Shapes `(2, 3)` and `(3,)` are compatible because `(3,)` is treated as `(1, 3)`. Shapes `(2, 3)` and `(2,)` are incompatible because the trailing dimensions `3` and `2` differ. Reshape the second array if you intend row-wise or column-wise behavior.

### Practice

1. Reshape 12 values into a 3-by-4 array and transpose it.
2. Add 10 to every value, then add `[1, 2, 3, 4]` by column.
3. Predict whether shapes `(4, 3)` and `(3,)`, `(4, 3)` and `(4,)`, and `(4, 3)` and `(4, 1)` can broadcast. Check your answers with NumPy.
