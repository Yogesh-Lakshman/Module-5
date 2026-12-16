# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
```
class Calculation1:
    def __init__(self,a,b):
        self.a=a
        self.b=b
    def summation(self):
        return self.a+self.b
class Calculation2:
    def __init__(self,a,b):
        self.a=a
        self.b=b
    def subtraction(self):
        return self.a-self.b
class Derived(Calculation1,Calculation2):
    def __init__(self, a, b):
        super().__init__(a, b)
    def division(self,a,b):
        self.a=a
        self.b=b
        if b==0:
            return "Cannot divide by zero"
        else:
            return a/b
n1=float(input("enter first number:"))
n2=float(input("enter second number:"))
obj=Derived(n1,n2)
print(f"summation: {obj.summation()}")
print(f"Subtraction: {obj.subtraction()}")
print(f"Division: {obj.division(n1,n2)}")

        
        
```
## Output Example
```
enter first number:12
enter second number:3
summation: 15.0
Subtraction: 9.0
Division: 4.0
```
