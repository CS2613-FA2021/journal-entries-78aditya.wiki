# Syntax and Semantics

Racket's syntax includes datatypes such as numbers, strings, binary, octal, byte and byte strings, boolean etc. 

Definition:

# Supported Paradigms
## Functional Programming
Racket is a programming language that is mainly functional. Functional programming is a paradigm in which programs have pure functions. Pure functions take data to process that data to get results and return the same result for the input every time.

Racket is mainly a functional programming language but Racket supports imperative and object oriented programming too.


Object Oriented Programming
Racket supports object oriented programming because it has classes where functions and variables can be defined. Racket supports inheritance as well which means that child classes can inherit functions from parent classes.


Arithmetic Operators: 
Addition: +
Subtraction:-
Multiplication: *
Division: /
Exponentiation: expt
Absolute Value: abs

Defining variables in racket:
To define a variable in racket, write the keyword define followed by variable name and then value enclosed by brackets.
(define x 10) 

To define a function in racket:
define can be used:
(define (multiply x y) (* x y))

lambda can be used. 
Example: ((lambda (a b) (* a b) 3 4) ;

Racket uses malloc and allocation functions that are provided by a garbage collector. Racket CGC uses a conservative garbage Collector that recognizes pointers at the beginning of allocated objects. Racket 3m uses a precise garbage collector that moves objects during collection.

2 types of conditional statements:

Racket is a scripting language which means that it is interpreted at the runtime. An added added of interpreted languages is that they are easy to test and debug. The biggest disadvantage of scripting languages is that they are slower than languages like C++.



1. (if (test expression) (statement to be executed if true) (statement to be executed if false))
Example: (if (> 5 1) "5 is greater" "1 is greater")

2. (cond
   [(positive? -3) (error "doesn't get here")]
   [(zero? -2) (error "doesn't get here, either")]
   [(positive? 2) 'here])


