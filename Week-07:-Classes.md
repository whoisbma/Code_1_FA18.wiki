### Topics

* Arrays review
* Classes, Objects
* Dot operator, `this` keyword, `new` keyword, `null`
* Bouncing ball to particle generator
* Classes containing other classes
* ArrayLists and dynamic collection structures

### Classes Review

The purpose of a class is to serve as a template used to create "instances" of objects. Objects can have their own data (i.e. class variables, AKA fields or member variables) and their own functionality (class functions, AKA methods).

All classes need to be defined before they can be used to instantiate objects. 

**Basic class definition structure:**

```
class ClassName {
  // objects can have their own member variables.
  int myClassInt;
  float myClassFloat;

  ClassName() {
    // the special "constructor" function gets called automatically 
      // whenever an object of this class is created.
  }

  void myClassFunction() {
    // this function is some class-specific behavior that will 
      // belong to every object instance.
  }
}
```

Once a class has been defined, you can use it to create object instances. These can be as individual objects defined as a single variable, or collections of objects in arrays or ArrayLists. Aside from needing to call a constructor and use the `new` keyword, this basically is the same idea as creating any variable.

```
// creating two objects of type ClassName
ClassName myObject1 = new ClassName();
ClassName myObject2 = new ClassName();

// creating an array of 5 ClassName objects
ClassName[] arrayOfObjects = new ClassName[5];
for (int i = 0; i < arrayOfObjects.length; i++) {
  arrayOfObjects[i] = new ClassName();
}

// creating an ArrayList that will store ClassName objects, then add one object
ArrayList<ClassName> objectArrayList = new ArrayList<ClassName>();
objectArrayList.add(new ClassName());
```

In order to use objects that you've instantiated, their class methods or variables should be used in the sketch somehow.

```
void draw() {
  // calling a class method of one object
  myObject1.myClassFunction();
  // printing a field value of another
  println(myObject2.myClassInt);

  // calling a class method on all the objects in the array
  for (int i = 0; i < arrayOfObjects.length; i++) {
    arrayOfObjects[i].myClassFunction();
  }

  // calling a class method on all the objects in an ArrayList
  for (int i = 0; i < objectArrayList.size(); i++) {
    ClassName obj = objectArrayList.get(i);
    obj.myClassFunction();
  }
}

``` 

### Homework

**Discussion:**

In place of reading for this week is to attend the **Programmed** show at the Whitney: [https://whitney.org/exhibitions/programmed](https://whitney.org/exhibitions/programmed) As noted in class there is pay-what-you-want entry on Friday evenings, but if for some reason there's some other extenuating circumstance that prevents you from being able to see the show, let me know and we'll figure something out. 

Please comment on the discussion board in Canvas about your impressions of the show, and pick one piece in particular to analyze the "programmatic" behavior of.

If you can't go this week, its ok, but try to go as soon as possible!

**Watch:**

[Daniel Shiffman playlist on OOP](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bb7z2IJaTlzwzIg_5yvL4i)

**Code:**

Download the three week 7 examples, read the comments at the top, and submit a new sketch, following the instructions for each one. [https://github.com/whoisbma/Code_1_FA18/tree/master/week-07](https://github.com/whoisbma/Code_1_FA18/tree/master/week-07)

**Midterm Preparation:**

There will be an in-class midterm next week. The format of the test will be the same as the recent homework - a repo of programming questions to figure out. You can use the internet to look at the processing reference pages in order to solve any problems - for example let's say you forgot the exact syntax of defining an array - its ok to look it up.

The midterm will take about an hour and a half. You'll be turning it in by creating a github repo with your sketches as answers to the questions. Correctly creating the repo is part of the test!