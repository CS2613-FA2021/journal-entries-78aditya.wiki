MATLAB (Matrix Laboratory) is a high level programming language used for visualization, programming and digital computing. 
# Syntax and Semantics

## Variables
In MATLAB, every variable is an array or a matrix. Different data types include numeric (integer and float), characters and strings, tables, structures, cell arrays. To define a function, the variable type does not have to be mentioned. 
````
word = 'Hello'
````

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
````
### 2) for Loop
````
for i=1:20
    disp(i);
end
````
## Defining Functions:

Functions in MATLAB must be defined at the end of the script. It is declared with the **function** keyword followed by the name of the variable that will be returned by the function. The return variable's name is followed by the name of the function and the arguments enclosed in parentheses. A simple example is given below.

````
function answer = multiply(a,b)
    answer = a*b;
end
````

## Graphs
Different types of graphs such as bar graphs, pie charts, scatter plots can be created in MATLAB.
````
y = [100 200 300 400];
bar(y); %creates a bar graph
xlabel('x'); %labels the x-axis
ylabel('y'); %labels the y-axis
Title('Bar Graph'); %title of the graph
x = [200 300 400 500];
scatter(x,y); %creates a scatter plot
pie(y); %creates a pie chart
````

# Data Structures and Libraries
## Vectors
Vectors refer to one dimensional arrays. They either have one row or one column. Vectors with one row are called row vectors and vectors with one column are called column vectors.

## Cell Arrays 
These are special types of arrays that store data in cells. They can contain a list of text, numbers, arrays or combinations of everything. The contents of a cell array can be accessed by enclosing the index number in curly braces **{}**.
````
cellArr = {"hello",1}
````
## Matrices 
Matrices are the most basic data structures in MATLAB. They are a two dimensional array in which the elements are arranged in rows and columns. 
````
matrixA = [1 2 3 4; 2 3 4 5] %creates a matrix with 2 rows and 4 columns with each row separated by the colon
````


## Structures 
Structures arrays are similar to dictionaries from python. They have a field and value pair.

````
array = struct('n1',1,'n2',2);
````
## Libraries
Some of the popular MATLAB libraries include matlab-spec, language-matlab-octave and seawater. MATLAB also supports downloading and implementing new add-ons such as Curve Fitting Tool which can be useful. 

# Supported Paradigms
MATLAB is a multi paradigm language that follows functional, object-oriented, procedural programming and imperative programming.

## Functional Programming 
It is a programming paradigm where programs are written by applying and composing functions. Functions mimic data types which means that they can be bound to names, passed as arguments for other functions, returned from another function.

##Object-Oriented programming 
MATLAB supports object-oriented programming. Functions and variables can be defined in classes. It works similarly as it does in Java and C++. 

## Procedural Programming 
It is a programming paradigm where a program follows a sequence of instructions that are to be executed in a specific order. The sequence of instructions are called procedures and these procedures can be called at any time during the execution of the program.

## Imperative Programming
Imperative Programming uses a sequence of statements so that the program's state can be modified through variables. Since MATLAB is primarily imperative, it focuses on how a program operates rather than what it does.

# Under The Hood

## Semicolons
Semicolons are used very differently in MATLAB as compared to other languages. It can be used to signify the end of a code line. However, it is not necessary. If a semicolon is not added at the end of the variable declaration, the command displays the value of the variable when the program is run.

## Memory Management
MATLAB works with memory chunks that have a fixed size. This is usually efficient and does not cause many problems. MATLAB stores array data and dimensions in memory block called the **header"". If elements are added to an array, a new code block is found to contiguously store the array and the original contents are copied to the new memory block after the old block is freed. Removing elements shrinks the block the array is already present in.

## Vectorization
One of the core concepts of MATLAB is vectorization. Vectorization refers to expressing loops in the form of matrix indices and writing things in a single command in terms of basic matrix or vector operations rather than using loops.

## MATLAB IDE
MATLAB is usually used within it's own IDE because of the extensive amounts of features available. Since it's an interpreted language, I found the IDE similar to the one used in Racket but MATLAB usually takes a lot more time to run programs as compared to other languages, 

## Final thoughts and Insight
MATLAB turned out to be very different from any other programming language I have learned so far. I found that it is used for different things such as graphing and visualization of data unlike most of the other programming languages. While I liked the language, I don't think I will use it again in the future. I think MATLAB would be a great language for beginners too since a programming background isn't necessary.

# References
* https://www.mathworks.com/company/newsletters/articles/new-functions-for-vectorizing-operations-on-any-data-type.html
* https://www.mathworks.com/help/matlab/creating_plots/using-high-level-plotting-functions.htmlhttps://en.wikipedia.org/wiki/MATLAB
*https://www.mathworks.com/support/search.html?q=operators&page=1
* https://www.tutorialspoint.com/matlab/matlab_variables.htm
* https://www.tutorialspoint.com/matlab/matlab_syntax.htm













