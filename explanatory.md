# Beginner Explanatory Guide: DEMO-001: Fix the Calculator Utility

> **Task Type**: Product Task  
> **Domain/Focus**: Python Fundamentals

---

## 1. The Goal (In-Depth Beginner Explanation)

### The Core Problem
The task at hand involves fixing two critical bugs in a calculator utility that is used by various services within a software application. The first bug is found in the `subtract` method, where the order of the operands is incorrect. Instead of subtracting the second number from the first (as is standard in arithmetic), the current implementation subtracts the first number from the second. This results in incorrect outputs, such as `subtract(10, 3)` returning `-7` instead of the expected `7`. This bug can lead to significant confusion and errors in calculations, especially in applications that rely on accurate arithmetic operations.

The second bug is in the `divide` method, which currently does not handle division by zero properly. When the second operand is zero, Python raises a `ZeroDivisionError`, which can crash the application if not handled correctly. Instead, the application should raise a more user-friendly `ValueError` to inform users that division by zero is not allowed. Fixing these bugs is crucial for ensuring that the calculator utility functions correctly, providing reliable results to users and preventing application crashes.

### Jargon Buster (Key Terms Explained)
* **Operand**: An operand is a value or variable that an operator acts upon in an expression. For example, in the expression `5 - 3`, both `5` and `3` are operands, and `-` is the operator. Understanding operands is essential for performing arithmetic operations correctly.

* **Exception Handling**: This is a programming construct that allows developers to manage errors gracefully. Instead of crashing the program when an error occurs, exception handling lets you define how to respond to specific errors. For instance, in our case, we want to catch a division by zero error and raise a `ValueError` instead.

* **Method**: A method is a function that is associated with an object in object-oriented programming. In our calculator, methods like `add`, `subtract`, and `divide` are defined within the `Calculator` class and operate on the data contained within that class.

* **Return Value**: This is the value that a function or method sends back to the caller after execution. For example, when you call `calc.add(2, 3)`, the return value is `5`, which is the result of adding `2` and `3`.

### Expected Outcome
After implementing the necessary fixes, the calculator utility should behave as follows:

- **Before Fix**:
  - Calling `subtract(10, 3)` returns `-7`.
  - Calling `divide(10, 0` results in a crash due to `ZeroDivisionError`.

- **After Fix**:
  - Calling `subtract(10, 3)` correctly returns `7`.
  - Calling `divide(10, 0` raises a `ValueError` with a message indicating that division by zero is not allowed.

---

## 2. Related Coding Concepts & Syntax (50% Theory, 50% Practice)

### Concept 1: Exception Handling
#### 📘 Theoretical Overview (50%)
* **Why it exists**: Exception handling is crucial in programming because it allows developers to anticipate and manage errors that may occur during the execution of a program. Without exception handling, an error could cause the entire application to crash, leading to a poor user experience and potential data loss. By using exception handling, developers can provide users with informative error messages and maintain control over the program's flow.

* **Key Mechanisms**: In Python, exceptions are raised when an error occurs. The program stops executing the current block of code and looks for a way to handle the error. This is done using `try` and `except` blocks. The code that might cause an error is placed inside the `try` block, and the code to handle the error is placed in the `except` block. If an error occurs, the program jumps to the `except` block, allowing for graceful error handling.

#### 💻 Syntax & Practical Examples (50%)
* **Language Syntax**:
  ```python
  try:
      # Code that may raise an exception
      result = a / b
  except ZeroDivisionError:
      # Code to handle the exception
      raise ValueError("Cannot divide by zero")
  ```

* **Real-World Application**:
  ```python
  def divide(a: float, b: float) -> float:
      try:
          result = a / b
      except ZeroDivisionError:
          raise ValueError("Cannot divide by zero")
      return result

  # Example usage
  print(divide(10, 2))  # Outputs: 5.0
  print(divide(10, 0))  # Raises ValueError: Cannot divide by zero
  ```

---

## 3. Step-by-Step Logic & Walkthrough

1. **Step 1: Locate and Analyze the Target File**
   * Navigate to the `src/` directory and open the `calculator.py` file. This file contains the `Calculator` class where the bugs are located.
   * Focus on the `subtract` and `divide` methods. The lines of code to inspect are:
     - Line for `subtract`: `result = b - a`
     - Line for `divide`: `result = a / b`

2. **Step 2: Input Verification & Validation**
   * For the `subtract` method, ensure that the inputs are in the correct order. The first input should be subtracted from the second.
   * For the `divide` method, check if the second input (denominator) is zero before performing the division.

3. **Step 3: Core Implementation / Modification**
   * Modify the `subtract` method to correctly subtract `b` from `a`:
     ```python
     result = a - b  # Corrected order
     ```
   * Modify the `divide` method to handle division by zero:
     ```python
     if b == 0:
         raise ValueError("Cannot divide by zero")  # Add this check
     ```

4. **Step 4: Output Verification & Testing**
   * After making the changes, run the tests to verify that the logic is correct. Use the command:
     ```bash
     python -m pytest tests/ -v
     ```
   * Ensure that all existing tests pass and that you add at least one new test to check the fixed functionality.

---

## 4. Detailed Walkthrough of Test Cases

### Test Case 1: Standard / Success Case
* **Description**: This test checks the correct functionality of the `subtract` method.
* **Inputs**:
  ```json
  {
    "a": 10,
    "b": 3
  }
  ```
* **Step-by-Step Execution Trace**:
  1. The `subtract` method is called with inputs `10` and `3`.
  2. The method calculates `10 - 3`, which evaluates to `7`.
  3. The result `7` is returned.
* **Expected Output**: `7`

### Test Case 2: Edge Case / Validation Fail
* **Description**: This test checks the behavior of the `divide` method when attempting to divide by zero.
* **Inputs**:
  ```json
  {
    "a": 10,
    "b": 0
  }
  ```
* **Step-by-Step Execution Trace**:
  1. The `divide` method is called with inputs `10` and `0`.
  2. The method checks if `b` is `0`, which it is.
  3. A `ValueError` is raised with the message "Cannot divide by zero".
* **Expected Output**: Raises `ValueError: Cannot divide by zero`