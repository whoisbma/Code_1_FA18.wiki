### Topics

* Using functions to package/encapsulate behavior
* Defining `void` functions, arguments/parameters)
* Function overloading (G, GA, RGB, RGBA)
* Terminal/command line as basic interface to the operating system
* Basic terminal/command line navigation
* Processing shortcuts, comments, indentation (command-T, command-/)

### Review

**Defining functions:** 

```
void <functionName>() {
  // function behavior goes here
}
```

**Defining functions with arguments:**

```
void <functionName>(<argument type> <argument name>) {
   // do something with <argument name> here 
}
```

**Basic Terminal commands**

* pwd - print working directory
* ls - list everything in the current directory
* cd - change directory
* cd .. - go "up" one directory
* touch - create a file (argument is filename)
* rm - remove a file
* mkdir - create a directory (folder)
* rmdir - remove the directory (folder)

### Reading

Read Chapter 2 of FORM + CODE, found [here](https://github.com/whoisbma/Code_1_FA18/blob/master/readings/FORM%2BCODE%202.pdf) and post to the discussion board in class.

Check out the example code in this repo, here: [https://github.com/whoisbma/Code_1_FA18/tree/master/week-02](https://github.com/whoisbma/Code_1_FA18/tree/master/week-02)

### Homework

The homework this week is to **create an interactive scene** using the techniques we learned in class. Post your code directly into the submission text area. As far as what encompasses a "scene" - I'll leave this up to you.

A key word here is "interactive" - this means that your program should respond to user input in some way. I suggest using mouseX and mouseY to affect something like color or position of something in your code, but have a look in the Processing reference page for more ways to get user input, like key presses.

There are a few goals to hit for this to be complete:

**Encapsulate your code into functions** - just as we made a function to encapsulate our face drawing, start to break down what the components of your scene are, and break them into separate functions. If you drew some kind of abstract landscape, maybe your functions would be `drawHorizon()`, `drawMountains()`, `drawCityScape()`. If you made a robot, maybe you would encapsulate your face into different features - `drawHead()`, `drawBody()`, etc. Maybe then you would encapsulate all of this into a single function, called `drawRobot()`.

**Parameterize your functions** - give your functions arguments. instead of just having `drawEyes()`, you might want to have the function take two arguments that position the eyes around a center x, y point - `drawEyes(200,200)`. Maybe you want even more arguments that would change the size of the eyes - `drawEyes(200,200,10)`. Maybe you could have more arguments that would indicate the color of the eyes - this could be something like `drawEyes(200,200,10,255,0,0)` - x, y, size, R, G, B. Pass those arguments into the body of the function to have them modify what you are drawing.

**Parameterize the rest of the program** - similarly, identify what the other "things" are in the sketch and make sure they have named variables. Instead of an `ellipse(200, 100, 50, 50)` for a moon, give it variables to draw with instead. `ellipse(moonPosX, moonPosY, moonSize, moonSize)` for example.

As for translation and rotation, all I ask for this week is that you experiment with it a little bit. We haven't covered all of the topic so incorporating it into your scene might prove a little difficult.

Watch the following video: [Functions Basics](https://www.youtube.com/watch?v=zBo2D3Myo6Q)

Paste your code and comments directly into the assignment body area in canvas, same as last week.