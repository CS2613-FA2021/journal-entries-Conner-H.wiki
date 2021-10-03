# Python Wiki
![Python Logo from their website | link in extra sources](https://www.python.org/static/community_logos/python-logo-master-v3-TM-flattened.png)

## What is Python
Python is a object orientated language, as it can make objects and classes, similar to java or c, however, it makes its self standout in a variety of ways

### Python Interpreter

Python is not compiled in the same way that Java or C is, instead it uses an interpreter, which reads the lines of codes, translating them into machine code and running them at the same time. This speeds us running a program, combining compiling and executing into one step

[Interpreter info](https://docs.python.org/3/tutorial/appetite.html)


### Declarations
Java and C both use explicit declarations, you must state what the type of your newly created thing is, whether its an object, an integer, a boolean, and so on, so forth. 

Python uses implicit declaration though, when you create a variable, no type is needed to be given to the variable when created.

[Python Declaration](https://www.tutorialspoint.com/how-to-declare-a-variable-in-python)

## Classes

Classes in python seems to work very similar to Java's classes

Note, python classes need to be imported or in the same file

### Importing and Creating

To create a class, the format is

```
class <class name>:

    def ___init___(self, instance variables):

    def <method name>(self, parameters)

```

To use a class, it must be imported, this is generally done at the top of a program

```
import <File Name>

```
This method works for importing any file as well, including files that just contain methods.




[class set-up info](https://python-forum.io/thread-21105.html)

[Source for class info ](https://www.w3schools.com/python/python_classes.asp) 


### Inheritance

Classes can inherit from other classes in python, to do so, when declaring a class, instead of 
```
class <class name>:

    def ___init___(self, instance variables):

    def <method name>(self, parameters)
```

Use:

```
class <class name>(<file name>.<class name of file its inheriting from>):

    def ___init___(self, instance variables):

    def <method name>(self, parameters)
```
Source:
[Python Inheritance](https://www.w3schools.com/python/python_inheritance.asp)

## Data types
Python doesn't require code to declare data types, assumes based on input

### List of data types
>int: an integer value, any whole number
>
>str: a string, a sequence of char
>
>float: a decimal value, can be positive or negative
>
>bool: Just boolean values: True and False

Source:
[Basic Python Data Types](https://pythonbasics.org/variables/)
[More on Python Data Types](https://www.tutorialspoint.com/python/python_variable_types.htm)

## Logic Gates

Python supports logic gates for use in boolean statements.

The three main ones needed are **AND**, **OR**, and **NOT**. any other wanted logic gate can be made from a combination of these 3 gates

Source:
[python Logical Operators](https://www.w3schools.com/python/python_operators.asp)

## if statements & while loops
### if statements
Works like this

```Python
if(apple != pear):
   return true
```

The statement breaks after indent moves back downward

[Source for breaking (answer by TheWildDefender)](https://stackoverflow.com/questions/41032495/multiple-if-statements-in-python)

### While Loops
Works like this

```Python
i = 0

while(i > 5):

   print("Loop " + i+1)

   i= i+1
```

The ouput for the above code would be

>Loop 1
>
>Loop 2
>
>Loop 3
>
>Loop 4
>
>Loop 5

Source:
Textbook Chapter 7.3

## Lists
Lists are an indexed array of values, starting at index 0.

```
apple = ["apple", 2, -11.4, true]
i = 0
while(i < len(apple)):
     print(apple(i) + "\n")

Output:
Apple
2
-11.4
true
```

Lists can contain different types at the same time, including another list.

To add a value to the list
>you could manually concatenate the list with the value as another list
>
>you can use the .append method()

Source:
Textbook Chapter 10

## Dictionary

A dictionary is a list with key-pair values. 
it uses two values, the key, which is similar to a lists index, and the value connected to the key, similar to the value of an index.

to check if a key is in a dictionary, use the in command (*key* in *dictionary*), returning true or false
note: This can not be used to find values, 

### Methods
to make a 
Two commonly used methods are values and pop

values returns all the values of the dictionary, allowing you to search though them using in for the values instead of the keys.


pop removes a key-pair value from a dictionary using the key to remove as the parameter

Sources:
[pop method](#https://pythonguides.com/python-dictionary-remove/)
[values method](#https://www.w3schools.com/python/ref_dictionary_values.asp)
Textbook Chapter 11

## For loops

for loops are primarily used for iterating through Strings, lists, dictionaries and files

To iterate through any of those: use
```
for key in dictionary:

for letter in String:

for value in list:

for line in files:
```

Sources:
Textbook Chapters 8.3, 10.3, 11.2 and 14.9 (just the code block at the start)

## pyTest

pyTest is a nonstandard add-on for python allowing you to run tests using pythons assert command to see if criterion are matching

An example of this is
```Python

def test_RepW():
    dictionary = Paragraph.make_Dictionary("Hello, hello, hello! This is a test using pytest. goodbye goodbye goodbye")
    
    assert replace_2W("hello", "bye", dictionary) == True

```

This allows for quick and easy testing of pythons methods

To run pyTest, open cmd and enter your command'

`python -m pytest pyTests.py`

[pyTest Source 1](https://docs.pytest.org/en/stable/)

[pyTest Source 2](https://realpython.com/pytest-python-testing/#what-makes-pytest-so-useful)

## reading and writing from files

Before reading and writing from files, you must open the file

To do that, simply use
```
file = open(<fileName>,"Instruction"
```

The instruction is either "w" to write or "r" to read

To read a line, use line = file.readLine()

To write a line, use file.write(<String to enter>)

Source:
Textbook chapter 14 

## Extra Sources

[Python Logo Link (I used PNG flattened)](https://www.python.org/community/logos/)

[What is Python](https://www.python.org/doc/essays/blurb/)

[How to format numbers in python](https://www.guru99.com/python-string-format.html)

Anything labeled Textbook is [Think Python 2nd Edition](https://greenteapress.com/thinkpython2/html/index.html)

### Sources used in idea-map

[is python a scripting language](https://www.tutorialspoint.com/is-python-a-scripting-language)

[What is python #1](https://www.pythonforbeginners.com/learn-python/what-is-python)

[What is python #2](https://www.python.org/doc/essays/blurb/)

[How Python works Internally](https://www.geeksforgeeks.org/internal-working-of-python/)

[History of python](https://www.tutorialspoint.com/history-of-python-programming)

[Python Garbage Collection](https://stackify.com/python-garbage-collection/)

[what is python #3](https://docs.python.org/3/tutorial/appetite.html)

[Supported Paradigms](https://opensource.com/article/19/10/python-programming-paradigms)

[Supported Paradigms 2](https://cs.lmu.edu/~ray/notes/paradigms/)

[Built in Exceptions part 1](https://docs.python.org/3/library/exceptions.html)

[Built in Exceptions part 2](https://python.readthedocs.io/en/stable/library/functions.html)

[Python Hash Table](https://www.tutorialspoint.com/python_data_structure/python_hash_table.htm)

Textbook chapters

Chapter 2.1 & 2.2 - Variables

Chapter 3.4 - Functions

Chapter 10, mainly 10.1 and 10.2 - Lists

Chapter 11, mainly 11.1 and 11.5 - Dictionaries




