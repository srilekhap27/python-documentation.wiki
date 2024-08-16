# Data Types in Python

Data types define the type of value a variable can hold, which impacts how operations can be performed on that value. Python provides several built-in data types to handle different kinds of data.

## Numeric Data Types

Python includes three primary numeric data types:

- **`int`**: Integer values. Examples include `3`, `-8`, `0`.
- **`float`**: Floating-point numbers (decimals). Examples include `7.349`, `-9.0`, `0.0000001`.
- **`complex`**: Complex numbers with real and imaginary parts. Examples include `6 + 2j`.

## Text Data Type

- **`str`**: String data, used to represent text. Examples include `"Hello World!!!"`, `"Python Programming"`.

## Boolean Data Type

- **`bool`**: Represents boolean values, either `True` or `False`.

## Sequenced Data Types

Python supports several sequenced data types:

- **`list`**: An ordered collection of elements enclosed in square brackets. Lists are mutable.
  
  **Example:**
  ```python
  list1 = [8, 2.3, [-4, 5], ["apple", "banana"]]
  print(list1)
  ```
  **Output:**
  ```
  [8, 2.3, [-4, 5], ['apple', 'banana']]
  ```

- **`tuple`**: An ordered collection of elements enclosed in parentheses. Tuples are immutable.

  **Example:**
  ```python
  tuple1 = (("parrot", "sparrow"), ("Lion", "Tiger"))
  print(tuple1)
  ```
  **Output:**
  ```
  (('parrot', 'sparrow'), ('Lion', 'Tiger'))
  ```

- **`range`**: Generates a sequence of numbers, starting from a specified number and incrementing by a given step.

  **Example:**
  ```python
  sequence1 = range(4, 14, 2)
  for i in sequence1:
      print(i)
  ```
  **Output:**
  ```
  4
  6
  8
  10
  12
  ```

## Mapped Data Type

- **`dict`**: A dictionary is an unordered collection of key-value pairs enclosed in curly braces.

  **Example:**
  ```python
  dict1 = {"name": "Sakshi", "age": 20, "canVote": True}
  print(dict1)
  ```
  **Output:**
  ```
  {'name': 'Sakshi', 'age': 20, 'canVote': True}
  ```

## Binary Data Types

Python provides several types for binary data:

- **`bytes`**: Immutable sequence of bytes.

  **Example:**
  ```python
  str1 = "This is a string"
  arr1 = bytes(str1, 'utf-8')
  arr2 = bytes(str1, 'utf-16')
  print(arr1)
  print(arr2)
  print(bytes(4))
  ```
  **Output:**
  ```
  b'This is a string'
  b'\xff\xfeT\x00h\x00i\x00s\x00 \x00i\x00s\x00 \x00a\x00 \x00s\x00t\x00r\x00i\x00n\x00g\x00'
  b'\x00\x00\x00\x00'
  ```

- **`bytearray`**: Mutable sequence of bytes.

  **Example:**
  ```python
  str1 = "This is a string"
  arr1 = bytearray(str1, 'utf-8')
  arr2 = bytearray(str1, 'utf-16')
  print(arr1)
  print(arr2)
  print(bytearray(4))
  ```
  **Output:**
  ```
  bytearray(b'This is a string')
  bytearray(b'\xff\xfeT\x00h\x00i\x00s\x00 \x00i\x00s\x00 \x00a\x00 \x00s\x00t\x00r\x00i\x00n\x00g\x00')
  bytearray(b'\x00\x00\x00\x00')
  ```

- **`memoryview`**: Provides a view of another object's memory.

  **Example:**
  ```python
  str1 = bytes("home", "utf-8")
  memoryviewstr = memoryview(str1)
  print(list(memoryviewstr[0:]))
  ```
  **Output:**
  ```
  [104, 111, 109, 101]
  ```

## Set Data Type

- **`set`**: An unordered collection of unique elements enclosed in curly braces.

  **Example:**
  ```python
  set1 = {4, -5, 8, 3, 2.9}
  print(set1)
  ```
  **Output:**
  ```
  {2.9, 3, 4, 8, -5}
  ```

## None Type

- **`None`**: Represents the absence of a value or a null value. It is not the same as zero, an empty string, or `False`.

  **Example:**
  ```python
  state = None
  print(type(state))
  ```
  **Output:**
  ```
  <class 'NoneType'>
  ```

## Python Numbers

Python includes several numeric types:

- **`int`**: Integer values.

  **Example:**
  ```python
  int1 = -2345698
  int2 = 0
  int3 = 100548
  print(type(int1))
  print(type(int2))
  print(type(int3))
  ```
  **Output:**
  ```
  <class 'int'>
  <class 'int'>
  <class 'int'>
  ```

- **`float`**: Floating-point numbers.

  **Example:**
  ```python
  flt1 = -8.35245
  flt2 = 0.000001
  flt3 = 2.6E44
  flt4 = -6.022e23
  print(type(flt1))
  print(type(flt2))
  print(type(flt3))
  print(type(flt4))
  ```
  **Output:**
  ```
  <class 'float'>
  <class 'float'>
  <class 'float'>
  <class 'float'>
  ```

- **`complex`**: Complex numbers.

  **Example:**
  ```python
  cmplx1 = 2 + 4j
  cmplx2 = -(3 + 7j)
  cmplx3 = -4.1j
  cmplx4 = 6j
  print(type(cmplx1))
  print(type(cmplx2))
  print(type(cmplx3))
  print(type(cmplx4))
  ```
  **Output:**
  ```
  <class 'complex'>
  <class 'complex'>
  <class 'complex'>
  <class 'complex'>
  ```

## Data Conversion

Converting data from one type to another is known as type conversion. 

- **Integer to Float**: Use `float()`.
- **Integer to Complex**: Use `complex()`.
  
  **Example:**
  ```python
  num1 = -25
  num2 = float(num1)
  num3 = complex(num1)
  print(num2)
  print(num3)
  ```
  **Output:**
  ```
  -25.0
  (-25+0j)
  ```

- **Float to Integer**: Use `int()`. Note that `int()` rounds towards zero.
- **Float to Complex**: Use `complex()`.
  
  **Example:**
  ```python
  num1 = 8.4
  num2 = int(num1)
  num3 = complex(num1)
  print(num2)
  print(num3)
  ```
  **Output:**
  ```
  8
  (8.4+0j)
  ```

**Note:** Complex numbers cannot be directly converted to `int` or `float`.

## Type Casting

Type casting is specifying a type for a variable.

**Example:**
```python
str1 = "7"
str2 = "3.142"
str3 = "13"
num1 = 29
num2 = 6.67

print(int(str1))
print(float(str2))
print(float(str3))
print(str(num1))
print(str(num2))
```
**Output:**
```
7
3.142
13.0
29
6.67
```
# Python Operators

Python provides various operators for performing different operations. This document outlines the types of operators available in Python and their usage.

## Arithmetic Operators

Arithmetic operators are used for mathematical operations.

| Name           | Operator | Example |
|----------------|----------|---------|
| Addition        | `+`      | `a + b` |
| Subtraction     | `-`      | `a - b` |
| Multiplication  | `*`      | `a * b` |
| Division        | `/`      | `a / b` |
| Exponential     | `**`     | `a ** b`|
| Modulus         | `%`      | `a % b` |
| Floor Division  | `//`     | `a // b`|

## Assignment Operators

Assignment operators are used to assign values to variables.

| Name           | Evaluated As                | Example          |
|----------------|------------------------------|------------------|
| Assignment     | `=`                          | `a = b`          |
| Addition       | `a += b` or `a = a + b`       | `a += b`         |
| Subtraction    | `a -= b` or `a = a - b`       | `a -= b`         |
| Multiplication | `a *= b` or `a = a * b`       | `a *= b`         |
| Exponential    | `a **= b` or `a = a ** b`     | `a **= b`        |
| Division       | `a /= b` or `a = a / b`       | `a /= b`         |
| Floor Division | `a //= b` or `a = a // b`     | `a //= b`        |
| Modulus        | `a %= b` or `a = a % b`       | `a %= b`         |
| Bitwise AND    | `a &= b` or `a = a & b`       | `a &= b`         |
| Bitwise OR     | `a |= b` or `a = a | b`       | `a |= b`         |
| Bitwise XOR    | `a ^= b` or `a = a ^ b`       | `a ^= b`         |
| Bitwise Right Shift | `a >>= b` or `a = a >> b` | `a >>= b`       |
| Bitwise Left Shift  | `a <<= b` or `a = a << b` | `a <<= b`       |

## Bitwise Operators

Bitwise operators are used for binary operations.

| Name              | Operator | Example |
|-------------------|----------|---------|
| Bitwise AND       | `&`      | `a & b` |
| Bitwise OR        | `|`      | `a | b` |
| Bitwise NOT       | `~`      | `~a`   |
| Bitwise XOR       | `^`      | `a ^ b` |
| Bitwise Right Shift| `>>`    | `a >> b`|
| Bitwise Left Shift | `<<`    | `a << b`|

## Comparison Operators

Comparison operators are used to compare values.

| Name                 | Operator | Example  |
|----------------------|----------|----------|
| Equal                | `==`     | `a == b` |
| Not Equal            | `!=`     | `a != b` |
| Less Than            | `<`      | `a < b`  |
| Greater Than         | `>`      | `a > b`  |
| Less Than or Equal to| `<=`     | `a <= b` |
| Greater Than or Equal to | `>=` | `a >= b` |

## Identity Operators

Identity operators are used to compare the memory locations of two objects.

| Name      | Example         | Evaluated As                             |
|-----------|-----------------|-----------------------------------------|
| `is`      | `a is b`        | Returns True if `a` and `b` are the same object |
| `is not`  | `a is not b`    | Returns True if `a` and `b` are not the same object |

## Logical Operators

Logical operators are used to perform logical operations.

| Name  | Operator | Example            |
|-------|----------|--------------------|
| AND   | `and`    | `a == 2 and b == 3`|
| OR    | `or`     | `a == 2 or b == 3` |
| NOT   | `not`    | `not(a == 2 or b == 3)`|

## Membership Operators

Membership operators are used to test if a value is a member of a sequence or collection.

| Name     | Example       | Evaluated As                                 |
|----------|---------------|----------------------------------------------|
| `in`     | `a in b`      | Returns True if `a` is present in the sequence or collection `b` |
| `not in` | `a not in b`  | Returns True if `a` is not present in the sequence or collection `b` |

## Operator Precedence

Operator precedence determines the order in which operators are evaluated in expressions.

| Precedence Level | Operator                                    |
|------------------|---------------------------------------------|
| 1                | Parenthesis `()`                            |
| 2                | Exponential `**`                            |
| 3                | Complement `~`, Unary plus `+`, Unary minus `-`|
| 4                | Multiplication `*`, Division `/`, Modulus `%`, Floor Division `//` |
| 5                | Addition `+`, Subtraction `-`               |
| 6                | Left Shift `<<`, Right Shift `>>`           |
| 7                | Bitwise AND `&`                             |
| 8                | Bitwise XOR `^`, Bitwise OR `|`             |
| 9                | Comparison operators `<`, `>`, `<=`, `>=`  |
| 10               | Equality operators `==`, `!=`               |
| 11               | Assignment operators `=`, `%=`, `/=`, `//=`, `-=`, `+=`, `*=`, `**=`|
| 12               | Identity operators `is`, `is not`           |
| 13               | Membership operators `in`, `not in`         |
| 14               | Logical operators `and`, `or`, `not`        |

## Python Booleans

In Python, a Boolean value can be either `True` or `False`.

### Why are Booleans Needed?

Booleans are essential for conditional statements, which help in decision-making within a program. For instance, consider the following if-else statement:

```python
x = 13
if x > 13:
    print("X is a prime number.")
else:
    print("X is not a prime number.")
```

Here, the expression `x > 13` evaluates to either `True` or `False`. Booleans help determine which branch of the code to execute based on this evaluation.

### Evaluating Boolean Values

The `bool()` function is used to evaluate values and return `True` or `False`. Below are examples of how `bool()` behaves with different data types:

#### None

```python
print("None:", bool(None))
```
**Output:**

```
None: False
```

#### Numbers

```python
print("Zero:", bool(0))
print("Integer:", bool(23))
print("Float:", bool(3.142))
print("Complex:", bool(5 + 2j))
```
**Output:**

```
Zero: False
Integer: True
Float: True
Complex: True
```

#### Strings

```python
print("Any string:", bool("Nilesh"))   
print("A string containing number:", bool("8.5"))      
print("Empty string:", bool(""))
```
**Output:**

```
Any string: True
A string containing number: True
Empty string: False
```

#### Lists

```python
print("Empty List:", bool([]))
print("List:", bool([1, 2, 5, 2, 1, 3]))
```
**Output:**

```
Empty List: False
List: True
```

#### Tuples

```python
print("Empty Tuple:", bool(()))
print("Tuple:", bool(("Horse", "Rhino", "Tiger")))
```
**Output:**

```
Empty Tuple: False
Tuple: True
```

#### Sets and Dictionaries

```python
print("Empty Dictionary:", bool({}))
print("Empty Set:", bool(set()))
print("Dictionary:", bool({"name": "Lakshmi", "age": 24, "job": "unemployed"}))
```
**Output:**

```
Empty Dictionary: False
Empty Set: False
Dictionary: True
```

For sets, remember that `bool(set())` also returns `False` for empty sets.

