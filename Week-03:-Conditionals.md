### Topics

* Github account setup, posting gists, terminal review
* Additional variable types
* Non-void functions
* Function scope
* Canvas translation, rotation, scaling
* Conditional diagrams
* Boolean logic, logical operators, if, else, else if
* Drawing repeating patterns with conditionals

### Review 

variables types:
- integer (int)  
- float
- boolean (bool)
- String

less important: 
- character (char)
- double, short, long

string concatenation
escape characters \n \t

scope - how does {} influence the existence of variables?
if you define something in local scope, ONLY that scope has access to it.
if you define something in global scope, all other scopes can see it.

variable definition - saying to the computer "create a new variable of some type."
int myNum;
int myNum2 = 100;

variable assigning - computer, please set the value of a variable to something
myNum = 10;
myNum2 = -10;

processing does default assignment to variables that haven't been explicitly defined.

Function Returns
y = f(x)
side effect

2 ways to write functions - 
1 - functions that just do something (side effects)
2 - functions that give back a value.

coding style
- indentation
- variable naming conventions (camelCase)
int myNum; 
String myStr;