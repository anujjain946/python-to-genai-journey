# 5. Loops

Loops repeat instructions. Use a `for` loop to visit items or a known range of values. Use a `while` loop to repeat while a condition remains true.

## `for` loop and `range()`

`range(stop)` produces numbers from `0` up to, but not including, `stop`.

```python
for number in range(1, 6):
    print(number)  # 1 through 5
```

Loop over a collection directly:

```python
fruits = ["apple", "banana", "mango"]
for fruit in fruits:
    print(fruit)
```

## `while` loop

A `while` loop checks its condition before each repetition. Update the condition inside the loop so it eventually becomes false.

```python
count = 3
while count > 0:
    print(count)
    count -= 1
print("Go!")
```

## `break` and `continue`

`break` exits the loop. `continue` skips to the next repetition.

```python
for number in range(1, 8):
    if number == 3:
        continue  # skip 3
    if number == 6:
        break  # stop before 6
    print(number)  # 1, 2, 4, 5
```

## Practice example: sum numbers

```python
total = 0
for number in range(1, 6):
    total += number

print("Sum:", total)  # 15
```

## Common loop mistake

If a `while` loop's condition never becomes false, it runs forever. Make sure the loop body changes a value used by its condition, or provide another clear exit such as `break`.
