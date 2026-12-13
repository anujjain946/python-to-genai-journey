# Lambda Functions

A `lambda` creates a small anonymous function containing one expression. Use `def` for functions that need multiple statements or a descriptive reusable name.

```python
double = lambda number: number * 2
print(double(5))  # 10
```

Lambda functions can accept more than one argument:

```python
add = lambda a, b: a + b
print(add(3, 4))  # 7
```

They are often useful as a short key function for sorting:

```python
students = [("Mina", 82), ("Dev", 95), ("Ari", 88)]
by_score = sorted(students, key=lambda student: student[1])
print(by_score)
```

For clarity, avoid lambdas when a regular `def` would be easier to understand.
