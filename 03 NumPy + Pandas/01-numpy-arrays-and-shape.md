# 1. NumPy Arrays and Shape

NumPy (Numerical Python) is a library for storing and calculating with numerical data. Its main object is the `ndarray`, a fast, multidimensional array. NumPy operations usually work on whole arrays at once, which is shorter and often faster than looping through Python lists.

Install NumPy and Pandas in your environment, then import NumPy with the conventional alias `np`:

```bash
python -m pip install numpy pandas
```

```python
import numpy as np
```

## Creating arrays

Create arrays from Python lists with `np.array`. A one-dimensional array is like a row of values; a two-dimensional array has rows and columns; arrays can have more dimensions too.

```python
scores = np.array([78, 92, 85, 88])
table = np.array([[78, 92], [85, 88], [90, 81]])
```

Use NumPy constructors when the values follow a pattern or need an initial value:

```python
np.zeros((2, 3))             # 2-by-3 array filled with 0.0
np.ones((2, 2), dtype=int)   # 2-by-2 integer array filled with 1
np.arange(0, 10, 2)          # [0 2 4 6 8], stop value is excluded
np.linspace(0, 1, 5)         # five evenly spaced values from 0 to 1
```

## Array data types

An array normally stores one data type (`dtype`). NumPy may convert values to a common type when constructing an array. Pick an explicit type when precision or memory matters.

```python
whole_numbers = np.array([1, 2, 3])
measurements = np.array([1.2, 2.5, 3.1])
print(whole_numbers.dtype)
print(measurements.dtype)

converted = whole_numbers.astype(float)
```

Avoid mixing unrelated values in one numerical array; conversion to a common type can produce unexpected results.

## Understanding shape and dimensions

`shape` is a tuple giving the length along each axis. For a 2D array, the first number is rows and the second is columns. `ndim` is the number of axes, `size` is the total number of elements, and `dtype` is the element type.

```python
scores = np.array([78, 92, 85, 88])
table = np.array([[78, 92], [85, 88], [90, 81]])

print(scores.shape)  # (4,)
print(scores.ndim)   # 1
print(table.shape)   # (3, 2): 3 rows and 2 columns
print(table.ndim)    # 2
print(table.size)    # 6 elements
print(table.dtype)   # integer type selected by NumPy
```

For machine learning, the distinction between `(4,)`, `(1, 4)`, and `(4, 1)` matters: they are a 1D array, a one-row 2D array, and a one-column 2D array.

```python
row = scores.reshape(1, 4)
column = scores.reshape(4, 1)
print(row.shape, column.shape)  # (1, 4) (4, 1)
```

## Basic array calculations

Arithmetic with a scalar is applied element by element. NumPy also provides aggregate calculations such as minimum, maximum, sum, and mean.

```python
scores = np.array([78, 92, 85, 88])
print(scores + 5)       # add five to every element
print(scores >= 85)     # Boolean result for each element
print(scores.mean())
print(scores.min(), scores.max(), scores.sum())
```

For 2D arrays, `axis=0` works down rows for each column; `axis=1` works across columns for each row.

```python
table = np.array([[78, 92], [85, 88], [90, 81]])
print(table.mean(axis=0))  # mean of each column
print(table.mean(axis=1))  # mean of each row
```

### Practice

1. Create a 3-by-4 integer array using `np.arange` and `reshape`.
2. Print its shape, dimensions, size, and data type.
3. Calculate the mean of each column and each row.
