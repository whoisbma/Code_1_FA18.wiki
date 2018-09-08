### Topics

* Using functions to package/encapsulate behavior
* Defining `void` functions, arguments/parameters)
* Function overloading (G, GA, RGB, RGBA)
* Basic terminal/command line navigation
* Processing shortcuts, comments, indentation (command-T, command-/)

### Review

Defining functions: 

```
void <functionName>() {
  // function behavior goes here
}
```

Defining functions with arguments:

```
void <functionName>(<argument type> <argument name>) {
   // do something with <argument name> here 
}
```



make 4 lines connecting 4 points
x1, y1, x2, y2
line(x1, y1, x2, y1);
line(x2, y1, x2, y2);
line(7, 4, 3, 4);
line(3, 4, 3, 0);

myRectangle(x1, y1, x2, y2);

[] [] [x] [x] [x] [x] [x] [] [] [] [] [] [] []
[] [] [x] [] [] [] [] [x] [] [] [] [] [] [] 
[] [] [x] [] [] [] [] [x] [] [] [] [] [] [] 
[] [] [x] [x] [x] [x] [x] [] [] [] [] [] [] [] 
[] [] [] [] [] [] [] [] [] [] [] [] [] [] 

what is a function?



GIT - how we're going to turn in homework (later)
- version control
- best used via command line (terminal) 

TERMINAL
- interface to the operating system

pwd - print working directory
ls - list everything in the current directory
cd - change directory
cd .. - go "up" one directory
touch - create a file (argument is filename)
rm - remove a file
mkdir - create a directory (folder)
rmdir - remove the directory (folder)


head
eye
mouth
arm
body
leg
tail


```
void setup() {
  size(1000, 1000);
}

void draw() {
  background(255);
  pigNose(100, 100, 100);
  pigNose(200, 100, 100);
  pigNose(300, 700, 100);
  pigNose(700, 200, 100);
  //pigNose(mouseX, mouseY, 100);

  
  //greyCircle(width/2, height/2, mouseX);
  println(mouseX);
  greyCircle(width/2, height/2, 500, mouseX);
}

// create a new function called alienFace()
void pigNose(int x, int y, int size) {
  strokeWeight(5);
  fill(244, 155, 200);
  ellipse(x, y, size, size);
  fill(0);
  ellipse(x - size/4, y, size/8, size/2);
  ellipse(x + size/4, y, size/8, size/2);
  //line(width/2 - 50, 400, width/2 + 50, 400);
}

void greyCircle(int x, int y, int r) {
  fill(150);
  ellipse(x, y, r * 2, r * 2);
}

void greyCircle(int x, int y, int r, int c) {
  fill(c);
  ellipse(x, y, r * 2, r * 2);
}

//greyCircle(100, 100, 100);
//greyCircle(100, 100, 100, 150);
```

```
void setup() {
  size(1000, 1000);
}

void draw() {
 drawMonster(300, 300);
 drawMonster(0, 600);
 drawMonster(600, 600);
}

void drawMonster(int x, int y) {
  stroke(0);
  drawBody(x, y, 200, 200, 100, 150);
  monstereyes(x + 190, y + 150);
}

void drawBody(int x, int y, int w, int r, int g, int b){
  
  fill(r,g,b);
  //noStroke();
  triangle(x,y,x+w,y,x+w/2,y+3*w/2);
  triangle(x+w,y,x+w/2,y+3*w/2,x+3*w/2,y+3*w/2);
  triangle(x+w,y,x+2*w,y,x+3*w/2,y+3*w/2);
  arc(x+w, y+1.5*w, w, 2.5*w, 0, PI, OPEN);
  }
  
// this is the function to draw a leg
// choose width (x) and height (y)
// rgb color of each leg (r1, r2, g1, g2, b1, b2)
void drawLegs(int x, int y, int r1, int g1, int b1, int r2, int g2, int b2) {
  fill (r1, g1, b1);
  triangle(x, y, x + 100, y + 400, x + 100, y);
  fill (r2, g2, b2);
  triangle(x * 4, y, x * 6, y * 5, x * 8, y);
}

void pinkarm(int x1, int y1, int x2, int y2) {
  strokeWeight(30);
  line(x1, y1, x2, y2);
  ellipse(x2, y2, 50, 50);
  noStroke();
  fill(255, 194, 249);
  stroke(228, 155, 212);
}

void monstereyes(int x, int y ){
  eyes(x - 100,y,30);
  eyes(x + 100,y,30);
  eyes(x,y -100,30);
}

void eyes(int x, int y, int size) {
  ellipseMode(RADIUS);
  fill(255);
  strokeWeight(10);
  ellipse(x, y, size*4/3, size * 4/3);
  fill(255,0,0);
  strokeWeight(1);
  ellipse(x, y, size/2, size/2);
  fill(0);
  rectMode(CENTER);
  rect(x, y, size, size/4);
}
```