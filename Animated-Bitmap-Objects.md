This is a sample that displays several different objects on the screen. Each is animated and has an independent velocity. They all use the same bitmap.

Possible Enhancements
* Different bitmaps
* Different sizes
* Bouncing off walls
* Bouncing off each other
* Tap to add object
* Tap to delete object

Design Notes

A class called MyObject has been created to represent an object being displayed on the screen. It has a position and a velocity, along with methods to update the position and to draw it to a canvas.

The display method should simply go through the list of objects, update the position, and draw. At the moment, there are simply two explicit variables.

Velocity is tricky because of the different screen resolutions that are available.