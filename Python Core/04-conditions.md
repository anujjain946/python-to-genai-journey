# 4. Conditions

Conditions let a program choose which instructions to run. Python uses `if`, optional `elif`, and optional `else`. Indentation (usually four spaces) marks each block.

```python
temperature = 25

if temperature > 30:
    print("Hot")
elif temperature >= 20:
    print("Comfortable")
else:
    print("Cool")
```

Python checks the conditions from top to bottom and runs the first matching block. `else` runs when none of the earlier conditions match.

## Combining conditions

Use `and`, `or`, and `not` to combine Boolean expressions.

```python
age = 16
has_permission = True

if age >= 18 or has_permission:
    print("Allowed")
else:
    print("Not allowed")
```

## Practice example: grade checker

```python
mark = int(input("Enter a mark from 0 to 100: "))

if mark < 0 or mark > 100:
    print("Mark must be between 0 and 100")
elif mark >= 80:
    print("Grade: A")
elif mark >= 60:
    print("Grade: B")
elif mark >= 40:
    print("Grade: C")
else:
    print("Grade: Needs improvement")
```
