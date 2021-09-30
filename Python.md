# Python Wiki
![Python Logo from their website | link in extra sources](https://www.python.org/static/community_logos/python-logo-master-v3-TM-flattened.png)

## What is Python
Python is a object orientated language, similar to java or c, however, it makes its self standout in a variety of ways

### Declarations
Java and C both use explicit declarations, you must state what the type of your newly created thing is, whether its an object, an integer, a boolean, and so on, so forth. 

Python uses implicit declaration though, when you create a variable, no type is needed to be given to the variable when created.



## Classes
Classes in python seems to work very similar to Java's classes

Note, python classes need to be imported or in the same file

### Importing and Creating
To create a class, the format is

```
class <class name>(file its inheriting from (if any).<class name>):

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

Classes can inherit from other classes in python 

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

## Logic Gates

Python supports logic gates for use in boolean statements.

The three main ones needed are **AND**, **OR**, and **NOT**. any other wanted logic gate can be made from a combination of these 3 gates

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

## Dictionary

A dictionary is a list with key-pair values. 
it uses two values, the key, which is similar to a lists index, and the value connected to the key, similar to the value of an index.

to check if a key is in a dictionary, use the in command (*key* in *dictionary*), returning true or false
note: This can not be used to find values, 


### Methods
Two commonly used methods are values and pop

values returns all the values of the dictionary, allowing you to search though them using in for the values instead of the keys.


pop removes a key-pair value from a dictionary using the key to remove as the parameter

Sources:
[pop method](#https://pythonguides.com/python-dictionary-remove/)
[values method](#https://www.w3schools.com/python/ref_dictionary_values.asp)


## For loops



## Extra Sources
[Python Logo Link (I used PNG flattened)](https://www.python.org/community/logos/)

[What is Python] (https://www.python.org/doc/essays/blurb/)

[How to format numbers in python] (https://johnlekberg.com/blog/2020-06-27-number-fmt.html)