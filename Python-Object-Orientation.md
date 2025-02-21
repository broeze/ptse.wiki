<img style="float:right;" width=100 src="https://www.ptse.nl/ptse-logo.png" align="right">

# Introduction
This is a tutorial on the basics of Object-Oriented programming in Python.
Key concepts of object oriented programming include:
- classes define types of instances
- attributes are class variables

It is a sequence of combinations of a small model and corresponding code.

# One class
Assume we have a Class defined:

![image](https://github.com/user-attachments/assets/498f7401-c400-4094-a86c-08a33ac4f475)

with the following implementation:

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
- create instances because of operation the available operation: __init__() 
- set and retrieve attribute values for name and place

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

Private attributes can only be used in functions which are part of the class. 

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


```python
>>> p = Person(1234, 1968)
>>> p.age()
57
>>> p.birthYear
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'Person' object has no attribute 'birthYear'. Did you mean: 'setBirthYear'?
>>> p.__birthYear
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'Person' object has no attribute '__birthYear'. Did you mean: 'setBirthYear'?
>>> p.setBirthYear(2015)
>>> p.age()
10
```

# Inheritance
Class inheritance is the concept of parent and child classes in which instances of a child class inherit the characteristics of its parent class.

Assume we have the following model:

![image](https://github.com/user-attachments/assets/b90062ae-a852-4af6-92bb-9fbc9554b88c)

In this model:
- Student is a subclass (child) of Person which means it inherits all characteristics of Person
- Initialization of a Student involves the creation of a Person
- Instances of Student inherit the features, attributes and operations, of Person
- The implementation of the __init__() operation calls the __init__() operation of Person

```python
class Person(object):
    def __init__(self, pid, year):
        self.id = pid
        self.__birthYear = year

    def age(self):
        return  datetime.now().year - self.__birthYear

    def setBirthYear(self, year):
        self.__birthYear = year

class Student(Person):
    def __init__(self, pid, year, pschool):
        self.school = pschool
        super().__init__(pid,year)

```

```python
>>> juul = Student(1234,2005)
>>> emi = Student(5678,2003)
>>> juul.age()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "C:\Users\HenkBroeze\stack\git\projects\PythonOO\person.py", line 18, in age
    return  datetime.now().year - self.__birthYear
                                  ^^^^^^^^^^^^^^^^
AttributeError: 'Student' object has no attribute '_Person__birthYear'
```

Why is this causing a problem?
Instances only inherit the parent class methods and attributes, not instance attributes. You should not confuse the two. Python is therefore not a true OO language

Storing instances as other instance values:
```
>>> s = School()
>>> s.name = 'haags'
>>> s.place = 'delft'
>>> stud = Student(1234,2005,s)
>>> stud.s
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'Student' object has no attribute 's'
>>> stud.school
<school.School object at 0x000001FF58ACE150>
>>> stud.school.name
'haags'
```

