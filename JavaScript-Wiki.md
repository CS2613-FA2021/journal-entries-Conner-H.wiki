```
console.log("Welcome to my JavaScript wiki");
//Welcome to my JavaScript wiki
```

## What is JavaScript

### Brief Overview

JavaScript is primarily used as a scripting language used in many internet web pages, that can utilize object orientated programing and also includes implicit variable declaration, making it similar in a sense to Python, another scripting language that uses implicit variable declaration and can use OOP.

JavaScript, contrary to its name, is not related to Java, but is instead a popular scripting language used most prominently in web services. (Page 6)

Another thing that is important to properly understand JavaScript is that their is no official standard for JavaScript.

### How does it differ to other languages

JavaScript differs from Java and C as JavaScript is a scripting language, meaning it is interpreted, or turned into machine code while its running, rather than compiled, turned into machine code and then is available to run (javac fileName.java or gcc fileName.c -o exeName, then java fileName or ./exeName). This makes it similar to python, which is a comparison that will come up quite often.

JavaScript is pass by value seperating it from Java and python, as parameters in functions copy values, rather than a reference to the value. This makes JavaScript functions unable to affect values outside of a function.

JavaScript classes are actually easy to use, compared to python.

[pass by value vs address](https://www.geeksforgeeks.org/call-by-value-vs-call-by-reference-in-javascript/)

[Definition of a scripting Language](https://www.technipages.com/definition/scripting-language)


### Paradigms it uses

Javascript can be used in many different ways. It can be used as an OOP, using its inbuilt class function to create objects to do anything you want, along with its easy to use function function, allowing it to be used as a functional programming language.

It can also be used as a procedural programming language, but none of these are incredibly unique to JS


[JS Paradigms](https://ageek.dev/js-paradigms)

[procedural programming language](https://teachcomputerscience.com/procedural-languages/)

### My opinion

JS Pros:
- simple syntax, familiar to any user of Java or C

- can be used to program in a variety of ways

- is a scripting language, and I prefer scripting languages over compiled languages, just quicker to run and test, which is how I prefer to program

- Strings are a basic datatype, which is not true for all languages, aka C


JS Cons:
- importing needs to be in modules, which I still don't grasp

- Personally dislike dynamic datatypes

- All number based datatypes being classified as one datatype seems inefficient



## Data types in JavaScript

All of the following data types are JavaScript's primitive data types, this means that memory is allocated immediately upon declaration, with a non dynamic size 

[JS Memory Allocation](https://felixgerschau.com/javascript-memory-management/)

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

A useful method is Math.round(x), which rounds numbers to the nearest integer (turns a double into a integer in java)

Source:
Eloquent JS page 11 & 12
[Math.round](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/round)
### Strings

JavaScript strings are arrays of characters, but characters are not their own datatypes in this.

you can get individual characters from Strings by:
```
x = "apple"
console.log(x[2]);
//p
```

Strings can also be concatenated by using + 
```
x = "apple"
x = x+x
//x = appleapple
```

There is also a litany of functions & properties that the string datatype can use, including but not limited to

>String.search(String s): return the index of the first showing of x

>String.slice(number start, number stop): return a new string made up of the old string from index start to index stop, including start but not stop

>String.length : property holding the Strings length

Eloquent JS Pages 13, 14, 15, 74, 75

### Boolean

Boolean values are the standard **true** or **false** in JavaScript, noting that they are lowercase, and not uppercase like in python

Boolean values can be made by comparison operators and manipulated by logical operators

These allow you to use while loops and if statements; two incredibly useful tools in any programming language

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

Source:
Eloquent JavaScript Pages 15 & 16

Example:
```
b = "Banana";
console.log(typeof b);
//string
```

## Loops in JavaScript

The primary loop I use is the while loop, which is generally set up like this

```
while(boolean){
    contents of the loop

}
```

There is another type of loop called a for loop, which is generally set up to run **_for_** some number of times and can be written like this

```
for(int i = <some value>; i <comparator> <some value>; i<++ or -->){
   loop body
}
```

Eloquent JavaScript Page 31 & 33

Note that the incrementor for i can be before or after i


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

JavaScript functions seem to be a constant that runs a function when ran, rather than a traditional function from Java or C

Source:
Eloquent JS Page 40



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


## Classes

Classes are the foundation used in Object orientated programing, an object is an instance of a class and automatically has the functions contained within

To make a class, use the class keyword and it must include the constructor function

```
class example{
   constructor(parameters){
       classProperty = parameter;
   }
   exampleFunction(parameter){
      <function body>
   }
}
```


Source:
Eloquent JavaScript Pages 104-106
[Basic JS classes](https://www.w3schools.com/js/js_class_intro.asp)

## Arrays

Arrays are a way to store a list of variables, constants, or objects. They allow you to sort, check, and store any amount of parameters.

An array in javaScript is not limited to one type of parameter. I.e. an array can hold a value, a String, and another array. This is the same as with python, which makes sense in a way, as they are both implicit declaration scripting languages.

To make an array:
```
<array name> = [what to store in an array];
arr = z = [1, "String", [2, true]];
console.log(z);

> [ 1, "String", [ 2, true ] ]
```

### Array Methods

All arrays have a length property, which gives you how long the array is

To add or remove values after an array is declared, use:

> push and pop to add to the end of the array, this would make it function as a stack

> shift and unshift to add to the start of the array 


Source for whole section
Eloquent JavaScript: Pages 60, 61, 62 & 73

##Synchronous XMLHttpRequests

Needs to use
>    var XMLHttpRequest = require("xmlhttprequest").XMLHttpRequest;

using
>     var XMLHttpRequest = require("xhr").XMLHttpRequest;

will cause issues as xhr does not support synchronous XMLHttpRequests, at least for me

TO make a request:
Make an XMLHttpRequest object
if going to an outside source, set withCredentials to true
make an event listener for when its readyState == done
.open(type of request, the link you want to use, false so its synch)
.setRequestHeader additional information.
if using get, send null, otherwise, you send the info needed

Note XMLHttpRequests return undefined, I found this out the hard way

My many sources:

[Rapid Api](https://rapidapi.com/apidojo/api/imdb8/)

[Basic tutorial on XMLHttpRequests](https://javascript.info/xmlhttprequest)

[how the ready state works](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/readyState)

[More basics on XMLHttpRequests](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest)

[Synch and Asynch XMLHttpRequests (suprisingly not that useful)](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Synchronous_and_Asynchronous_Requests)

[XMLHttprequest](http://zuga.net/articles/node-errors-referenceerror-xmlhttprequest-is-not-defined/)

[XMLHttpRequest return 1](https://stackoverflow.com/questions/32413584/why-does-this-xmlhttprequest-return-undefined)

[XMLHttpRequest return 2 (reddit link)](https://www.reddit.com/r/learnjavascript/comments/povbzo/undefined_returned_from_an_xmlhttprequest_when/)

[xhr2 synch not working](https://github.com/pwnall/node-xhr2/issues/19)

[This helped me figure out how to activate asynch](https://stackoverflow.com/questions/3760319/how-to-force-a-program-to-wait-until-an-http-request-is-finished-in-javascript)

Along with all the given examples in class, which helped me create and debug my assignments


## Asynchronous Programming

Asynchronous functions, functions that run in parallel to the main function. This speeds up the run time of the function as it allows multiple instances of the same function to run at the same time until the main function waits for the functions to finish.

### Example Function
```
const square = async function(x){return Promise.resolve(x*x)}

const squareTest = async function(){
    x = [1,2,3,4,5];
    squareArray = [];
    i = 0;
    while(i < x.length){
        squareArray = squareArray + [square(x[i])];
        i = i+1;
    }
    await Promise.all(squareArray);
}
//This is also used in the idea map
```

### Promise

A promise is an object used for async programs that holds a value that has multiple states, the two main ones being pending, where the value contained in promise is not finished calculating yet, and finished, where the value is within the function is usable. 

Their is multiple methods that can be used in promises: two of the most important are Promise.resolve(value), which is used to turn a value into a promise, and making it usable in async programming. The next important method is Promise.all(promiseArray), which checks to see if an array of promises are all finished.

### Await

await is a command used in async programming telling the function to wait for any promises following it to be finished before continuing. This combined with .then and an anonymous function allows for the values from the promises to be used in some sort of calculation

Sources:
[Promise Tutorial](https://www.freecodecamp.org/news/how-to-write-a-javascript-promise-4ed8d44292b8/)

[Promise Explanation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

[How to use Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)

## Lambda Functions | Anonymous Functions | Arrow Functions

All of these are the same, just different names. I'll be using the term anonymous function for the rest of this description

Anonymous functions are a type of function declared like this:

```
const <function name> = (<parameters>) => operation;
```

can also have curly brackets surrounding operation, not needed though

These are very similar to standard functions, with simpler notation. however, you can combine them with Promises much easier than you can with functions, essentially making one time use functions with the values of a promise


Sources:
[Brief explanation from w3schools](https://www.w3schools.com/Js/js_arrow_function.asp)

Textbook pages 45 & 46


## Extra sources that don't fit any other section
[How to read command line inputs 1](https://attacomsian.com/blog/nodejs-read-input-from-cli)

[How to read command line inputs 2](https://nodejs.dev/learn/accept-input-from-the-command-line-in-nodejs)

console.log() came from Eloquent JavaScript page 15

## Idea Map Sources
### Syntax & Semantics

https://javascript.info/intro 

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference 

### Under the Hood

https://javascript.info/intro 

https://developer.mozilla.org/en-US/docs/Web/JavaScript/ReferenceJavascript  

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management 

https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Client-side_storage 

https://felixgerschau.com/javascript-memory-management/ 

https://www.geeksforgeeks.org/call-by-value-vs-call-by-reference-in-javascript/ 

https://www.w3docs.com/learn-javascript/garbage-collection.html 

https://www.javascriptinstitute.org/javascript-tutorial/history-of-javascript/ 

https://www.w3schools.in/javascript-tutorial/history-of-javascript/ 

https://developer.mozilla.org/en-US/docs/Web/JavaScript/About_JavaScript 

### Data structures and libraries
https://www.educative.io/blog/javascript-data-structures 

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures 

https://www.educba.com/javascript-vs-node-dot-js/ 

### Supported Paradigms

https://ageek.dev/js-paradigms 

https://developer.mozilla.org/en-US/docs/Web/JavaScript/About_JavaScript 



