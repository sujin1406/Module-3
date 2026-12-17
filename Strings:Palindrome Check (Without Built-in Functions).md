# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```python
a = "google"

rev = a[::-1]

if a == rev:
    print("Palindrome")
else:
    print("Not Palindrome")
```
## Output
<img width="1917" height="1025" alt="M3-4" src="https://github.com/user-attachments/assets/c4e4d405-88ec-45c2-a4b9-1c89521dd290" />

## Result
successfully solved
