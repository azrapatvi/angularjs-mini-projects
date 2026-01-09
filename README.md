# AngularJS Mini Projects

This repository contains small AngularJS projects created for learning and practice.
Each project focuses on understanding one or more core AngularJS concepts such as
ng-model, ng-repeat, ng-click, form validation, and controller logic.

These projects are beginner-friendly and help in building a strong foundation
in AngularJS (1.x).

---

## Technologies Used
- HTML5
- CSS3
- AngularJS 1.8
- Bootstrap (used in List App UI)

---

## Projects Overview

### 1. Items List Application (listapp.html)

This project allows users to add and delete items from a list.

#### Concepts Used:
- `ng-app` to initialize the AngularJS application
- `ng-controller` to control the view logic
- `ng-model` to bind input data
- `ng-repeat` to display items dynamically
- `$scope` for storing and managing list data
- `$index` to identify which item to delete

#### How it Works:
- User enters an item name in the input field
- Clicking "Add Item" pushes the value into an array
- The list updates automatically using `ng-repeat`
- Clicking the delete button removes the selected item

---

### 2. Basic Calculator (calculator.html)

A simple calculator that performs basic arithmetic operations.

#### Concepts Used:
- `ng-model` for two-way data binding
- `ng-click` for handling button events
- Controller functions for calculations
- Expression binding (`{{ }}`) to display results

#### How it Works:
- User enters two numbers
- Clicking any operation button calls the respective function
- The result is calculated in the controller and displayed instantly

---

### 3. Login Form with Validation (login.html)

A login form that demonstrates AngularJS form validation.

#### Concepts Used:
- AngularJS forms (`name="loginform"`)
- `$touched`, `$invalid`, `$valid`
- `required` and `ng-minlength`
- `ng-disabled` to disable button when form is invalid

#### How it Works:
- Username and password fields are validated
- Error messages appear only after the field is touched
- Login button stays disabled until inputs are valid

---

### 4. Form Validation Example (form_validation.html)

A complete form validation example with multiple input fields.

#### Concepts Used:
- Form validation using AngularJS
- `$touched` and `$invalid`
- `ng-pattern` for mobile number validation
- Built-in email validation
- `$setUntouched()` to reset form state

#### How it Works:
- Each field shows an error message when invalid and touched
- Mobile number must be exactly 10 digits
- Submit button activates only when the entire form is valid
- After submission, the form resets

---

### 5. CRUD Application (crud.html)

A simple CRUD (Create, Read, Update, Delete) application.

#### Concepts Used:
- `ng-repeat` for displaying data in table format
- `$scope` array to store items
- Add, Edit, Delete operations
- `$index` for identifying items
- Browser dialogs (`alert`, `confirm`, `prompt`)

#### How it Works:
- User adds an item using the input field
- Items are displayed in a table
- Edit button updates a specific item
- Delete button removes the selected item after confirmation

---

## Purpose of This Repository

The main goal of this repository is to:
- Practice AngularJS fundamentals
- Understand data binding and directives
- Learn form validation concepts
- Build confidence with small working projects

These projects are part of my learning journey in frontend development.

---

## Author
**Azra Patvi**

