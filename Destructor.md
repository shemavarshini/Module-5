# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program
```
class Demo:
    def __init__(self):
        self.status = "Alive"
        print(self.status)

    def __del__(self):
        print("Object is destroyed")

obj = Demo()
del obj
```
## 🧪 Output
<img width="324" height="143" alt="{70598DE0-58CC-4480-8DAF-F34A534310C1}" src="https://github.com/user-attachments/assets/0e833528-775f-4f70-96a8-265efcfd7dca" />

## Result
The Python program to implement a destructor using the `__del__` method and destroy an object using the `del` keyword was executed successfully and the output was verified.
