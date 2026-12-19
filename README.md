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
name = input("Enter student name: ")

class Student:
    def __init__(self):
        self.a = name

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome", self.a)

obj = Student()
obj.show()

## Output
<img width="1147" height="112" alt="image" src="https://github.com/user-attachments/assets/1075f91d-da86-4eb7-bb6e-230d40e60344" />

## Result
Thus, the Python program to count the number of lines in the file story.txt that do not start with the letter 'T' using file handling was successfully executed, and the output was verified.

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
class Demo:
    def __init__(self):
        self.status = "Alive"
        print(self.status)

    def __del__(self):
        print("Object is destroyed")

obj = Demo()
del obj

## 🧪 Output
<img width="1142" height="175" alt="image" src="https://github.com/user-attachments/assets/72ca8a5e-fda1-449e-ad79-bd60c89c1bb4" />

## Result
Thus, the Python program to demonstrate the destructor using the __del__() method was successfully executed, and the output was verified by displaying the messages "Alive" and "Object is destroyed".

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
