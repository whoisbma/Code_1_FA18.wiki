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
- if you define something in local scope, ONLY that scope has access to it.
- if you define something in global scope, all other scopes can see it.

variable definition - saying to the computer "create a new variable of some type."
- `int myNum;`
- `int myNum2 = 100;`

variable assigning - computer, please set the value of a variable to something
- `myNum = 10;`
- `myNum2 = -10;`

processing does default assignment to variables that haven't been explicitly defined.

Function Returns
- y = f(x)
- side effect

2 ways to write functions - 
- functions that just do something (side effects)
- functions that give back a value.

coding style
- indentation
- variable naming conventions (camelCase) 

translate(x, y) moves the whole coordinate system. x, y becomes the new 0, 0.

pushMatrix() - telling computer to remember the current coordinate translation. 

popMatrix() - restores the last remembered coordinate translation

every pushMatrix needs a corresponding popMatrix and you can 'nest' matrix pushes and pops inside one another

conditionals

if something? then something else. otherwise, ...

question: should i take an umbrella to work today?
- if its raining, i should take an umbrella.
- if weather app says its going to rain, take an umbrella.
- if it looks cloudy and gloomy, i should an umbrella.
- otherwise, don't take an umbrella. 

boolean isRaining = false;

```
if (isRaining == true) {
  takeUmbrella();
  goToWork();
} else {
  goToWork();
}
```

- "if" section of the conditional- only runs if the statement resolves to true.
- "else" section of the conditional - only runs if the statement resolves to false.


- = --> "assignment operator"
- == --> "comparison operator"
- != not equals
- !


`if (!isRaining)` same as `if (isRaining != true)`

`if (isRaining)` same as `if (isRaining == true)`

- > greater than
- < less than
- >= greater than or equal to
- <= less than or equal to
- && AND operator 
- || OR operator

- if (checks a condition), 
- else if (checks a subsequent condition), 
- else (if no conditions are met)
