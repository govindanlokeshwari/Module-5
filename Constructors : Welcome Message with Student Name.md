# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program

Add code here
class Student:

  def __init__(self):
    self.a = input("Enter student name: ")

  def show(self):
    print("This is non-parameterized constructor")
    print(f"Welcome, {self.a}!")


obj = Student()
obj.show()
## Output
<img width="362" height="112" alt="image" src="https://github.com/user-attachments/assets/e68084df-cd57-4dde-a706-7e5ab2ba60e4" />

## Result
A Python class Student was created with a default constructor (__init__) that reads the student's name from user input into self.a, and a show method that prints "This is non-parameterized constructor" along with a welcome message using self.a.
