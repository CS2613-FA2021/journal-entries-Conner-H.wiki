```
console.log("Welcome to my JavaScript wiki");
//Welcome to my JavaScript wiki
```

## What is JavaScript

### Brief Overview

JavaScript, contrary to its name, is not related to Java, but is instead a popular scripting language used most prominently in web services. (Page 6)

Another thing that is important to properly understand JavaScript is that their is no official standard for JavaScript.

### Standard JavaScript Concepts

### How does it differ to other languages

### Paradigms it uses


## Data types in JavaScript

### Number

Instead of using data-types for each type of number (i.e. int, float, double) as most other programming languages do, JavaScript combines
them all into one datatype called number.

This causes a statement like this

```
x = 4.5;
y = 4;
z = 3.1415926535897932383;
console.log(typeof x);
console.log(typeof y);
console.log(typeof z);
```

to output

>number
>
>number
>
>number

Note that a JavaScript number has to to be between -2^1023 to 2^1023 before it just says infinity from my testing, so I don't see much of a size limit in terms of how large a number can be for any practical purpose.


### Strings

### Boolean

Boolean values are the standard **true** or **false** in JavaScript, noting that they are lowercase, and not uppercase like in python

Boolean values can be made by comparison operators and manipulated by logical operators

Source:

Eloquent JavaScript page 16

#### _Comparison Operators_

JavaScript supports multiple types of Comparison operators

> a < b, which returns true if a is **_less than_** b
>
> a <= b, which returns true if a is **_less than or equal to_** b
>
> a > b, which returns true if a is **_greater than_** b
>
> a >= b, which returns true if a is **_greater than or equal to_** b
>
> a == b, which returns true if a is **_equal to_** b
> 
> a != b, which returns true if a is **_not equal to_** b

Note that if comparing strings, capitalization matters, any upper case value is less then any lower case value

Source:
Eloquent JavaScript Pages 16 and 17

#### _Logical Operators_

JavaScript supports 3 types of Logical Operators

> &&, which works as an and
>
> ||, which works as an or
>
> !, which works as a not

Source:

Eloquent JavaScript - Pages 17 && 18


### Checking types

JavaScript, similarly to python, has a function that returns the type of the variable that is passed to it

It is called typeof()

Example:
```
b = "Banana";
console.log(typeof b);
//string
```

## Loops in JavaScript

## Web communication

## Functions

To make a JS function use

```
const <function name> = function(parameters){
    <function body>
}
```

Any variable or constant declared in function is local to the function, to use a variable or constant outside of the function its declared 

> return variable/constant

These functions need to be declared _**before**_ it is used. 



## Objects

An Objects constructor is incredibly strange syntax wise in JavaScript:

```
let <objectName> = {
    objectProperty: variable,
    .
    .
    .
    objectProperty: variable,
}
```

For some reason, to declare a property to be attached to an object, you use a colon instead of an equals sign which is unique to JS as far as I know. It also uses comma's to separate objectProperty declarations, which combined with the implicit declaration of types, makes an object declaration look closer to a dictionary, using key value pairs, rather than a traditional object.

<Look into this further>

To call any of the properties in an object; just use `objectName.objectProperty` and it will return the attached value

Source:
Eloquent JS, Page 63

### Methods

To make a method in an object, you make a function but attach it to a value within an object

```
object.method = function(parameters){
    function body
}
```

then to use this newly made method, simply 
> object.method(parameters)

This calls the method and returns whatever the method returns

Eloquent JavaScript Page 101

## Arrays


## Asynchronous & Synchronous Programming

## Lambda Functions | Anonymous Functions

## Extra sources
console.log() came from Eloquent JavaScript page 15

