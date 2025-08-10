# Basic Calculator (Python)

## 📌 Overview

This is a simple Python program that performs **basic arithmetic operations**: addition, subtraction, multiplication, and division.
The program asks the user to select an operation, enter two numbers, and then displays the result.

---

## ⚙ Features

* **Addition** – Adds two numbers.
* **Subtraction** – Subtracts the second number from the first.
* **Multiplication** – Multiplies two numbers.
* **Division** – Divides the first number by the second, with a check to prevent division by zero.

---

## 🖥 Code Structure

* **Function Definitions**

  * `add(a, b)`: Returns the sum of `a` and `b`.
  * `subtract(a, b)`: Returns the difference of `a` and `b`.
  * `multiply(a, b)`: Returns the product of `a` and `b`.
  * `divide(a, b)`: Returns the quotient of `a` and `b`.
* **User Interface**

  * Prints menu options.
  * Takes user input for operation choice and numbers.
* **Logic & Output**

  * Uses `if/elif` statements to run the selected operation.
  * Handles **division by zero** safely.

---

## ▶ How to Run

1. Make sure you have **Python 3** installed on your system.
2. Save the code in a file, for example:

   ```bash
   calculator.py
   ```
3. Open a terminal or command prompt and run:

   ```bash
   python calculator.py
   ```
4. Follow the on-screen instructions.

---

## 📝 Example Run

```
Basic Calculator
1. Add
2. Subtract
3. Multiply
4. Divide
Select operation (1/2/3/4): 3
Enter first number: 4
Enter second number: 5
Result: 20.0
```

---

## 🚀 Future Improvements

* Allow multiple calculations without restarting the program.
* Add exponentiation, square root, and modulus operations.
* Create a graphical user interface (GUI) using Tkinter or PyQt.

---
