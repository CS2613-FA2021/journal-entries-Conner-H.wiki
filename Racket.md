
![Racket logo, taken from the racket-lang.org website](https://racket-lang.org/img/racket-logo.svg)


## What is Racket

Racket is a part of the Lisp/Scheme family of programming languages, mostly notable for being a programming language with language orientated programming being integrated into it. It was started as an open source project in the 90's and declared itself a distinct programing language from Scheme, which it was built off of in 2010. Note that racket is neither just interpreted, like JS or python, or compiled, like Java or C, but can be set up to execute in multiple ways, one of the ways of compiling is the default though.

[Racket docs - compilation](https://docs.racket-lang.org/reference/compiler.html)
[Racket History](https://felleisen.org/matthias/manifesto/Racket__Historically_Speaking.html)
[Racket language orientated](https://felleisen.org/matthias/manifesto/sec_pl-pl.html)

### What's unique

Rackets syntax is incredibly unique when compared to any programming language I've seen before, though it seems to be based on the Lisp family of languages, though I don't know enough or anything really about Lisp to compare it to Lisp.

A language that is able to be used to create other languages within it is something that I can only find a few references to outside of racket and are either listed in Wikipedia or [this one paper on meta-lisp](https://www.researchgate.net/publication/322499807_Language_Oriented_Programming_in_Meta-Lisp). This alone seems to make almost completely unique.

It just feels different to use compared to any other language I used before that I'm finding it hard to explain in more detail what makes it unique other than to say nearly all of it. It has similar data types, can make functions, and has a garbage collector, making it similar to JS, Python and Java in that way, but I feel like that's where the similarities really end.

[Racket basic explanation](https://www.cleverism.com/skills-and-tools/racket/)

[racket docs – Language Model – Evaluation Model – Garbage Collection](https://docs.racket-lang.org/reference/eval-model.html#%28part._gc-model%29)

### Why use it

This is the section I have least defined, because racket at its core is very niche, as using the numbers found in beautiful racket, it makes up less than 0.05% of projects on git-hub. This doesn't mean it doesn't have uses though, as the ability to make programming languages in it easily gives it a strong niche, just one that is not often used. Otherwise, its main uses seems to be academic in studying programing languages.

[A class that explains why it uses racket](https://www.cs.uni.edu/~wallingf/teaching/cs3540/resources/scheme-faq.html)

[where I got the numbers from](https://beautifulracket.com/appendix/why-racket-why-lisp.html)

### Supported Paradigms

Racket is a programming language that contains a paradigm that is nearly unique to just it, being language orientated programming, though it can also be used for OOP and functional programming just as well.

### My opinion

I think that racket is a good thing to learn, if purely to be introduced to a new family of programming languages. it also broadens my horizons on what a programming language is beyond looking at the more _"traditional"_ languages. It has its uses, and can be a useful tool that I can see myself using again if I need to make a fairly simple program that either needs to use its own scripts, or to do recursion, as I did find that increadibly simple to use in Racket compared to most other languages I've learned.

## Racket Data

Racket has 3 main datatypes, number, char/string, and boolean, alongside a slightly ludicrous amount of ways to store data types that are also counted as a data type, none of which I will be talking about here, including but not limited to byte strings, lists, vectors, arrays, boxes, hast tables and sets.

[List of datatypes in racket](https://docs.racket-lang.org/reference/data.html)

Numbers are obvious, they are just numbers, int, double, float, long, none of those matter, they are all just number ... _however_ racket numbers are not just real numbers, they are also imaginary numbers, with the functions (real-part x) and (imaginary-part x) giving the real and imaginary parts of x.

[Numbers](https://beautifulracket.com/explainer/numbers.html)

Booleans are another simple datatype, where there is two values #t, which is true, and #f, which is false. These are used a lot in conditional statements

Chars are unicode characters, they can be used on their own (leading with #\ or #\u if it is printable or unprintable, or, more commonly in a string

A string is an list of chars, surrounded by a " ". 

[Booleans 1](https://docs.racket-lang.org/guide/booleans.html)

[Booleans 2](https://beautifulracket.com/explainer/booleans-and-conditionals.html)

[Chars](https://docs.racket-lang.org/guide/characters.html)

[Strings 1](https://docs.racket-lang.org/guide/strings.html)

[Strings 2](https://beautifulracket.com/explainer/stringlike-types.html)

## Racket Variable Declarations

To declare a variable in racket

```
(define var-name value)
```

Some examples
```
(define x 3)
(define y "apple")
(define z #t)

```


## Racket Functions

Racket functions are declared the same way a racket data type is

```
(define (function-name p1 p2 p3)
   (function-body)
)
```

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
Two function that are useful for manipulating lists are map and set remove

```
(map func-name list1...)
```

This applies the function func-name to all values in the input lists (if func-name took 2 parameters, x, y, then it would take and test all the values in the lists to make a new list)

```
(set-remove list val)
```

Set-remove removes all instances of val from the list

Source:

[Beautiful Racket](https://beautifulracket.com/explainer/lists.html)

[Set-remove](https://docs.racket-lang.org/reference/sets.html#%28def._%28%28lib._racket%2Fset..rkt%29._set-remove%29%29)

[map](https://docs.racket-lang.org/reference/pairs.html#(def._((lib._racket/private/map..rkt)._map)))


## Racket Conditionals
A conditional in racket creates what is effectively a if else if ... else statement

```
(cond
    [(test1? cond1 cond2) (statement if test1? returns #t)]
    [(test2? cond1) (statement if test1? returns #f and test2? returns #t)]
    [(else)(statement if test1? returns #f and test2? returns #f)])
```

Some useful tests are
* equal? - checks if two values are equal
* list? - checks if the value is a list
* empty? - checks if a list is empty, really useful for recursions
* boolean? - checks if a value is a boolean



## Racket Recursion

Recursion is a key piece to using Racket properly alongside a list, To make a recursive function using a list as a input parameter:

> use the first value of the list using first <list_name>
>
> recall the function with the input rest <list_name> to recur
>
> use conditionals (shown above) to check for the base case of the recursion


## Racket XML Functions

Racket can read and parse xml files using the xml library

Some functions that are useful

(require xml) is needed to get the functions needed to properly manipulate xml files

(require xml/path) gets the se-path functions

(open-input-file file) opens a file

(read-xml/document open-file) turns that file into an xml document

(eliminate-whitespace) eliminates whitespace from a document

(document-element xml-doc) makes the file turned into a document

(xml -> xexpr open-xml-document) turns the xml document into an xexpr that can be worked with

(se-path* '(tag) xexpr) to get the value of  the first tag from an expression

(se-path*/list '(tag) xexpr) does the same as the previous func, but gets all tags and puts them in a list

[document](https://docs.racket-lang.org/xml/index.html#%28def._%28%28lib._xml%2Fmain..rkt%29._document-element%29%29)

### Sources for functions

[open file](https://docs.racket-lang.org/reference/file-ports.html#%28def._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._open-input-file%29%29)

[read file](https://docs.racket-lang.org/xml/index.html#%28def._%28%28lib._xml%2Fmain..rkt%29._read-xml%2Fdocument%29%29)

[eliminate-whitespace](https://docs.racket-lang.org/xml/index.html#%28def._%28%28lib._xml%2Fmain..rkt%29._eliminate-whitespace%29%29)

[xml to xexpr](https://docs.racket-lang.org/xml/index.html#%28def._%28%28lib._xml%2Fmain..rkt%29._xml-~3exexpr%29%29)

[se-path](https://docs.racket-lang.org/xml/index.html#%28part._.Simple_.X-expression_.Path_.Queries%29)

## Sources I used for the idea map (only includes under the hood)

[Racket docs - compilation](https://docs.racket-lang.org/reference/compiler.html)

[racket docs – unsafe](https://docs.racket-lang.org/reference/unsafe.html#%28tech._unsafe%29)

[racket docs – debugging](https://docs.racket-lang.org/reference/debugging.html)

[main Racket Website](https://racket-lang.org/)

[random blog that talked about the history of racket that I barely used (its hard to find sources that don't link to tennis)](https://www.answersjet.com/2021/06/racket-programming-language-history-features-applications-why-should-learn.html)

[os stuff](https://docs.racket-lang.org/reference/os.html)

[mit link](https://web.mit.edu/racket_v612/amd64_ubuntu1404/racket/doc/inside/overview.html)

[creator website](https://felleisen.org/matthias/manifesto/Racket__Historically_Speaking.html)

[racket docs – Language Model – Evaluation Model – Garbage Collection](https://docs.racket-lang.org/reference/eval-model.html#%28part._gc-model%29)
