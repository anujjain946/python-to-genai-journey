# Inheritance

Inheritance lets a child class reuse or specialize attributes and methods from a parent class. Put the parent class name in parentheses when defining the child.

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        print("The animal makes a sound.")


class Dog(Animal):
    def speak(self):  # override the parent method
        print(f"{self.name} says woof!")


pet = Dog("Coco")
pet.speak()
```

Call the parent implementation with `super()` when extending its setup or behavior:

```python
class GuideDog(Dog):
    def __init__(self, name, owner):
        super().__init__(name)
        self.owner = owner
```

Use inheritance when the child really is a specialized kind of the parent.
