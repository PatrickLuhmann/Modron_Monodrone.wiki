This is a sample that displays several different objects on the screen. Each is animated and has an independent velocity. They all use the same bitmap.

Possible Enhancements
* Different bitmaps
* Different sizes
* Bouncing off walls
* Bouncing off each other
* Tap to add object
* Tap to delete object

Design Notes
In classical OOP, I would define a class to represent the animated objects and then allocate as many as I wanted. Java seems to do OOP in its own special way so I am not 100% sure this is the right approach, but it is what I will start with.

The display method should simply go through the list of objects, update the position, and draw.

Velocity is tricky because of the different screen resolutions that are available.