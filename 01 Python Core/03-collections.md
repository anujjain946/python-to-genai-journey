# 3. Collections

Collections store multiple values. Python's common built-in collections are lists, tuples, sets, and dictionaries.

## List

A list is ordered and changeable. It can contain repeated values.

```python
scores = [88, 92, 75]
scores.append(95)
print(scores[0])  # 88 (indexes start at 0)
print(len(scores))  # 4
```

Use `scores[index]` to access an item. An index outside the list raises an `IndexError`.

## Tuple

A tuple is ordered and cannot be changed after it is created.

```python
point = (4, 7)
x, y = point  # unpack the two values
print(x, y)
```

## Set

A set stores unique values. It is useful for removing duplicates and checking membership. Sets do not promise a particular display order.

```python
colors = {"red", "blue", "red"}
colors.add("green")
print(len(colors))  # 3
print("blue" in colors)  # True
```

## Dictionary

A dictionary stores key-value pairs. Keys are used to look up values.

```python
student = {"name": "Maya", "age": 18}
student["grade"] = "A"
print(student["name"])  # Maya
```

Use `.get(key)` when a key may be missing: `student.get("email")` returns `None` if it is absent.

## Practice example: shopping list

```python
shopping_list = ["milk", "bread", "apples"]
shopping_list.append("rice")

for item in shopping_list:
    print("Buy:", item)
```
