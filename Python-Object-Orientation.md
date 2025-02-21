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

This image represents a class 
- named 'School' 
- 2 attributes

```
This means we can 
- create instances because of operation __init__() is available
- set and retrieve attribute values


```python
>>> school1 = School()
>>> school1.name = 'haagse hogeschool'
>>> print(school1.name)
haagse hogeschool
```

# Advanced class configurations

![image](https://github.com/user-attachments/assets/70d53cad-bab3-4da0-a69f-546ae7c0a476)

This class has:
- an init function which requires 2 parameters: pid and year
- 2 attributes, id and birthYear, of which the latter is private only
- 1 setter function: setBirthYear(..)
- 1 calculate function age()

```python
from datetime import datetime

class Person(object):
    def __init__(self, pid, year):
        self.id = pid
        self.__birthYear = year

    def age(self):
        return  datetime.now().year - self.__birthYear

    def setBirthYear(self, year):
        self.__birthYear = year
```


