```
first -
create a repository on your local machine

cd my-git-folder/
git init

add and commit changes to the local repo
git add .
git add myfile.txt

git commit -m "commit message"

connect the local repo to the remote
(means you need a github account, you need to create a repo on the website)
- gives you a URL to plug in.

git remote add origin <URL>

push changes to the remote
git push origin master
git push -u origin master
git push
```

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