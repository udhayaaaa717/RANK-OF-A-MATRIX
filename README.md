
# RANK-OF-A-MATRIX

## Aim:
To write a Python program to find the rank of a matrix.

## Equipment Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm:

**Step 1:** Import the NumPy library.

**Step 2:** Define the matrix using `np.array()`.

**Step 3:** Using `np.linalg.matrix_rank()`, find the rank of the given matrix.

**Step 4:** Print the computed rank.

## Program:

```python
# Program to find the rank of a matrix.
# Developed by: UDHAYA DHARSHINI T
# Register Number: 212225230288

import numpy as np

A = np.array([[3, 2, 5],
              [1, 1, 2],
              [3, 3, 6]])

rank = np.linalg.matrix_rank(A)

print(rank)
```


## Output:
<img width="1567" height="1038" alt="Screenshot 2026-02-05 084709" src="https://github.com/user-attachments/assets/bb67e630-2a08-4d56-b71e-d3608825e3e5" />

## Result:
Thus the rank for the given matrix is successfully solved by  using a python program.

