# 1. Variables and Data Types

## Variables

A variable is a name that refers to a value. Use `=` to assign a value. Python figures out the type automatically.

```python
student_name = "Maya"
age = 18
```

Variable names can contain letters, digits, and underscores, but cannot start with a digit. Names are case-sensitive. Prefer descriptive `snake_case` names such as `total_marks`.

## Common built-in data types

| Type | Meaning | Example |
|---|---|---|
| `int` | Whole number | `42` |
| `float` | Decimal number | `3.14` |
| `str` | Text | `"Hello"` |
| `bool` | True or false | `True` |
| `NoneType` | No value | `None` |

Check a value's type with `type()`:

```python
score = 92.5
print(type(score))  # <class 'float'>
```

## Type conversion

Convert values with functions such as `int()`, `float()`, and `str()`. Conversion only works when the value can be represented by the target type.

```python
age_text = "18"
age = int(age_text)
print(age + 1)  # 19
```

## Input and output

`input()` always returns text, so convert it before doing numeric calculations.

```python
name = input("Your name: ")
age = int(input("Your age: "))
print(f"Hello, {name}. Next year you will be {age + 1}.")
```

## Practice example: rectangle area

```python
length = float(input("Length: "))
width = float(input("Width: "))
area = length * width
print(f"Area: {area}")
```
