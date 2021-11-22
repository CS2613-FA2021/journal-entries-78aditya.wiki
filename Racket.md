# Syntax and Semantics
Racket is built around evaluating expressions and expressions are made up of variables, primitives, definitions and other expressions. The syntax in Racket is very different compared to most programming languages as it follows the polish notation which means that the operator is written first and then the variables.

## Variables 
Variables are initialized in Racket with the keyword **define**. Variables can be of type Numbers, strings, boolean (#t for true and #f for false), byte and byte string etc. 

````
(define x 5)
````
## Arithmetic Operators: 
Addition: +
Subtraction:-
Multiplication: *
Division: /
Exponentiation: expt
Absolute Value: abs

## Functions
Functions are defined in the same way as variables. The keyword define followed by the name of the function and the argument(s) and body of the function are written which are then enclosed by brackets.
````
(define (multiply x y) (* x y))
````
The keyword **lambda** can also be used to write functions. The function written above can be written and called using lambda in the following manner.
````
((lambda (a b) (* a b) 3 4)
````
## Comments
Unlike most languages, single line comments in racket are indicated by semi-colons. Multi line comments are indicated by **#|** and **|#**.
## Conditional Statements
Conditional statements can be written use **if** or **cond**.
Syntax for if:
````
(if (test expression) (statement to be executed if true) (statement to be executed if false))
````
Example: 
````
(if (> 5 1) "5 is greater" "1 is greater"); __5 is greater__
````
Example using **cond**
````
(cond
[(positive? -3) (error "doesn't get here")]
[(zero? -2) (error "doesn't get here, either")]
[(positive? 2) 'here]); __here__
````
## Recursion
Recursions are very important in Racket since racket is a functional programming language. Recursion is the act of the function calling itself. Recursions usually have base cases to terminate the function calls to itself. 








# Data Structures and Libraries
## Lists
The following example shows how a list can be created and some of the different functions that can be used on lists.
````
(define a (list 1 2 3 4)); creates a list of four numbers
(length (list 1 2 3 4 5))l; returns 5
(list-ref (list "apple" "banana" "orange") 1); returns banana
(append (list 1 2) (list 3 4)); returns '(1 2 3 4)
(reverse (list 1 2)); returns '(2 1)
````
## Pairs
A pair can only hold 2 values and the **car** and **cdr** procedures are used to get the first and second pair elements. Pairs once declared are constant. 

## Hash Tables
Hash tables implements mapping from key to value. Keys and values can be of any data types. Hash tables are mutable which means that they can be changed. 
```
(define ht (hash "car" 'land' "ship" 'water'))
(hash-ref ht "ship"; 'water
````
## Vectors
Vectors are an array of fixed length that contain arbitrary values. They are different from lists since they support updating elements. 

## Structure type
Structure types are user defined data structures with arbitrary number of fields. However, they can't be used with library functions since they are very distinct.

## Libraries 
Racket supports a variety of pre-included libraries which helps users avoid errors and provides them with predefined functions to make writing code easier. Some of the libraries in racket include parssing libraries, GUI libraries and network libraries.

# Supported Paradigms

Racket is mainly a functional programming language but Racket supports imperative, logic, meta, modular, object-oriented and reflective programming too. 

## Functional Programming
Racket is a programming language that is mainly functional. It's parent languages Scheme and Lisp were also Functional Programming languages. Functional programming is a paradigm in which programs have pure functions. Pure functions take data to process that data to get results and return the same result for the input every time. Racket also allows higher-order functions that take in other functions are arguments. Functional programming also follows a sequence of rules that the program follows.

## Object Oriented Programming
Racket supports object oriented programming because it has classes where functions and variables can be defined. Racket supports inheritance as well which means that child classes can inherit functions from parent classes. Object oriented programming in racket is similar to that in Java and C++.

# Under the Hood

## Memory Management
Racket allows for manual and automatic garbage collection. Racket uses malloc and allocation functions that are provided by a garbage collector. Racket CGC uses a conservative garbage Collector that recognizes pointers at the beginning of allocated objects. Racket 3m uses a precise garbage collector that moves objects during collection.

## Scripting Language 
Racket is a scripting language which means that it is interpreted at the runtime. An added advantage of interpreted languages is that they are easy to test and debug. The biggest disadvantage of scripting languages is that they are slower than languages like C++. Racket is also used as a scripting language in video game development.

## DrRacket
DrRacket is the IDE used to write Racket Code. It includes a terminal for user interaction and output, a syntax checker and debugger.

## Macros
Macros are syntactic form with an associated transformed to expand the original form into existing forms. This means that macros are an extension to the racket compiler 

## Insight
I did not like Racket much and probably would not like to use it again. However, I see why some universities opt for this language as the first year language. A programming background is not required to understand the language unlike most of the other languages. The brackets and syntax are the toughest part in racket since they make coding a lot tougher in racket than it actually is.

# References
https://www.youtube.com/watch?v=n_7drg-R-YY
https://www.youtube.com/watch?v=eeyjTatp_fI
https://docs.racket-lang.org/reference/booleans.html
https://docs.racket-lang.org/guide/performance.html?q=compiler#%28tech._c%29
https://docs.racket-lang.org/guide/macros.html#:~:text=A%20macro%20is%20a%20syntactic%20form%20with%20an,expand%20into%20a%20small%20set%20of%20core%20constructs.
https://beautifulracket.com/funstacker/
https://en.wikipedia.org/wiki/Racket_(programming_language)




