# pyeasycalc Wiki

Welcome to the **pyeasycalc** Wiki!  
This library provides easy, readable math utility functions in Python.

---

## Overview

**pyeasycalc** is a lightweight Python package with functions for:

- Prime checking  
- Even/Odd detection  
- Palindrome detection for strings and integers  
- Temperature conversions (Celsius, Fahrenheit, Kelvin)  
- List operations: sum, average, median, min, max, range  
- Basic math operations: factorial, power, square, cube, sqrt  
- Number theory: gcd, lcm  
- Percentage and angle conversions (degrees↔radians)  

All functions are designed to be simple, easy to read, and require no dependencies except Python's built-in `math` module.

---

## Installation

Install via pip:

```bash
pip install pyeasycalc
Requires Python 3.6 or newer.
```
Usage Examples
Import the library and call functions like:

python
Copy
Edit

```python
import pyeasycalc
print(pyeasycalc.is_prime(19))         # True
print(pyeasycalc.is_even(10))          # True
print(pyeasycalc.is_str_palindrome("madam"))  # True
print(pyeasycalc.f_to_c(100))          # 37.77777777777778
print(pyeasycalc.avg_list([1, 2, 3, 4])) # 2.5
print(pyeasycalc.fact(6))               # 720
```
Function Reference
Number Tests
is_prime(n: int) -> bool
Checks if n is prime.

is_even(n: int) -> bool
Returns True if n is even.

is_odd(n: int) -> bool
Returns True if n is odd.

is_str_palindrome(s: str) -> bool
Checks if string s reads the same backward (case-sensitive).

is_int_palindrome(n: int) -> bool
Checks if integer n reads the same backward.

Temperature Conversion
f_to_c(f: float) -> float
Fahrenheit to Celsius.

c_to_f(c: float) -> float
Celsius to Fahrenheit.

c_to_k(c: float) -> float
Celsius to Kelvin.

k_to_c(k: float) -> float
Kelvin to Celsius.

f_to_k(f: float) -> float
Fahrenheit to Kelvin.

k_to_f(k: float) -> float
Kelvin to Fahrenheit.

List Operations
sum_list(lst: list) -> number
Sum of elements in lst.

avg_list(lst: list) -> float
Average of elements; returns 0 if list empty.

min_list(lst: list)
Minimum element; returns None if empty.

max_list(lst: list)
Maximum element; returns None if empty.

med_list(lst: list)
Median value; returns None if empty.

rng_list(lst: list)
Range (max-min); returns None if empty.

Math Utilities
fact(n: int) -> int
Factorial of n.

sqr(n: number) -> number
Square of n.

sqrt_num(n: number) -> float
Square root of n.

cube(n: number) -> number
Cube of n.

pow_num(base: number, exp: number) -> number
Base raised to the power exp.

abs_num(n: number) -> number
Absolute value.

gcd_num(a: int, b: int) -> int
Greatest common divisor.

lcm_num(a: int, b: int) -> int
Least common multiple.

Other Utilities
pct(part: number, whole: number) -> float
Percentage calculation (part / whole) * 100, returns 0 if whole is zero.

deg_to_rad(deg: float) -> float
Degrees to radians.

rad_to_deg(rad: float) -> float
Radians to degrees.

Contributing
Contributions are welcome! Feel free to:

Open issues for bugs or feature requests

Submit pull requests for improvements or new functions

Suggest ideas in Discussions

Please follow PEP8 style and write clear docstrings.

License
This project is licensed under the MIT License — see LICENSE for details.

Contact
Created by aadidev11.
Find me on GitHub: aadidev11
