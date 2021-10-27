# Syntax and Semantics
## Literals and Variables
JavaScript syntax allows the definition of two types of values: **Literals** which are fixed values and **Variables** which are variable values. Variables are used to store data values and to declare variables, the keywords **var**, **let** and **const** are used. **var** and **let** are JavaScript keywords. Right after declaration, the variable has no value (or the value of **undefined**). You can also declare many variables in one statement. All JavaScript variables must be given unique names called identifiers that shouldn't include JavaScript keywords. **const** and **let** provides only Block Scope (the variables declared using them can be accessed only inside a block) while **var** provides Global Scope (the variables can be accessed outside the block). A **const** value cannot be reassigned and must be declared a value when it is declared. **let** variables cannot be redeclared while **const** variables cannot be reassigned.

An example on how to declare variables in JavaScript is shown below.

````
let x;
var y;

x = 1;
y = 2;
````

## Operators
Arithmetic Operators such as +, -, *, / can be used in JavaScript to compute values. To declare variables as shown in the section above, the assignment operator, **=** is used. If you add Strings, they will be concatenated. The following table describes the operators in JavaScript and their functions.

Operator | Description
-------- | -----------
+|Addition
-|Subtraction
*|Multiplication
**|Exponentiation  
/|Division
%|Modulus(Remainder)
++|Increment
--|Decrement       

Example:
````
let x;
x = (4*6) + 5;
````
## Functions
A function is a block of code that performs a particular task.The keyword **function** is used to define a function followed by the name of the function and parentheses **()** inside which the parameter names are separated by commas. The block of code to be executed is placed between the curly braces. An example of a function that returns the sum of 2 numbers is given below.
````
function addNumbers(x,y){
    return x+y;
}
````
A function can be called when an event occurs, when it is invoked by the JavaScript code or automatically (self invoked). JavaScript will return to execute the code after the function call once the block of code in the function is executed. Functions sometimes compute a return value which is sent back to the caller of the function.
The main advantage of functions is that the block of code can be reused multiple times. Variables defined inside a JavaScript function are local and cannot be accessed outside the function code block.
 ````
//x cannot be accessed here
function funcDef(){
let x = 2;
}
//x cannot be accessed here
````
(Week3)
## Conditional Statements
Conditional statements are executed in JavaScript as follows:
1. **if** is used to execute a code block if condition is true.
2. **else** is used after an **if** block to specify the block of code that is to be executed if the previous condition is false.
3. **else if** is used after an **if** block to specify the block of code that is to be executed if the previous condition is false and another condition is to be checked before executing a code block.
4. **switch** is used to specify alternate blocks of code to be executed.
````
if(condition1){
    \\code block to be executed if condition1 is true
}
else if (condition2){
    \\code block to be executed if the condition1 is false and condition2 is true
}
else{
    \\code block to be executed if condition1 and condition2 are false
}
````
## Loops 
Different types of loops in JavaScript include:
**for**, **for/in**, **for/of**, **while**, **do/while**

### For Loop
````
for(statement1; statement2; statement3){
//code block to be executed
}
````
Statement 1 is executed once at the beginning of the for loop.
Statement 2 is checked each time before executing the loop again. If the statement is false, the loop doesn't execute again.
Statement 3 is executed once each time after the execution of the loop.
### While Loop
````
while(condition){
//code block to be executed
}
````
The condition is checked each time before executing the loop again and if the condition is false the loop doesn't execute again.
## Arrow Functions
Arrow functions help in writing smaller function syntax. An example of a normal one line function is given below:
````
function display(a){
    return a;
}
````
The above function can be written as:
````
let display = (a) =>{
    return a;
}
````
Since the above function has only one statement that returns a value, it can be further simplified as:
````
let display = a => a;
````
Note that the parentheses have been removed as well since there is only one parameter.

Also note that in arrow functions, the handling of **this** operator is different. In a normal function, **this** refers to the object that called the function but in arrow functions, it refers to the object that defined the arrow function.



(Week 2)
# Data Structures and Libraries
JavaScript Data Types are dynamic which means that the same variables can hold different data types. 

````
let x;
x = 10;
x = "Word";
````
## Strings
Strings are a series of characters and are written with quotes. Single or double quotes can be used.
````
let car1 = "Toyota 'Camry'";
````
## Numbers
JavaScript has only one type of number and can be written with or without decimals. Very big or small numbers can be written with exponential notation.
````
let x = 2.11;
let y = 5;
let w = 45e6 //45000000
let z = 45e-6 //0.000045
````
## Boolean
JavaScript boolean variables can have a **true** or **false** value.
````
let x = 1;
let y = 3;
let z = 4;
(x+y == z); //true
(x-y == z); //false
````
## Arrays
Values of JavaScript arrays are written within square brackets and are separated by commas.

````
const courses = ["CS2613","CS1303","CS2043","ECE2214","ECE2215","ECE2701","ECE2021"];
````
In the above example, courses[0] returns "CS2613" and courses[1] returns "CS1303". The **length** function returns the number of elements in the array.

## Objects
Objects, unlike arrays, are written with curly braces and are written as **name:value** pairs separated by commas. Example:
````
const car = {make:"Toyota", model:"Camry", year:"2021", colour = "black"};
````

## Classes
The keyword **class** is used to create a class in JavaScript and the keyword **constructor** is used to declare the class constructor. Class functions can be created in the same way normal functions are created in JavaScript. Example:
````
class Person{
    constructor(name,age){
        this.name = name;
        this.age = age;
    }
    displayDetails(){
        return this.name + " " + this.name;
    }
````
The following example shows how to create a class object.
````
let person1 = new person("Jake",27);
let person2 = new person("Jacob",29);
````
# Supported Paradigms
JavaScript is a multi-paradigm programming language. It supports Functional, Object Oriented programming with Prototypical Inheritance and Procedural programming.

## Object Oriented Programming
JavaScript is not a class based object oriented language but it has other ways of using Object Oriented Programming.

### Prototypical Inheritance
Prototypical Inheritance refers to the ability to access the properties of an object from another object instead of classes. JavaScript prototype is used to add new methods and properties to an object constructor that already exists. To inherit the methods and variables from a parent class, the keyword **extends** is used. The keyword **super** is used to call the parent methods or constructor.
Consider the following parent class:
````
class Person{
    constructor(name,age){
        this.name = name;
        this.age = age;
    }
    displayDetails(){
        return this.name + " " + this.name;
    }
````
The following class represents a child class of the parent class shown above.
````
class Kid extends Person{
    constructor(name,age){
        super(name,age);
    }
    displayDetails(){
        return super.displayDetails() + " MINOR";
    }
````
## Functional Programming
Functional Programming refers to constructing code using functions, which take in inputs called arguments and sometimes return outputs. Functional programming makes use of lambda expressions to create functions. Class methods also don't have to declared in JavaScript unlike other programming languages.

## Procedural Programming
Procedural Programming uses a structured approach to code the program. The program is broken down to sequences of instructions to be executed by the computer in order.

# Under the Hood
## Scripting
JavaScript is a scripting language although it can be used both for scripting and programming. The fact that it is scripted means that it is compiled and not interpreted. The biggest disadvantage of this is the speed although it is not noticeable unless it's a very large project.
## Dynamically Typed
JavaScript is also a dynamically typed language meaning that variables do not have to be explicitly declared. And when these variables are declared, the JavaScript engine will handle the memory assignment and it frees the memory when they are no longer used. 
## Semicolons in JavaScript
JavaScript requires semicolons but the JavaScript parser adds them automatically during the parsing of the source code.
## Web Development
JavaScript is mainly used for web development along with HTML and CSS. HTML provides the basic site structure, CSS controls the layout and presentation of the website while JavaScript controls the behaviour of different elements.
## Asynchronous Programming in JavaScript
Asynchronous programming allows code to be executed immediately while synchronous code is executed in order and blocks further execution of remaining code until current one is finished. JavaScript makes use of asynchronous programming through async functions and promises.



# References
* https://www.w3schools.com/js/
* https://javascript.plainenglish.io/what-are-javascript-programming-paradigms-3ef0f576dfdb
* https://academind.com/tutorials/functional-vs-oop-vs-procedural
* https://javascript.plainenglish.io/what-are-javascript-programming-paradigms-3ef0f576dfdb
* https://eloquentjavascript.net/
* https://www.geeksforgeeks.org/synchronous-and-asynchronous-in-javascript/






