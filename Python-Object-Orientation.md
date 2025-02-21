# Introduction
This is a tutorial on the basics of Object Oriented programming in Python.
It is a sequence of combinations of a small model and corresponding code.

# One class
Assume we have a Class defined:

![image](https://github.com/user-attachments/assets/498f7401-c400-4094-a86c-08a33ac4f475)

```python
class School(object):
    def __init__(self):
        self.name = None
        self.place = None

```
This means we can create instances of 
```python
>>> school1 = School()
>>> school1.name = 'haagse hogeschool'
>>> print(school.name)
haagse hogeschool
```

