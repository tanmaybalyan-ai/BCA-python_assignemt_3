# BCA-python_assignemt_3
(a) Difference Between Method Overriding and Method Overloading (with examples)
Method Overriding

Definition: When a child (derived) class provides its own implementation of a method that already exists in the parent class with the same name and same parameters.

Purpose: To modify or extend the behavior of the inherited method.

Occurs in: Inheritance
#Method overiding example
class Parent:
    def show(self):
        print("This is parent class")

class Child(Parent):
    def show(self):
        print("This is child class (overridden method)")

obj = Child()
obj.show()    
Method Overloading

Definition: When multiple methods have the same name but different parameters.

Python Note: Python does not support true method overloading.
The latest method defined overrides earlier ones.
Overloading is achieved using default arguments or variable arguments
#Method overload example
class Demo:
    def add(self, a, b=0, c=0):
        return a + b + c

obj = Demo()
print(obj.add(5))        # 5
print(obj.add(5, 10))    # 15
print(obj.add(5, 10, 20))
(b) Role and Types of Constructors in Python (with example)
Role of Constructors

A constructor in Python is a special method used to initialize objects when they are created.
It sets initial values for object attributes.

Constructor in Python

Python uses the method:

__init__( ) → Instance Constructor

Called automatically when an object is created.

Initializes instance variables.

Types of Constructors in Python
1. Default Constructor

Does not accept parameters (except self).

Used when no initialization is required.

Example:

class Demo:
    def __init__(self):
        print("This is a default constructor")

obj = Demo()

2. Parameterized Constructor

Accepts parameters to initialize object attributes.

Example:

class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def display(self):
        print("Name:", self.name)
        print("Marks:", self.marks)

s1 = Student("Tanmay", 90)
s1.display()
