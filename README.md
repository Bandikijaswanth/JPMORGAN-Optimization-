# JPMORGAN-Optimization-
AIM

To find the value of 
𝑥
x that minimizes the energy function using calculus-based optimization.

PROCEDURE
Define the energy function 
𝐸
(
𝑥
)
=
𝑥
2
−
6
𝑥
+
10
E(x)=x
2
−6x+10
Compute the derivative of the function
Set the derivative equal to zero
Solve for 
𝑥
x
Verify that it gives a minimum
Display the result
CODE
import sympy as sp

# Define variable
x = sp.symbols('x')

# Define function
E = x**2 - 6*x + 10

# Compute derivative
dE_dx = sp.diff(E, x)

# Solve for critical point
critical_point = sp.solve(dE_dx, x)

# Output
print("Minimum Energy at x =", critical_point[0])
OUTPUT

Minimum Energy at x = 3

RESULT

The energy function attains its minimum value at x = 3, which represents the optimal operating point for minimum energy consumption.

Mathematical Representation

𝐸
(
𝑥
)
=
𝑥
2
−
6
𝑥
+
10
E(x)=x
2
−6x+10
