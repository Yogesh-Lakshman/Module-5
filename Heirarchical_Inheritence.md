# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:
    def __init__(self,Name,Age):
        self.Name=Name
        self.Age=Age
    def getName(self):
        return self.Name
    def getAge(self):
        return self.Age
class Employee(Details):
    def __init__(self, Name, Age,employeeid,dept):
        super().__init__(Name, Age)
        self.employeeid=employeeid
        self.dept=dept
    def getEmployeeDetails(self):
        return(f"Name:{self.getName()} Age:{self.getAge()} ID:{self.employeeid} Department:{self.dept}")
class Patient(Details):
    def __init__(self, Name, Age,PatientID,Disease):
        super().__init__(Name, Age)
        self.PatientID=PatientID
        self.Disease=Disease
    def getPatientDetails(self):
        return(f"Name:{self.getName()} Age:{self.getAge()} ID:{self.PatientID} Disease:{self.Disease}")
emp=Employee("Yogesh",17,1,'CSE')
pat=Patient("Lakshman",17,3,'Corona')
print(emp.getEmployeeDetails())
print(pat.getPatientDetails())    
```
## Sample Output
```
Name:Yogesh Age:17 ID:1 Department:CSE
Name:Lakshman Age:17 ID:3 Disease:Corona
```
