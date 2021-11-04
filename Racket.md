
![Racket logo, taken from the racket-lang.org website](https://racket-lang.org/img/racket-logo.svg)


## What is Racket

### A brief overview

### What's unique

Rackets syntax is incredibly unique when compared to any programming language I've seen before, though it seems to be based on the Lisp family of languages, though I don't know enough or anything really about Lisp to compare it to Lisp.

A language that is able to be used to create other languages within it is something that I can only find a few references to outside of racket and are either listed in wikipedia or [this one paper on meta-lisp](https://www.researchgate.net/publication/322499807_Language_Oriented_Programming_in_Meta-Lisp). This alone seems to make almost completely unique.

[Racket basic explanation](https://www.cleverism.com/skills-and-tools/racket/)



### Why use it

### Supported Paradigms

Racket is a programming language that contains a paradigm that is nearly unique to just it, being language orientated programming, though it can also be used for OOP and functional programming just as well.


## Racket Data

Racket has 3 main datatypes, number, char/string, and boolean, alongside a slightly ludicrous amount of ways to store data types that are also counted as a data type, none of which I will be talking about here, including but not limited to byte strings, lists, vectors, arrays, boxes, hast tables and sets.

[List of datatypes in racket](https://docs.racket-lang.org/reference/data.html)

Numbers are obvious, they are just numbers, int, double, float, long, none of those matter, they are all just number ... _however_ racket numbers are not just real numbers, they are also imaginary numbers, with the functions (real-part x) and (imaginary-part x) giving the real and imaginary parts of x.

[Numbers](https://beautifulracket.com/explainer/numbers.html)



## Racket Declarations

## Racket Functions

## Racket Lists

A list is rackets version of an array

To make a list
```
("Apple" "Bananna" "Carrot")
```
This will be interpreted as code though

To make a list to use as data
```
(list "Apple" "Bananna" "Carrot")
```

A type of list is a datum, made using a quote, the difference being that the data within a datumis evaluated as an expression

To make a quote
```
`("Apple" "Bananna" "Carrot")
```

Source:
[Beautiful Racket](https://beautifulracket.com/explainer/lists.html)


## Racket Conditionals

## Racket Recursion

Recursion is a key piece to using Racket properly alongside a list, To make a recursive function using a list as a input parameter:

> use the first value of the list using first <list_name>
>
> recall the function with the input rest <list_name> to recur
>
> use conditionals (shown above) to check for the base case of the recursion

## Racket Loops 

