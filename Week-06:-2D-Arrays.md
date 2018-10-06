### Topics

* `git clone`
* `dist()` and `map()` review
* Multidimensional arrays
* Objects/Classes preview

### Review

**Multidimensional Arrays**

Just as arrays can store any kind of variables, they can also store arrays. This means that we can think about and represent the data stored in arrays in a kind of spatial way - a 1-dimensional array is a kind of list, a 2-dimensional array could be visualized as a grid (a list of lists), and a 3-dimensional array could be visualized as a 'cube' of data (a list of lists of lists / XYZ), and so on. Spatial representations of data are most likely the main reason that multidimensional arrays will be useful to you when programming visuals and interaction in Processing and other frameworks.

The important thing to remember is that a 2d array is simply a different organization of the same data that could be stored in a 1 dimensional array. A list of 9 items could be thought of in a line:

```
1 2 3 4 5 6 7 8 9
```

But it could also be represented in a grid:

```
1 2 3 
4 5 6
7 8 9
```

Why you choose one form to represent data in vs. another is totally based on the context of what you're trying to accomplish and what is a more convenient way to think about your information.

Watch these videos on arrays (go through the first 4) - [https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bO9RKxHObluh-aPgrrvb4a](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bO9RKxHObluh-aPgrrvb4a)

Finally remember with arrays (no matter how many dimensions) there are a few basic steps to make use of them.

* Create the array variable and say how big it is: 

```
float[] myArr = new float[10];
```

* Give each position in the array a value by looping through with a for loop.

```
for (int i = 0; i < myArr.length; i++) {
  myArr[i] = random();
}
```

* Do something with those values in the array by looping again in the draw() function!

```
for (int i = 0; i < myArr.length; i++) {
  println(myArr[i]);
}
```

**Objects (Preview)**

Objects as a tool in programming are meant to represent a discrete idea to the programmer that could have its own variables and functions. For example, we've created a 'bouncing ball' idea with our code in the last few weeks - and that bouncing ball is actually made up of a collection of unconnected functionality and variables. There are variables that we're using to store positions and velocities, as well as the ellipse function that draws a shape at those positions, and the conditional checks to make a 'bounce.' Since we're thinking about a ball as its own idea, it is a perfect candidate to make into a class.

Classes are a kind of template to create objects with. Each created object instance has its own copy of the class variables and functions. Just as the Plumber object from the game _Enough Plumbers 2_ I showed in class is a cookie cutter copy of a hypothetical Plumber class, we could create a Ball class which we could use to create as many ball instance objects as we wanted.

More on objects and classes next week.

### Reading

[https://github.com/whoisbma/Code_1_FA18/blob/master/readings/FORM%2BCODE%205.pdf](https://github.com/whoisbma/Code_1_FA18/blob/master/readings/FORM%2BCODE%205.pdf)

### Homework

* Ensure you are comfortable with git and github at this point! 
* Same as last week, each sketch in the week 6 folder in this repo (https://github.com/whoisbma/Code_1_FA18/tree/master/week-06) has some example stuff working as well as a challenge. Go through each one and make your changes to the code as directed in the comment. Push each sketch to a repo for your week's homework and submit a link to the repo location.