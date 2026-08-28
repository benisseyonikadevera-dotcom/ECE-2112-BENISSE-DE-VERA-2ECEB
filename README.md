# **⋆˙⟡ WELCOME TO BENISSE YONIKA'S NOTEBOOK ⋆˙⟡**
## **ECE 2112**: *ADVANCED COMPUTER PROGRAMMING AND ALGORITHMS*
### **PROGRAMMING ASSIGNMENT #1**

> **Name**: De Vera, Benisse Yonika, C.

> **Section**: 2ECE-B

> **Date Submitted**: August 26, 2026

*This repository contains my Programming Assignment #1 for the course "Advanced Computer Programming and Algorithms."*
### **A. WORD ROTATION PROBLEM**

- Create a function named **rotate_word()** that accepts a non-empty string. Move the first character of the string to the end while keeping all remaining characters in their original order. Preserve capitalization of every character.

> **Function Format**: `rotate_word(text)`

> **Requirement**: `Use string indexing or slicing to construct the returned string.`

- `text[1:]` uses string slicing to extract all characters from index 1 to the end of the string.
- `text[0]` uses string indexing to isolate the very first character of the string
- `+` concatenates the sliced substring with the first character, placing the first character at the end while maintaining capitalization.
```python
def rotate_word(text):
    return text[1:] + text [0]

print(rotate_word("python"))    # Output must be: "ythonp"
print(rotate_word("logic"))     # Output must be: "ogicl"
print(rotate_word("Code"))      # Output must be: "odeC"
print(rotate_word("A"))         # Output must be: "A"
```
### **B. USERNAME BUILDER PROBLEM**

- Create a function named **make.username()** that accepts two stings: ***first_name*** and ***last_name***. The function must:

1. convert all letters to lowercase;
2. remove all spaces from the first name;
3. remove all spaces from the last name; and
4. join the processed first and last names using one period (.).

> **Function Format**: `make.username(first_name, last_name)`

> **Requirement**: `Use basic string methods and string concatenation. Return the completed username.`

- `.lower()` converts every character in `first_name` and `last_name` to lowercase.
- `replace(" ", "")` identifies and removes all space characters from both strings.
- `+ "." +` concatenates the cleaned first and last names together with a single period separator.
```python
def make_username(first_name, last_name):
    first = first_name.lower().replace(" ","")
    last = last_name.lower().replace(" ","")
    return first + "." + last

print(make_username("Ada", "Lovelace"))        # Output must be: "ada.lovelace"
print(make_username("Alan", "Turing"))         # Output must be: "alan.turing"
print(make_username("Ana Maria", "De Leon"))   # Output must be: "anamaria.deleon"
```
### **C. BOOKEND SWAP PROBLEM**
- Create a function named **swap_bookends()** that accepts a list containing at least two elements. Unpack the list into three variables:

1. **first** - the first element;
2. **middle** - a list containing everything between the first and last elements; and
3. **last** - the last element.

> **Function Format**: `swap_bookends(items)`

> **Requirement**: Use extended sequence unpacking in the following form: `first, *middle, last = items`

- `first, *middle, last = items` uses starred sequence unpacking to assign the first element to `first`, the final element to `last`, and all remaining middle items into a separate list named `middle`.
- `[last] + middle + [first]` wraps `last` and `first` inside single-element lists and concatenates them with `middle`, returning a new list with interchanged positions without changing the original input list.
```python
def swap_bookends(items):
    first, *middle, last = items
    return [last] + middle + [first]

print(swap_bookends([1, 2, 3, 4, 5, 6]))          # Output must be: [6, 2, 3, 4, 5, 1]
print(swap_bookends(["red", "green", "blue"]))    # Output must be: ['blue', 'green', 'red']
print(swap_bookends([8, 3]))                      # Output must be: [3, 8]
```
*You have reached the end of this programming assignment. Thank you for reading!*

**Jupyter Notebook File Link**: *https://github.com/benisseyonikadevera-dotcom/ECE-2112-BENISSE-DE-VERA-2ECEB/blob/main/De%20Vera_Benisse_2ECEB_PA1.ipynb*

### **README File Version History:**
- **August 26, 2026**: First README draft uploaded.
- **August 27, 2026**: Finalized main code content.
- **August 28, 2026**: Updated format and added details.

