# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```python
import math

rows = int(input("Enter the number of rows: "))

for n in range(rows):
    # Print leading spaces to center each row
    print(" " * (rows - n - 1), end="")

    # Compute and print each value C(n, k) in row n
    for k in range(n + 1):
        val = math.factorial(n) // (math.factorial(k) * math.factorial(n - k))
        print(val, end=" ")

    # Move to the next line after completing a row
    print()
```
## Sample Output
<img width="352" height="173" alt="749462708-2fe6aa82-8304-466a-b72d-a8b1411c22bd" src="https://github.com/user-attachments/assets/98b93b60-51cf-446c-9dd8-e3d1a2abdf56" />

## Result

program has been executed successfully
