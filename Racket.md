
![Racket logo, taken from the racket-lang.org website](https://racket-lang.org/img/racket-logo.svg)


## What is Racket

### A brief overview

### What's unique

Rackets syntax is incredibly unique when compared to any programming language I've seen before, though it seems to be based on the Lisp family of languages, though I don't know enough or anything really about Lisp to compare it to Lisp.

[Racket basic explanation](https://www.cleverism.com/skills-and-tools/racket/)



### Why use it

### Supported Paradigms

## Racket Data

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

