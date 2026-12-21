# Classes and Objects

A class describes data and behavior that its objects can share. An object is one instance of a class. The `__init__` method sets up each new object, and `self` refers to that object.

```python
class Student:
    def __init__(self, name, grade):
        self.name = name
        self.grade = grade

    def introduce(self):
        print(f"I am {self.name}, grade {self.grade}.")

student = Student("Mina", 8)
student.introduce()
```

`name` and `grade` above are instance attributes. `introduce` is an instance method.

## Practice: bank account

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        if amount > 0:
            self.balance += amount

account = BankAccount("Ravi", 100)
account.deposit(50)
print(account.balance)  # 150
```
