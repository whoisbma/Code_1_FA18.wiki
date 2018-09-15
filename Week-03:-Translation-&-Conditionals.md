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

#### More Variables

* important variable types: int, float, boolean, String
* less important variable types: char, double, short, long
* string concatenation: "adding" strings together
* escape characters: `\n` `\t`

Scope: usually defined by brackets { }
* if you define something in local scope, ONLY that scope has access to it.
* if you define something in global scope, all other scopes can see it.

Defining Variables: create a new variable of some specific type.
* `int myNum;`
* `String myStr;

Assigning Variables - set the value of an existing variable.
- `myNum = 10;`
- `myStr = "Hello";`

You can define and assign in the same line of code: `int myNum = 100;`

If you don't, Processing does default assignment to number and boolean variables that haven't been assigned values.

#### Non-Void Functions

There are two ways to write functions - 
1. functions that just do something (side effects) inside its scope.
2. functions that give back (_return_) a value.

```
void doSomething() {
  println("I'm a side effect!");
}
```

vs.

```
int returnSomething() {
  println("I give back a value!");
  return 1;
}
```

#### Coordinate System Translation

* `translate(x, y)` moves the whole coordinate system. x, y becomes the new 0, 0.
* `pushMatrix()` - telling computer to remember the current coordinate translation. 
* `popMatrix()` - restores the last remembered coordinate translation (every pushMatrix needs a corresponding popMatrix and you can 'nest' matrix pushes and pops inside one another)

#### Conditionals

* if (checks a condition), 
* else if (checks a subsequent condition - can have as many as you like), 
* else (if no conditions are met)

A simple example and how it might look in code:

```
// question: should i take an umbrella to work today?
// - if its raining, i should take an umbrella.
// - or, if it looks cloudy, i should an umbrella.
// - otherwise, don't take an umbrella. 

if (isRaining == true || looksCloudy == true) {
  takeUmbrella();
  goToWork();
} else {
  goToWork();
}
```

* `=` --> "assignment operator"
* `==` --> "comparison operator"
* `!=` not equals
* `!` not
* `>` greater than
* `<` less than
* `>=` greater than or equal to
* `<=` less than or equal to
* `&&` AND operator 
* `||` OR operator

Note - `if (isRaining)` is the same as `if (isRaining == true)` and `if (!isRaining)` is the same as `if (isRaining != true)`

### Reading

Read Chapter 3 of FORM + CODE, found [here](https://github.com/whoisbma/Code_1_FA18/blob/master/readings/FORM%2BCODE%203.pdf) and post to the discussion board in class.

Check out the example code in this repo, here: [https://github.com/whoisbma/Code_1_FA18/tree/master/week-03](https://github.com/whoisbma/Code_1_FA18/tree/master/week-03), or download it all by pressing the Clone or Download button on the right side of the main page for the repo here: [https://github.com/whoisbma/Code_1_FA18](https://github.com/whoisbma/Code_1_FA18), then pressing Download Zip.

### Watching

Check out the following Dan Shiffman videos: [https://youtu.be/wsI6N9hfW7E](https://youtu.be/wsI6N9hfW7E)

### Homework

There are three parts to the homework:

#### 1- Conditional Flow Diagram and Pseudocode

Create a conditional flow chart based on anything you like (be creative please). Then write pseudocode for how it would be represented in code. Paste the image into your canvas submission area.

Here's the example I showed in class:

![https://github.com/whoisbma/Code_1_FA17/blob/master/misc/conditional%20flow%20diagram.jpg?raw=true](https://github.com/whoisbma/Code_1_FA17/blob/master/misc/conditional%20flow%20diagram.jpg?raw=true)

#### 2- Repeating Pattern with translation and rotation

For this part of the homework, create a gist with your new Github account at [gist.github.com](gist.github.com) and post a link to it in the Canvas submission field. 

Create a unique pattern or composition by drawing one or more shapes moving around the screen. It should use `translate()` to manage its position and rotation. Experiment with using nested translations to have multiple objects with their own or inherited coordinate systems.

It should also use conditionals to control its movement - for example, it could behave like the one we did in class, moving right until it goes off the screen, then back left and down. Try other types of behaviors.

![https://raw.githubusercontent.com/whoisbma/Code_1_FA17/master/misc/patterns0.png](https://raw.githubusercontent.com/whoisbma/Code_1_FA17/master/misc/patterns0.png)

Try playing with colors and shape sizes that are affected by different sorts of parameters. The goal is to have something visually interesting! 

#### 3 - Function Practice

In another gist link posted to Canvas, write functions that do the following:

* Write a function that checks to see if the number given as an argument is greater than 10, then returns true or false. 
* Write a function that concatenates two Strings given as arguments together, then returns the result. 
* Write a function that returns the squared value of an argument number.