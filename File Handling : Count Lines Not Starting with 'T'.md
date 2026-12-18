# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```program
path = "/tmp/story.txt"
with open(path, "w") as f:
    f.write("The cat sat on the mat.\n")
    f.write("A dog came by.\n")
    f.write("Then they played.\n")
    f.write("Night fell quietly.\n")
count = 0
with open(path, "r") as file:
    for line in file:
        if not line.startswith('T'):
            count += 1
print(count)
```

## Output

<img width="561" height="346" alt="Screenshot 2026-12-18 223256" src="https://github.com/user-attachments/assets/03dd9f0f-52c4-4807-8bee-c218c61f9d44" />


## Result
The Python program successfully reads story.txt and counts the number of lines that do not start with 'T'
