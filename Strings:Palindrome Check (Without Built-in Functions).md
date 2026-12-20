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
```
reversed_text = text[::-1]

if text == reversed_text:
	print("The string is a palindrome.")
else:
	print("The string is not a palindrome.")
```

## Output
<img width="1202" height="315" alt="image" src="https://github.com/user-attachments/assets/aaf323f8-0795-4be5-964c-d6a7a65c0da0" />

## Result
The expected output is verified.
