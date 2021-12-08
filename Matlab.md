# Matlab

### What is Matlab


Matlab is a very unique programming language as it was never really intended to be a programming language in the first place, it was originally just a matrix calculator built in fortran, a functionality that it is still very good at.

[History of MATLAB 1](https://www.mathworks.com/company/newsletters/articles/a-brief-history-of-matlab.html)
[History of MATLAB 2](https://www.mathworks.com/company/newsletters/articles/the-origins-of-matlab.html)

Its primarily used as a scripting language, though you can also run code in its command prompt similarly to Python.
[Scripts & MATLAB](https://www.mathworks.com/company/newsletters/articles/a-brief-history-of-matlab.html)

Fun fact: Semicolons are not required, and any code without one will output the result to the command prompt
(I have no source, just did it by accident enough :) )

### Supported paradigms

I've always considered Matlab as primarily a functional programming language that can also be used imperatively.

Though through research, I've noticed that it can also be used as a OOP, but it seems like a bad idea to do at least to me as the syntax to make a class and methods look and feels overtly complicated for no inherent reason. [OOP info](https://www.mathworks.com/company/newsletters/articles/introduction-to-object-oriented-programming-in-matlab.html)

[Paradigms in general](https://cs.lmu.edu/~ray/notes/paradigms/)

### how it works under the hood

Matlab has dynamic memory allocation for data structures that are not set in size (i.e arrays and tables), it does this by constantly moving where the structure is stored in data and replacing the reference to the structure with where it is currently stored

Matlab weirdly handles function parameters, it copies the reference, like Java or Python, but if it manipulated, the reference is replaced by a copy and that is manipulated instead, so you can't manipulate the value of the reference outside the function. This effectivly makes Matlab pass by value, while passing by reference.

Matlab is primarily a scripting language as I mentioned above, but it does have a compiler so it can be both. It also has specific functions and has the ability to be used from inside programs run in other languages such as Java and C

Matlab has garbage collection for objects for when they are de-referenced

[Other Languages 1](https://www.mathworks.com/help/matlab/matlab-engine-api-for-java.html)

[Other Languages 2](https://www.mathworks.com/products/matlab/matlab-and-other-programming-languages.html)

[Garbage collection](https://www.mathworks.com/help/matlab/matlab_oop/handle-class-destructors.html#btavjj2-1)

[Memory Allocation](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html)

[Function Pass by](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html#HowMATLABAllocatesMemoryExample-3)

## Datatypes

Matlab has dynamic datatype declarations, and two primary data types, numeric, and char & string. 

### Numeric

There are two main types of numeric datatypes, integers, and doubles.

doubles are the default numeric datatype, and are the same as the standard doubles in most other programing languages, ala python and JS

integers are integers, I really dont have much to add, numbers work the same as JS, Java, and python.


### Char & Strings

These store text, chars storing 1 character, Strings are arrays of characters, 

usual functions for strings occur in here

> append(String1, String2) || Combines two Strings 
>
> erase(String, ToRemove) || Removes the ToRemove value from the String
>
> size(String) || Returns the size of the string array


## Functions

Matlab supports functional programming, allowing you to create custom functions using the 

>function returnVal = funcName(parameters)
>    functionBody
>end

These functions can be put before or after the main body of code, I prefer after

You can also create functions in a seperate file and import them using the import function
[import](https://www.mathworks.com/help/matlab/ref/import.html)

## Data Storage

Matlab has numerous ways for allowing users to store the data it creates, but the three I find most useful are tables, arrays, and structures

### structures

Structures in Matlab are most similar to structures in C, where you create an object that can store multiple variables.

```
struct.x = 5;
struct.y = 6;

disp(struct.x * struct.y);

```

There is no limitation as far as I know for what you can store within a structure, including but not limited to 

```
struct.g = "Apple" %Strings
struct.s = struct %a copy of itself (does not include the copy ie not infinite)
struct.a = [1 5 "Apple"] %an array of mixed variables
```

[structures](https://www.mathworks.com/help/matlab/ref/struct.html?s_tid=doc_ta)
[struct arrays vs cell arrays](https://www.mathworks.com/help/matlab/matlab_prog/cell-vs-struct-arrays.html)

### Tables

Tables are data structures that store multivariable values.

Generally is created using the functions table() or readtable(file, extra options)

To access values from a table, use table{valueIndex, varIndex}

[Tables](https://www.mathworks.com/help/matlab/tables.html)

### Arrays, Vectors, and matrices

All of these are effectively the same, vectors are 2d arrays, matrices are 3d arrays

Arrays are data structures that hold one datatype in cells, that can be indexed into and manipulated, they can be of any size and are denoted as (rows, columns), with vectors columns value always being 1. 

Matlab arrays are unique in the sense that it starts indexing at 1 rather than 0 as more conventional languages do

To concantenate arrays in Matlab do

```
newArr = [arr1 arr2];
```

[Arrays](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html)

## Graphs

Matlab has inbuilt plotting of multiple types of graphs, including but not limited to 

> regular line -> plot()
>
> graphs but multiple -> subplot()
>
> scatter plot -> scatter()
>
> 3d surface plot (looks like the MATLAB logo) -> surf()
>
> 3d mesh plot -> mesh

These are the main ones for plotting 2d and 3d data, but there are many more listed [here](https://www.mathworks.com/help/matlab/creating_plots/types-of-matlab-plots.html)

Other useful plot functions are
>legend() | used to create a legend on the graph [legend link](https://www.mathworks.com/help/matlab/ref/legend.html?s_tid=doc_ta)
>
>xlabel() & ylabel() | used to label x & y axises [xlabel link](https://www.mathworks.com/help/matlab/ref/xlabel.html?s_tid=doc_ta)
>
>title() | used to create the graphs title [title link](https://www.mathworks.com/help/matlab/ref/title.html?searchHighlight=title&s_tid=srchtitle_title_1)
>
>hold on & hold off |allows for multiple plots on the same graph [hold link](https://www.mathworks.com/help/matlab/ref/hold.html?s_tid=doc_ta)



### Plot

plot is the quintessential Matlab graph, it takes two arrays of data, or a table with specific variables mentioned, and plots them.

To do this, use plot(x, y, additional conditions) or plot(table, var1, var2)

This results in a graph like this 

![Full credits to matlab](https://www.mathworks.com/help/examples/graphics/win64/CreateLinePlotExample_01.png)

[image source](https://www.mathworks.com/help/matlab/ref/plot.html)

[Plot source](https://www.mathworks.com/help/matlab/ref/plot.html)

### Scatter

creating a scatter graph is essentially the same as with plot, but the graph is a scatter plot.

It can also be combined with fit to create a line of best fit between the x and y values of the scatter plot.

```
fitLine = fit(x, y, 'type of fit');
plot(fitLine, x, y);
```

[scatter info](https://www.mathworks.com/help/matlab/ref/scatter.html)

[fit info](https://www.mathworks.com/help/curvefit/fit.html)
### Surf

Surf emulates plot in functionality, taking a matrix of any size, or 3 input vectors, and plotting them in 3d

To do this use surf(matrix)

![Full credits to matlab](https://www.mathworks.com/help/examples/graphics/win64/SurfacePlotWithTrueColorsExample_01.png)

[image source](https://www.mathworks.com/help/matlab/ref/surf.html)

[Surf source](https://www.mathworks.com/help/matlab/ref/surf.html)

## Loops

I primarily use while loops, to format a while loop use
```
while(condition)
    body of the loop
end

```
Combine this with an iterator, such as using i = 1; and the condition being i <= 6 with i = i+1; being inside the loop

```
i = 1;
while(i < 6)
    i = i+1;
end
```
A loop is created that loops 4 times total

You can also use for loops to more easily write that you are covering a certain range of values
ex.

```
for i = 1:5

end
```
does effectively the same thing as the while loop above it