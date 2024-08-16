## Python Strings

### What are Strings?

In Python, a string is any sequence of characters enclosed in single (`'`) or double (`"`) quotation marks. Strings are used to represent textual data and can include any Unicode characters.

**Example:**

```python
name = "Samuel"
print("Hello, " + name)
```

**Output:**

```
Hello, Samuel
```

*Note:* It does not matter whether you use single or double quotes to enclose your strings; the output remains the same.

### Including Quotation Marks in Strings

If you need to include quotation marks within a string, you can use one of the following methods:

**Wrong way ❌**

```python
print("He said, "I want to eat an apple".")
```

**Output:**

```
SyntaxError: invalid syntax
```

**Right way ✔️**

```python
print('He said, "I want to eat an apple".')
# OR
print("He said, \"I want to eat an apple\".")
```

**Output:**

```
He said, "I want to eat an apple".
He said, "I want to eat an apple".
```

### Writing Multiline Strings

To include multiline text within your program, you can use triple quotes—either `'''` or `"""`. This is useful for including notes, instructions, or comments in the output of your program.

**Example:**

```python
recipe = """
1. Heat the pan and add oil
2. Crack the egg
3. Add salt to the egg and mix well
4. Pour the mixture into the pan
5. Fry on medium heat
"""
print(recipe)

note = '''
This is a multiline string
It is used to display multiline messages in the program
'''
print(note)
```

**Output:**

```
1. Heat the pan and add oil
2. Crack the egg
3. Add salt to the egg and mix well
4. Pour the mixture into the pan
5. Fry on medium heat


This is a multiline string
It is used to display multiline messages in the program
```

## Operations on Strings

### Length of a String

You can find the length of a string using the `len()` function.

**Example:**

```python
fruit = "Mango"
len1 = len(fruit)
print("Mango is a", len1, "letter word.")
```

**Output:**

```
Mango is a 5 letter word.
```

### String as an Array

A string is essentially a sequence of characters, similar to an array. You can access individual characters or substrings by specifying indices.

**Example:**

```python
pie = "ApplePie"
print(pie[:5])   # Slicing from start to index 5
print(pie[6])    # Returns the character at index 6
```

**Output:**

```
Apple
i
```

**Note:** The method of specifying start and end indices to extract parts of a string is called slicing.

**Examples of Slicing:**

```python
pie = "ApplePie"
print(pie[:5])      # Slicing from start
print(pie[5:])      # Slicing till end
print(pie[2:6])     # Slicing in between
print(pie[-8:])     # Slicing using negative index
```

**Output:**

```
Apple
Pie
pleP
ApplePie
```

### Loop Through a String

Since strings are iterable, you can loop through each character in a string.

**Example:**

```python
alphabets = "ABCDE"
for i in alphabets:
    print(i)
```

**Output:**

```
A
B
C
D
E
```
## String Methods

Python provides a variety of built-in methods to alter and modify strings. Here’s a rundown of some commonly used string methods:

### `upper()`
Converts all characters in a string to uppercase.

**Example:**

```python
str1 = "AbcDEfghIJ"
print(str1.upper())
```

**Output:**

```
ABCDEFGHIJ
```

### `lower()`
Converts all characters in a string to lowercase.

**Example:**

```python
str1 = "AbcDEfghIJ"
print(str1.lower())
```

**Output:**

```
abcdefghij
```

### `strip()`
Removes any leading and trailing whitespace from the string.

**Example:**

```python
str2 = " Silver Spoon "
print(str2.strip())
```

**Output:**

```
Silver Spoon
```

### `rstrip()`
Removes any trailing characters (defaults to whitespace) from the end of the string.

**Example:**

```python
str3 = "Hello !!!"
print(str3.rstrip("!"))
```

**Output:**

```
Hello
```

### `replace()`
Replaces a specified substring with another substring.

**Example:**

```python
str2 = "Silver Spoon"
print(str2.replace("Sp", "M"))
```

**Output:**

```
Silver Moon
```

### `split()`
Splits the string at the specified delimiter and returns a list of substrings.

**Example:**

```python
str2 = "Silver Spoon"
print(str2.split(" "))
```

**Output:**

```
['Silver', 'Spoon']
```

### `capitalize()`
Capitalizes the first character of the string and converts all other characters to lowercase.

**Example:**

```python
str1 = "hello"
capStr1 = str1.capitalize()
print(capStr1)
str2 = "hello WorlD"
capStr2 = str2.capitalize()
print(capStr2)
```

**Output:**

```
Hello
Hello world
```

### `center()`
Aligns the string to the center of a given width, with optional padding.

**Example:**

```python
str1 = "Welcome to the Console!!!"
print(str1.center(50))
print(str1.center(50, "."))
```

**Output:**

```
            Welcome to the Console!!!
............Welcome to the Console!!!.............
```

### `count()`
Returns the number of occurrences of a substring in the string.

**Example:**

```python
str2 = "Abracadabra"
countStr = str2.count("a")
print(countStr)
```

**Output:**

```
4
```

### `endswith()`
Checks if the string ends with a specified value. Returns `True` if it does, otherwise `False`.

**Example:**

```python
str1 = "Welcome to the Console !!!"
print(str1.endswith("!!!"))
print(str1.endswith("Console"))
print(str1.endswith("to", 4, 10))
```

**Output:**

```
True
False
True
```

### `find()`
Searches for the first occurrence of a substring and returns its index. Returns `-1` if not found.

**Example:**

```python
str1 = "He's name is Dan. He is an honest man."
print(str1.find("is"))
print(str1.find("Daniel"))
```

**Output:**

```
10
-1
```

### `index()`
Searches for the first occurrence of a substring and returns its index. Raises `ValueError` if not found.

**Example:**

```python
str1 = "He's name is Dan. Dan is an honest man."
print(str1.index("Dan"))
print(str1.index("Daniel"))
```

**Output:**

```
13
ValueError: substring not found
```

### `isalnum()`
Returns `True` if all characters in the string are alphanumeric (i.e., A-Z, a-z, 0-9). Returns `False` otherwise.

**Example:**

```python
str1 = "WelcomeToTheConsole"
print(str1.isalnum())
str2 = "Welcome To The Console"
print(str2.isalnum())
str3 = "Hurray!!!"
print(str3.isalnum())
```

**Output:**

```
True
False
False
```

### `isalpha()`
Returns `True` if all characters in the string are alphabetic (i.e., A-Z, a-z). Returns `False` otherwise.

**Example:**

```python
str1 = "Welcome"
print(str1.isalpha())
str2 = "I'm 18 years old"
print(str2.isalpha())
str3 = "Hurray!!!"
print(str3.isalpha())
```

**Output:**

```
True
False
False
```

### `islower()`
Returns `True` if all characters in the string are lowercase. Returns `False` otherwise.

**Example:**

```python
str1 = "hello world"
print(str1.islower())
str2 = "welcome Mike"
print(str2.islower())
str3 = "Hurray!!!"
print(str3.islower())
```

**Output:**

```
True
False
False
```

### `isprintable()`
Returns `True` if all characters in the string are printable. Returns `False` otherwise.

**Example:**

```python
str1 = "We wish you a Merry Christmas"
print(str1.isprintable())
str2 = "Hello, \t\t.Mike"
print(str2.isprintable())
```

**Output:**

```
True
False
```

### `isspace()`
Returns `True` if all characters in the string are whitespace. Returns `False` otherwise.

**Example:**

```python
str1 = "        "  # using Spacebar
print(str1.isspace())
str2 = "\t\t\t"  # using Tab
print(str2.isspace())
str3 = "Hello World"
print(str3.isspace())
```

**Output:**

```
True
True
False
```

### `istitle()`
Returns `True` if the string is in title case (i.e., each word starts with an uppercase letter). Returns `False` otherwise.

**Example:**

```python
str1 = "World Health Organization"
print(str1.istitle())
str2 = "To kill a Mockingbird"
print(str2.istitle())
```

**Output:**

```
True
False
```

### `isupper()`
Returns `True` if all characters in the string are uppercase. Returns `False` otherwise.

**Example:**

```python
str1 = "WORLD HEALTH ORGANIZATION"
print(str1.isupper())
str2 = "To kill a Mockingbird"
print(str2.isupper())
```

**Output:**

```
True
False
```

### `startswith()`
Checks if the string starts with a specified value. Returns `True` if it does, otherwise `False`.

**Example:**

```python
str1 = "Python is a Interpreted Language"
print(str1.startswith("Python"))
print(str1.startswith("a"))
print(str1.startswith("Inter", 12, 20))
```

**Output:**

```
True
False
True
```

### `swapcase()`
Swaps the case of all characters in the string.

**Example:**

```python
str1 = "Python is a Interpreted Language"
print(str1.swapcase())
```

**Output:**

```
pYTHON IS A iNTERPRETED lANGUAGE
```

### `title()`
Capitalizes the first letter of each word in the string.

**Example:**

```python
str1 = "He's name is Dan. Dan is an honest man."
print(str1.title())
```

**Output:**

```
He'S Name Is Dan. Dan Is An Honest Man.
```
### Format Strings

**Concatenating Strings**

To join two or more strings together, you can use concatenation. 

**Example:**

```python
str4 = "Captain"
str5 = "America"
str6 = str4 + " " + str5
print(str6)
```

**Output:**

```
Captain America
```

**Concatenating Strings and Other Data Types**

Concatenating a string with other data types (like integers) directly is not possible.

**Example:**

```python
name = "Guzman"
age = 18
print("My name is " + name + " and my age is " + age)
```

**Output:**

```
TypeError: can only concatenate str (not "int") to str
```

**Solution: Using `format()` Method**

The `format()` method allows you to insert values into a string at specified placeholders.

**Example:**

```python
name = "Guzman"
age = 18
statement = "My name is {} and my age is {}."
print(statement.format(name, age))
```

**Output:**

```
My name is Guzman and my age is 18.
```

**Using Indexes in `format()`**

You can use indexes in the placeholders to specify the order of the arguments.

**Example:**

```python
quantity = 2
fruit = "Apples"
cost = 120.0
statement = "I want to buy {2} dozen {0} for ${1}"
print(statement.format(fruit, cost, quantity))
```

**Output:**

```
I want to buy 2 dozen Apples for $120.0
```

### Escape Characters

Escape characters are used to insert special characters into a string.

**Single/Double Quote**

To include single or double quotes within a string, use the backslash (`\`) to escape them.

**Example:**

```python
str1 = "He was \"Flabbergasted\"."
str2 = 'He was \'Flabbergasted\'.'
print(str1)
print(str2)
```

**Output:**

```
He was "Flabbergasted".
He was 'Flabbergasted'.
```

**New Line**

To insert a newline character, use `\n`.

**Example:**

```python
str1 = "I love doing Yoga. \nIt cleanses my mind and my body."
print(str1)
```

**Output:**

```
I love doing Yoga.
It cleanses my mind and my body.
```

**Tab**

To insert a tab space, use `\t`.

**Example:**

```python
str2 = "Hello \tWorld \t!!!"
print(str2)
```

**Output:**

```
Hello   World   !!!
```

**Backspace**

To remove the character before the backspace, use `\b`.

**Example:**

```python
str2 = "Hello  \bWorld !!!"
print(str2)
```

**Output:**

```
Hello World !!!
```

**Backslash**

To include a backslash in a string, use `\\`.

**Example:**

```python
str3 = "What will you eat? Apple\\Banana"
print(str3)
```

**Output:**

```
What will you eat? Apple\Banana
```
