# Python Syntax Speed-Run for Java Developers

An introductory reference guide demonstrating how core Java programming concepts translate into clean, idiomatic Python syntax. This section focuses on variables, dynamic typing, string formatting, and type evaluation.

---

## Code Overview

The script initializes basic data types without explicit type declarations, utilizes modern Python f-strings for string formatting/inline expressions, and demonstrates built-in mechanisms for type checking.

```python
name = "Mehedi Hasan"
age = 28
salary = 50000.5
is_active = True

# 1. Clean String Formatting (Replaces String.format() or concatenation)
message = f"Hello {name}, you are {age} years old"
print(message)

# 2. Inline Expressions inside f-strings
print(f"Next year you'll be {age + 1}")       
print(f"Salary doubled: {salary * 2:.2f}")    

# 3. Type Checking & Reflection
print(type(age))              # Output: <class 'int'>
print(type(name))             # Output: <class 'str'>
print(isinstance(age, int))   # Output: True
Java vs. Python Key Takeaways
1. Dynamic Typing
Java: Requires explicit type definitions (String name = "Mehedi Hasan";, int age = 28;).

Python: Types are inferred dynamically at runtime. No type keywords are needed during assignment.

2. f-Strings (Formatted String Literals)
Syntax: Prefixed with an f (e.g., f"...").

Inline Math: You can compute expressions directly inside the curly braces {age + 1}.

Float Formatting: {salary * 2:.2f} restricts the float output to exactly 2 decimal places (similar to %.2f in Java's System.out.printf).

3. Reflection and Instance Verification
type(obj) exposes the class type of the object (akin to obj.getClass() in Java).

isinstance(obj, type) evaluates inheritance and type matching, serving as the direct equivalent to Java's instanceof operator.

Expected Output
Plaintext
Hello Mehedi Hasan, you are 28 years old
Next year you'll be 29
Salary doubled: 100001.00
<class 'int'>
<class 'str'>
True
