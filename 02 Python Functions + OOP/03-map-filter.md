# `map()` and `filter()`

`map(function, iterable)` applies a function to each item. In Python 3 it returns an iterator, so use `list()` to display or store all results at once.

```python
numbers = [1, 2, 3, 4]
squares = list(map(lambda number: number ** 2, numbers))
print(squares)  # [1, 4, 9, 16]
```

`filter(function, iterable)` keeps the items for which the function returns a truthy value.

```python
numbers = [1, 2, 3, 4, 5, 6]
evens = list(filter(lambda number: number % 2 == 0, numbers))
print(evens)  # [2, 4, 6]
```

## With named functions

Named functions can make the operation easier to read:

```python
def is_long_word(word):
    return len(word) >= 5

words = ["cat", "tiger", "owl", "eagle"]
long_words = list(filter(is_long_word, words))
print(long_words)  # ['tiger', 'eagle']
```

For simple transformations, a list comprehension is another readable option: `[number ** 2 for number in numbers]`.
