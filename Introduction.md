# Installation & Getting Started
## Steps to Install Python:
* Visit the official python website: https://www.python.org/
* Download the executable file based on your Operating System and version specifications.
* Run the executable file and complete the installation process.

## Version:
After installation check the version of python by typing following command: ‘python --version’.

 

## Starting Python:
Open Python IDE or any other text editor of your preferred choice. Let’s understand python code execution with the simplest print statement. Type the following in the IDE: 

`print("Hello World !!!")`

Now save the file with a .py extension and Run it. You will get the following output:

`Hello World !!!`
 

## Installing Packages:

To install packages in Python, we use the pip command. 
e.g. pip install "Package Name"

Following command installs pandas package in Python

`pip install pandas`

We will learn more about the pip command in the chapter dedicated to pip.

# What is Syntax?

In simplest words, Syntax is the arrangement of words and phrases to create well-formed sentences in a language. In the case of a computer language, the syntax is the structural arrangement of comments, variables, numbers, operators, statements, loops, functions, classes, objects, etc. which helps us understand the meaning or semantics of a computer language.

 

For E.g. a ‘comment’ is used to explain the functioning of a block of code. It starts with a ‘#’.

More on comments in the comments chapter.

 

For E.g. a block of code is identified by an ‘indentation’. Have a look at the following code, here print(i) is said to be indented with respect to the link above it. In simple words, indentation is the addition of spaces before the line "print(i)"

```
for i in range(5):
    print(i)
```
# Python Comments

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