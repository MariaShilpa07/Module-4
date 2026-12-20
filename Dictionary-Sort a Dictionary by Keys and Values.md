# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
dictionary = {

"banana": 3,

"apple": 1,

"cherry": 2,

"date": 4
}
sorted_by_keys = dict(sorted(dictionary.items()))
sorted_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Original Dictionary:", dictionary)

print("Sorted by Keys:", sorted_by_keys)

print("Sorted by Values:", sorted_by_values)
```
## Sample Output
<img width="355" height="172" alt="image" src="https://github.com/user-attachments/assets/0a7ef6d0-7a91-4471-b546-05a474b3c7ca" />

## Result
program has been executed successfully
