# Exceptions

An exception is an error raised while a program runs. Handle expected errors with `try` and `except` so the program can respond gracefully.

```python
try:
    age = int(input("Enter your age: "))
    print("Next year:", age + 1)
except ValueError:
    print("Please enter a whole number.")
```

Handle only errors you know how to recover from. Catching every error with a bare `except` can hide bugs.

## `else` and `finally`

`else` runs when no exception occurred. `finally` runs whether or not an exception occurred.

```python
try:
    result = 10 / float(input("Enter a number: "))
except ValueError:
    print("That was not a number.")
except ZeroDivisionError:
    print("Cannot divide by zero.")
else:
    print("Result:", result)
finally:
    print("Finished.")
```

Raise an exception when an input is invalid for your function: `raise ValueError("amount must be positive")`.
