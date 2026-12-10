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
```
file_path = "/tmp/story.txt"

with open(file_path, "w") as f:
    f.write("A boy is playing there.\n")
    f.write("There is a playground.\n")
    f.write("An aeroplane is in the sky.\n")
    f.write("The sky is pink.\n")
    f.write("Alphabets and numbers are allowed in the password.\n")

count = 0
with open(file_path, "r") as file:
    for line in file:
        if not line.startswith('T'):
            count += 1

print("No of lines not starting with 'T'=", count)
```

## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6fbd4ad9-8506-41ef-b73d-4ce891474ad6" />

## Result
