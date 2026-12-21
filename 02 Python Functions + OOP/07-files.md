# Working with Files

Use `open()` to access a file. The `with` statement closes it automatically when the block ends. A path is relative to the program's current working directory unless you provide an absolute path.

## Write a text file

Mode `"w"` creates a file or replaces its contents.

```python
with open("notes.txt", "w", encoding="utf-8") as file:
    file.write("Python file practice\n")
```

## Read a text file

```python
with open("notes.txt", "r", encoding="utf-8") as file:
    contents = file.read()

print(contents)
```

Mode `"a"` appends to an existing file. Use `"r"` to read. Choose the mode carefully because `"w"` replaces existing contents.

## Read line by line

```python
with open("notes.txt", "r", encoding="utf-8") as file:
    for line in file:
        print(line.strip())
```
