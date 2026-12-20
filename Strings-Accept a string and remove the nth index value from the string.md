# Module-3
# 🧹 Strings-Remove Nth Index Character from a String
## AIM
To write a Python program that accepts a string and removes the character at a specified index.

## ALGORITHM
1. Define a function named remove.
2. Read a string from the user.
3. Read the index n from the user.
4. Initialize an empty string a.
5. Use a for loop to check each character.
6. If the index is not equal to n, add the character to a.
7. Return the modified string.
8. Print the final result.

## PROGRAM
```python
def remove(s):
    n = int(input("Enter index to remove: "))
    a = ""

    for i in range(len(s)):
        if i != n:
            a = a + s[i]

    return a

s = input("Enter a string: ")
print("Result:", remove(s))
```

## OUTPUT
```text
Enter a string: Python
Enter index to remove: 2
Result: Pyhon
```

## RESULT
Thus, the Python program to remove a character at a specified index from a string was successfully executed.
