# Python Cheat Sheet

[← Back to index](README.md)

## Basics
```python
name = "Abhishek"
age = 20
print(f"Hi {name}, age {age}")
x = int(input("Enter number: "))
```

## Conditions and loops
```python
if x > 0:
    print("positive")
elif x == 0:
    print("zero")
else:
    print("negative")

for i in range(5):        # 0 1 2 3 4
    print(i)

while x > 0:
    x -= 1
```

## Strings
```python
s = "hello world"
s.upper()          # HELLO WORLD
s.title()          # Hello World
s.split()          # ['hello', 'world']
"-".join(["a", "b"])  # a-b
s.replace("world", "python")
len(s)
s[0], s[-1], s[0:5]   # h, d, hello
```

## Lists
```python
nums = [3, 1, 2]
nums.append(4)
nums.sort()            # [1, 2, 3, 4]
nums.pop()             # remove last
len(nums), sum(nums), max(nums), min(nums)
squares = [n * n for n in nums]      # list comprehension
evens = [n for n in nums if n % 2 == 0]
```

## Dictionaries and sets
```python
student = {"name": "Abhishek", "roll": "R26EJ801"}
student["name"]
student.get("marks", 0)     # default if missing
for key, value in student.items():
    print(key, value)

unique = {1, 2, 2, 3}       # {1, 2, 3}
```

## Functions
```python
def add(a, b=0):
    return a + b

add(2, 3)   # 5
add(2)      # 2
```

## Files
```python
with open("notes.txt", "w") as f:
    f.write("hello\n")

with open("notes.txt") as f:
    print(f.read())
```

## Errors
```python
try:
    n = int(input("Number: "))
except ValueError:
    print("Please enter a number")
```

## Useful built-ins
```python
enumerate(["a", "b"])   # (0, 'a'), (1, 'b')
zip([1, 2], ["a", "b"]) # (1, 'a'), (2, 'b')
sorted([3, 1, 2], reverse=True)
```
