# Functions

A function is a named, reusable block of code. Define one with `def`, then call it by writing its name followed by parentheses.

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Asha")
```

## Parameters, arguments, and return values

Parameters are the names in a function definition; arguments are the values passed when calling it. `return` sends a result back to the caller.

```python
def add(a, b):
    return a + b

total = add(4, 6)
print(total)  # 10
```

## Default and keyword arguments

```python
def greet(name, message="Welcome"):
    return f"{message}, {name}!"

print(greet("Asha"))
print(greet(name="Ravi", message="Good morning"))
```

If a function has no explicit `return`, it returns `None`.

## Practice: temperature conversion

```python
def celsius_to_fahrenheit(celsius):
    return (celsius * 9 / 5) + 32

print(celsius_to_fahrenheit(20))  # 68.0
```
