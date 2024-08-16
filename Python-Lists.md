# Python Lists

Lists in Python are versatile and essential data structures used to store multiple items in a single variable. They are ordered, changeable, and allow for the storage of items of different data types.

## Basics of Python Lists

- **Definition**: Lists are ordered collections of data items.
- **Syntax**: List items are separated by commas and enclosed within square brackets `[]`.
- **Mutability**: Lists are changeable, meaning you can modify them after creation.

### Example 1

```python
lst1 = [1, 2, 2, 3, 5, 4, 6]
lst2 = ["Red", "Green", "Blue"]
print(lst1)
print(lst2)
```

**Output:**

```
[1, 2, 2, 3, 5, 4, 6]
['Red', 'Green', 'Blue']
```

### Example 2

```python
details = ["Abhijeet", 18, "FYBScIT", 9.8]
print(details)
```

**Output:**

```
['Abhijeet', 18, 'FYBScIT', 9.8]
```

As shown, a list can contain items of different data types.

## List Indexing

Each item in a list has a unique index. This index is used to access individual items. Indexes start at `0` for the first item and increase sequentially.

### Positive Indexing

Access list items using positive indexes starting from `0`.

#### Example

```python
colors = ["Red", "Green", "Blue", "Yellow", "Green"]
#          [0]      [1]     [2]      [3]      [4]
print(colors[2])  # Output: Blue
print(colors[4])  # Output: Green
print(colors[0])  # Output: Red
```

### Negative Indexing

Access list items using negative indexes starting from `-1` for the last item and decreasing.

#### Example

```python
colors = ["Red", "Green", "Blue", "Yellow", "Green"]
#          [-5]    [-4]    [-3]     [-2]      [-1]
print(colors[-1]) # Output: Green
print(colors[-3]) # Output: Blue
print(colors[-5]) # Output: Red
```

## Checking for Item Presence

To check if an item exists in a list, use the `in` keyword.

#### Example

```python
colors = ["Red", "Green", "Blue", "Yellow", "Green"]
if "Yellow" in colors:
    print("Yellow is present.")
else:
    print("Yellow is absent.")
```

**Output:**

```
Yellow is present.
```

```python
if "Orange" in colors:
    print("Orange is present.")
else:
    print("Orange is absent.")
```

**Output:**

```
Orange is absent.
```

## Slicing Lists

You can print a range of list items by specifying a start index, an end index, and an optional step (jump) index.

### Syntax

```python
List[start: end: step]
```

**Note:** The `step` index is optional.

### Examples

#### Printing Elements within a Range

```python
animals = ["cat", "dog", "bat", "mouse", "pig", "horse", "donkey", "goat", "cow"]
print(animals[3:7])    # Using positive indexes
print(animals[-7:-2])  # Using negative indexes
```

**Output:**

```
['mouse', 'pig', 'horse', 'donkey']
['bat', 'mouse', 'pig', 'horse', 'donkey']
```

In the above example, the slice starts from index `3` up to but not including index `7`. The slice also works with negative indexes.

#### Printing All Elements from a Given Index Till the End

```python
print(animals[4:])    # Using positive indexes
print(animals[-4:])   # Using negative indexes
```

**Output:**

```
['pig', 'horse', 'donkey', 'goat', 'cow']
['horse', 'donkey', 'goat', 'cow']
```

When no end index is provided, all elements from the start index to the end of the list are included.

#### Printing All Elements from Start to a Given Index

```python
print(animals[:6])    # Using positive indexes
print(animals[:-3])   # Using negative indexes
```

**Output:**

```
['cat', 'dog', 'bat', 'mouse', 'pig', 'horse']
['cat', 'dog', 'bat', 'mouse', 'pig', 'horse']
```

When no start index is provided, all elements from the beginning up to, but not including, the end index are included.

#### Printing Alternate Values

```python
print(animals[::2])      # Using positive indexes
print(animals[-8:-1:2])  # Using negative indexes
```

**Output:**

```
['cat', 'bat', 'pig', 'donkey', 'cow']
['dog', 'mouse', 'horse', 'goat']
```

In this example, a step index of `2` is used to print every second item.

#### Printing Every 3rd Element within a Given Range

```python
print(animals[1:8:3])
```

**Output:**

```
['dog', 'pig', 'goat']
```

Here, a step index of `3` is used to print every third element within the specified range.