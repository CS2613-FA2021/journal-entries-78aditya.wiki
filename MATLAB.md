MATLAB (Matrix Laboratory) is a high level programming language used for visualization, programming and digital computing. In MATLAB, every variable is an array or a matrix.

# Syntax and Semantics

if a semicolon is not added at the end of the variable declaration, the command displays the value of the variable when the program is run


graphing: Different types of graphs such as bar graphs, pie charts, scatter plots can be created in MATLAB
Different data types: numeric (integer and float), characters and strings, tables, structures, cell arrays etc

## Arithmetic Operators
Addition: +

Subtraction: -

Multiplication: *

Division: /

Exponentiation: ^

Element-wise multiplication: .*

Element-wise division: ./

Element-wise exponentiation: .^

## Relational operators:
equal: == 

Not equal: ~= 

Greater than: >

Lesser than: <

Lesser than or equal to: <=

Greater than or equal to: >=

Logical Operators:

Logical AND: &

Logical OR: |

Logical AND with short circuiting: &&

Logical OR with short circuiting: ||

Logical NOT: ~

## Comments 
**%** is used for single line comments and **%{ ----- %}** is used for multi line comments

## Conditional Statements
Syntax
````
if (condition1)
   %body of the code to be executed if condition1 is true

elseif (condition2)
    %body of the code to be executed if condition1 is false and condition 2 is true

else
​    %body of the code to be executed if condition1 and condition2 are false

end  

````    

Example
````
num = 20;
if(num > 20)
    disp("The number is smaller than 20");
elseif(num < 20)
    disp("The number is lesser than 20");
else 
    disp("The number is equal to 20");
end
````
## Loops

### 1) while Loop
Example
````
i = 0;
while(i<20)
   disp(i);
   i++;
end
```
### 2) for Loop
````
for i=1:20
    disp(i);
end
````
## Defining Functions:
function answer = multiply(a,b)
    answer = a*b;
end
# Data Structures and Libraries
# Supported Paradigms
MATLAB is a multi paradigm language that follows functional, object-oriented, procedural programming.

## Functional Programming 
It is a programming paradigm where programs are written by applying and composing functions. Functions mimic data types which means that they can be bound to names, passed as arguments for other functions, returned from another function.

##Object-Oriented programming 

## Procedural Programming 
It is a programming paradigm where a program follows a sequence of instructions that are to be executed in a specific order. The sequence of instructions are called procedures and these procedures can be called at any time during the execution of the program.










