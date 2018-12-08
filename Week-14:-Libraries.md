### Topics: 
 
* Libraries reviewed: 
  * **video** - [https://processing.org/reference/libraries/video/index.html](https://processing.org/reference/libraries/video/index.html) a default processing library (meaning it isn't in the 'contributed libraries' section after installing) that handles video file playback, as well as handling webcam video. video frames can be treated as PImages and manipulated in the same way. 
  * **openCV** - [https://opencv.org/](https://opencv.org/) - a popular open source library that handles various algorithms for computer vision, or giving ways for computers to interpret images, such as with face recognition, contour or shape detection, and object recognition
  * **box2D** - [https://github.com/erincatto/Box2D](https://github.com/erincatto/Box2D) - a popular physics library that handles 2D physical simulations. objects can have weight, mass, and interact with other physical objects around them in realistic ways. Used in popular games like Angry Birds.
  * **controlP5** - [http://www.sojamo.de/libraries/controlP5/](http://www.sojamo.de/libraries/controlP5/) - a UI library. popular for handling things like creating buttons, sliders, and other sorts of interface metaphors that give programmers or end users easy ways to interact with the parameters of a program. 
  * **minim** - [http://code.compartmental.net/tools/minim/](http://code.compartmental.net/tools/minim/) - a sound library, that like video has several main applications: handling audio file playback, audio analysis, and audio synthesis. 
* Pong code from live coding session: [https://gist.github.com/whoisbma/bc2bcd3e008a724b2d621621e45248ec](https://gist.github.com/whoisbma/bc2bcd3e008a724b2d621621e45248ec)

### Homework

This is the last week of homework! Your challenge this week is to modify the Pong code I wrote in class, with one main caveat: your modification should be _totally unrecognizable_ from Pong. 

The following elements should remain intact, but in a different form:

* There should still be scoring of some kind, and a goal associated with the scoring.
* There should be one or more player controllable objects (i.e. the Paddle object is player controllable)
* There should be one or more system controlled objects (i.e. the ball is a system controlled object)
* There should remain some kind of collision detection between the objects with some resultant effect (i.e. the ball bounces off the paddle)

An example: _Two players can move in different directions around the screen. Periodically an apple appears and then disappears. If a player can touch it, the player's score goes up by one._

Another example: _One player can move in different directions around the screen. Asteroids appear at the edge of the screen and move towards the player. The score constantly increases until the player is touched by an asteroid, ending the game._

### Preparation for the FINAL

The final will be another test like the midterm, and will cover all the same territory as the midterm, plus the material we've covered since then. 

There are many ways to prepare for the final exam. I'd suggest the following: 

* Go over all the homework. Make sure you know how to answer each of them and why the answer is what it is. See if you can reproduce the behavior in the starting point of the homework sketches from nothing. 
* Go over the midterm again. Make sure you can answer all the questions. Same as above, try reproducing the behavior of each of them from an empty sketch.
* The new topics since the midterm that will be covered include: 
  * Classes, objects
  * PVectors
  * `sin()` `cos()`
  * handling different kinds of key and mouse input
  * images, using `get()` and color related functions
  * the modulo operator
  * bonus - binary, hexadecimal, noise, and other topics
* If you find yourself weak in certain areas, go over Daniel Shiffman's Processing tutorial videos on the topic. (This can be a time sink.) These are the topics that we covered in detail: 
  * [Introduction](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZYJC7L-r6rX6utt6wwJCyi)
  * [Drawing](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bsRnSEJ9tRn4V_XCGXovs4)
  * [Processing Environment](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Yo4VdQ4ZTtqRQ1AE4t_Ep9)
  * [Interaction](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6by61pbhdvyEpIeymlmnXzD)
  * [Variables](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aFNOgoIMSbSYOkKNTo89uf)
  * [Conditionals](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6YqykuLs00261JCqnL_NNZ_)
  * [Loops](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bm-3M4Wntd4yYZGKwiKfrQ)
  * [Functions](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ajGB2OI3hl5DZsD1Fw1WzR)
  * [Object Oriented Programming](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bb7z2IJaTlzwzIg_5yvL4i)
  * [Arrays](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bO9RKxHObluh-aPgrrvb4a)
  * [Images & Pixels](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6YB9x6f23CBftiyx0u_5sO9)

