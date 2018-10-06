## Topics:

* What is code, what is programming
* The computer and the programmer exercise
* Algorithmic art and design
* Pseudocode
* Storing values and operating on values - variables and functions
* Processing IDE, console
* `mouseX`, `mouseY`, `width`, `height` system variables
* Creating and incrementing (addition, subtraction) integers

## Homework

#### Research

Read Chapter 1 of FORM + CODE, found in this repo [here](https://github.com/whoisbma/Code_1_FA18/blob/master/readings/FORM%2BCODE%201.pdf). Download the pdf via a 'Download' button in the upper right part of the screen. Post your comments in the corresponding Discussion session of canvas. 

Check out the exhibition page on the Processing.org site. Look at some projects and find something that you think is interesting: [https://processing.org/exhibition/](https://processing.org/exhibition/)

Watch the following videos - they are by an NYU professor named Daniel Shiffman who has been generous enough to share a ton of videos on youtube - they're a great resource and are going to be really useful for recapping our weekly material.

* [What is Programming?](https://youtu.be/AImF__7FyzM)
* [Drawing with Pixels](https://youtu.be/a562vsSI2Po)
* [Using Processing](https://youtu.be/5N31KNgOO0g)
* [Color](https://youtu.be/n2oHuKG_BQc)

#### Code

Imagine something visual you'd like to do in Processing. You can think about the Sol Lewitt/Vera Molnar or Islamic tile art drawings that we were used for our computer/programmer exercise. Write down some psuedocode instructions, step by step, in comments in your code. Then, underneath your psuedocode, try writing actual Processing code to make it happen. Use the [Processing Reference page](https://processing.org/reference/) to find drawing functions to use, under the 2D Primitives section - but for now I'd suggest getting comfortable with at least `ellipse()`, `rect()`, and `line()`. Try to write a program that has at least 10 lines of drawing functions in them. 

When you get errors in your code, document them - write down what they say and try to guess what the error means. When it doesn't give you an error, but it doesn't give you what you think will happen, write that down as well. Post this documentation in the assignment field in canvas.

For example, if I was to make a short version of a Sol Lewitt type wall drawing, my pseudocode might look something like this:

```
// start with a rectangular shaped canvas, 1000 by 600 pixels.
// draw a single line from the middle of the canvas to the upper left corner
// move down half of the canvas height and draw another line, straight across to the right edge of the canvas
```

and so on.

The actual code part might look something like this:  (remember yours should be much longer)

```
void setup() {
  size(1000, 600);
}

void draw() {
  line(width/2, height/2, 0, 0);
  line(0, height/2, width/2, height/2);
}
```

Paste your code and comments directly into the assignment body area in canvas. This is due midnight before next class.