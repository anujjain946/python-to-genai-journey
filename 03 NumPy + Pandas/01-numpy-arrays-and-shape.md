# 1. NumPy Arrays and Shape

NumPy provides efficient arrays for numerical work. Install the libraries and import NumPy with the common alias `np`:

```bash
python -m pip install numpy pandas
```

```python
import numpy as np

scores = np.array([78, 92, 85, 88])
print(scores.shape)  # (4,): four elements in one dimension
print(scores.ndim)   # 1

table = np.array([[78, 92], [85, 88], [90, 81]])
print(table.shape)   # (3, 2): three rows and two columns
print(table.size)    # 6 total elements
```

An `ndarray` usually contains values of one data type. Use `np.zeros`, `np.ones`, or `np.arange` to create arrays programmatically.

```python
print(np.zeros((2, 3)))  # 2 rows by 3 columns
print(np.arange(0, 10, 2))  # [0 2 4 6 8]
```

### Practice

Create a 3-by-4 array of integers. Print its shape, number of dimensions, and total number of values.
