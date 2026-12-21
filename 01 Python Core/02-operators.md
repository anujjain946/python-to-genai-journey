# 2. Operators

Operators perform calculations or comparisons on values.

## Arithmetic operators

| Operator | Meaning | Example result |
|---|---|---|
| `+` | Addition | `7 + 2` → `9` |
| `-` | Subtraction | `7 - 2` → `5` |
| `*` | Multiplication | `7 * 2` → `14` |
| `/` | Division (returns a float) | `7 / 2` → `3.5` |
| `//` | Floor division | `7 // 2` → `3` |
| `%` | Remainder | `7 % 2` → `1` |
| `**` | Power | `7 ** 2` → `49` |

```python
total = 23
group_size = 5
print(total // group_size)  # 4 full groups
print(total % group_size)   # 3 left over
```

## Comparison operators

Comparisons produce `True` or `False`: `==`, `!=`, `<`, `>`, `<=`, `>=`.

```python
age = 18
print(age >= 18)  # True
print(age == 21)  # False
```

Use `==` to compare values; a single `=` assigns a value.

## Logical operators

`and` is true when both conditions are true; `or` is true when either is true; `not` reverses a Boolean value.

```python
age = 20
has_ticket = True
can_enter = age >= 18 and has_ticket
print(can_enter)  # True
```

## Assignment operators

Assignment shortcuts update a variable: `+=`, `-=`, `*=`, `/=`.

```python
points = 10
points += 5  # same as points = points + 5
print(points)  # 15
```

## Practice example: even or odd

```python
number = int(input("Enter a whole number: "))
is_even = number % 2 == 0
print("Even:", is_even)
```
