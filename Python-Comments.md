
In Python, comments are used to include explanatory notes or temporarily disable parts of the code without affecting execution. Comments can be single-line or multi-line.

#### Single-Line Comments

To write a single-line comment, start the line with a `#`. Everything following the `#` on that line is considered a comment and will not be executed.

**Example 1:**

```python
# This is a single-line comment
print("This is a print statement.")
```

**Output:**

```
This is a print statement.
```

**Example 2:**

```python
print("Hello World !!!")  # Printing Hello World
```

**Output:**

```
Hello World !!!
```

**Example 3:**

```python
print("Python Program")
# print("Python Program")
```

**Output:**

```
Python Program
```

#### Multi-Line Comments

Multi-line comments can be created by using `#` at the beginning of each line or by using multi-line strings (triple quotes).

**Example 1: Using `#` for each line:**

```python
# This block of code executes if the specified condition is true.
# If the condition is false, another block of code will be executed.
p = 7
if (p > 5):
    print("p is greater than 5.")
else:
    print("p is not greater than 5.")
```

**Output:**

```
p is greater than 5.
```

**Example 2: Using multi-line string:**

```python
"""
This is an if-else statement.
It executes a block of code if the specified condition is true.
If the condition is false, it executes another block of code.
"""
p = 7
if (p > 5):
    print("p is greater than 5.")
else:
    print("p is not greater than 5.")
```

**Output:**

```
p is greater than 5.
```