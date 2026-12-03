# EIGENVALUES-AND-EIGENVECTORS
## Aim:
To write a python program to find the Eigenvalues and Eigen Vectors
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 : Import the numpy module to use the built-in functions for calculation.
### Step 2: Prepare the lists from each equations and assign in np.array()
### Step 3: Using the np.linalg.eig(), we get two results (first is eigenvalue and second is eigenvector) of the given matrix.
### Step 4: End the program

## Program:
#Program to find the eigen values and eigen vectors.
#Developed by: 
#RegisterNumber:
import os
os.environ["OPENBLAS_NUM_THREADS"] = "1"
os.environ["OMP_NUM_THREADS"] = "1"
os.environ["MKL_NUM_THREADS"] = "1"

import numpy as np

# Program to find eigenvalues and eigenvectors of a matrix.
# Developed by:
# RegisterNumber:

A = np.array([[4, 2], [2, 4]], dtype=float)

eigenvalues, eigenvectors = np.linalg.eig(A)

print(f"Eigen values are {eigenvalues} and Eigen Vectors are {eigenvectors}")

## Output:<img width="1917" height="1078" alt="Screenshot 2026-12-03 104449" src="https://github.com/user-attachments/assets/a5716379-1741-4499-a6b0-680032c60691" />

## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
