# Regex in Python: Filter Words Without the Letter 'e'

## AIM
To write a Python program that filters out all elements from a list that do not contain the letter 'e' using regular expressions (regex).

## ALGORITHM
1. Import the re module.
2. Create an empty list l1.
3. Define a list of words.
4. Check each word using re.search(r"e", i).
5. If the word does not contain 'e', append it to l1.
6. Print the filtered list.

## PROGRAM
```python
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print(l1)
```

## OUTPUT
```text
['goal', 'sit']
```

## RESULT
Thus, the Python program to filter out words that do not contain the letter 'e' using regular expressions was successfully executed.
