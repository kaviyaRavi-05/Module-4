# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
```program
list1 = [10, 20, 30, 40, 50]
try:
    element = list1[5]
    print("Element at index 5:", element)
except IndexError:
    print("You're out of list range")
```


## Output

<img width="622" height="410" alt="Screenshot 2026-12-18 221518" src="https://github.com/user-attachments/assets/99e2ee82-3385-44e9-ac9c-e63a80c2a41a" />


## Result
The Python program successfully handles the IndexError using a try-except block and prints "You're out of list range" when attempting to access an index beyond the bounds of list1.
