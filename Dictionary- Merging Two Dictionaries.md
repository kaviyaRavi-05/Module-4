## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```program
def merge(d1, d2):
    return {**d1, **d2}
dict1 = {"a": 1, "b": 2, "c": 3}
dict2 = {"b": 20, "d": 4}
merged_dict = merge(dict1, dict2)
print("Merged Dictionary:", merged_dict)
```

## Output

<img width="587" height="386" alt="Screenshot 2026-12-18 220957" src="https://github.com/user-attachments/assets/7c23ccab-0353-407c-8e5d-451d2f6444fa" />


## Result
The Python program successfully merges dict1 and dict2 using the merge() function and ** unpacking operator, with values from dict2 overwriting overlapping keys from dict1.
