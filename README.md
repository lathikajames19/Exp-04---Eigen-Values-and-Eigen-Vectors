# Exp-04---Eigen-Values-and-Eigen-Vectors
# Name: LATHIKA.K
# Reg no: 212224230140
## Aim:
To write a python program to find the Eigenvalues and Eigen Vectors
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 : Read the given square matrix.
### Step 2: Import the NumPy library and store the matrix in array form.
### Step 3:Using np.linalg.eig(), obtain the eigenvalues and eigenvectors of the given matrix.
### Step 4: Display the eigenvalues and the corresponding eigenvectors.

## Program:
```
import numpy as np

A = np.array([[2, -3, 0],
              [2, -5, 0],
              [0,  0, 3]])
              
values, vectors = np.linalg.eig(A)

print("Eigen values are", values, "and Eigen Vectors are", vectors)
```
## Output:
<img width="1350" height="259" alt="image" src="https://github.com/user-attachments/assets/1058e287-0764-479e-97d7-af95b31e8af8" />

## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
