### Topics

* Git to Github
* Reviewing `map()`
* Arrays of values, using arrays in loops
* Why use arrays?

### Review

#### Git vs. Github:

**Git** is software that you install on your computer to do **version control**, or keep snapshots (aka "commits") of a repository ("repo") of code that you can jump back to at any time. Git in its most direct form is not GUI software that has windows and buttons like Photoshop or Google Chrome, it is software controlled through the command line. 

**Github.com** is a website that you can store git repos and their commits on. These external locations of repos are known as "remotes" and facilitate things like groups of people contributing to a shared codebase that has its master branch online, available for collaboration, ready to be pulled down or pushed to. 

A common mistake I was seeing on Thursday - make sure you have `cd`-ed to the **correct location** for your repo before running the `git init` command in terminal! Many people initialized a git repo in their root directory, which can cause problems - it can make any other folder think that it's supposed to commit every change that's made in the entire computer, rather than just the intended repo of code.

The basic process on the local side is to first create a repository on your local machine. Navigate to the folder you want to use as a git repo in terminal with `cd your-target-folder-here`. Afterwards, type `git init` to create the invisible .git folder and initialize the location as a git repo. Once you've added some files in that directory, you can add and commit changes to the folder with `git add .` (period is everything in the current location) or `git add filename.txt` for specific files, then `git commit -m "your commit message goes here"`.

To push commits to github.com, you'll need to create a repository on github.com, then get the URL so you can run `git remote add origin http://your-repo-url-here`. Finally, any commits you've made in your local repo can now be pushed to your remote with `git push origin master`.

Some other resources for review:

* [https://www.elegantthemes.com/blog/resources/git-and-github-a-beginners-guide-for-complete-newbies](https://www.elegantthemes.com/blog/resources/git-and-github-a-beginners-guide-for-complete-newbies)
* [https://www.codecademy.com/learn/learn-git](https://www.codecademy.com/learn/learn-git)

#### Arrays

Go through the following resources to review:
* [https://processing.org/reference/Array.html](https://processing.org/reference/Array.html) 
* [https://www.youtube.com/watch?v=NptnmWvkbTw](https://www.youtube.com/watch?v=NptnmWvkbTw) 
* [https://www.youtube.com/watch?v=47JBVxCWXJA](https://www.youtube.com/watch?v=47JBVxCWXJA)


```
void setup() {
  size(600, 600);  
}

void draw() {
  //float bgcolor = map(mouseX, 0, width, 0, 255);
  //background(bgcolor);
  //println(bgcolor);
  
  for (int i = 0; i < 10; i++) {
    float c = map(i, 0, 10, 0, 255);
    fill(c);
    ellipse(map(i, 0, 10, 0, width), height/2, 50 - i * 5, 50 + i * 10);
  }
  
  rect(0, 0, map(mouseX, 0, width, 0, 100), mouseY);
  
  //ellipse(30, height/2, 50, 50);
  //ellipse(90, height/2, 45, 60);
  //ellipse(150
}
```


```
//float[] myArr = {100, 200, 300};

//println(myArr[2]);
//myArr[0] = -100;
//myArr[1] *= 2;
//myArr[2] -= 5;
////myArr[3] = 100;

//float[] myArr2 = new float[10];
//myArr2[0] = 10;
//myArr[9] = -1000;

float[] positions = new float[100];

void setup() {
  size(1500, 1000);
  for (int i = 0; i < 100; i++) {
    positions[i] = map(i, 0, 100, 0, width);
  }
}

void draw() {
  background(255);
  for (int i = 0; i < 100; i++) {
    ellipse(positions[i], height/2, 50, 300);
    positions[i] += random(-1, 1);
  }
  
}

```


```
// draw 100 ellipses to the screen in random locations
// every frame, we'll move each ellipse in some random amount, a few pixels in each direction

float[] xPositions = new float[1000];
float[] yPositions = new float[1000];

// give the arrays random values
// random() --> 0 - 1
// random(5) --> 0 - 5
// random(5, 10) --> 5 - 10

void setup() {
  size(1000, 1000);
  for (int i = 0; i < xPositions.length; i++) {
    xPositions[i] = random(width);
    yPositions[i] = random(height);
  }
}

void draw() {
  background(150);
  noStroke();

  for (int i = 0; i < xPositions.length; i++) {
    fill(map(i, 0, xPositions.length, 0, 255));
    ellipse(xPositions[i], yPositions[i], map(i,0,xPositions.length,100,1),  map(i,0,xPositions.length,100,1));
    xPositions[i] += random(-3, 3);
    yPositions[i] += random(-3, 3);
  }
  
}
```

### Homework

