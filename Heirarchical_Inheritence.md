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
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        print("Name:", self.name)

    def getAge(self):
        print("Age:", self.age)


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        self.getName()
        self.getAge()
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        self.getName()
        self.getAge()
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


e = Employee("Arun", 25, 101, "CSE")
p = Patient("Kumar", 30, 201, "Fever")

print("Employee Details")
e.getEmployeeDetails()

print("\nPatient Details")
p.getPatientDetails()
## Sample Output
<img width="1140" height="326" alt="image" src="https://github.com/user-attachments/assets/7676f5a7-92e9-4b52-baa0-4d3d7966796d" />

## **Result**

Thus, the Python program to demonstrate **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient` was successfully executed, and the employee and patient details were displayed successfully.
