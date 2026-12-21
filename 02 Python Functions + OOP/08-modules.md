# Modules

A module is a Python file that contains code you can reuse. Import a built-in module with `import` and access its features using dot notation.

```python
import math

print(math.sqrt(25))  # 5.0
```

Import a specific name when useful:

```python
from random import randint

print(randint(1, 6))  # a random integer from 1 to 6
```

## Create and import your own module

Create `helpers.py` in the same folder:

```python
def double(number):
    return number * 2
```

Then use it from another Python file in that folder:

```python
import helpers

print(helpers.double(7))  # 14
```

Keep runnable program code behind `if __name__ == "__main__":` when a module should also be safely imported by other files.
