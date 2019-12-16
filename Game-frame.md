This is a frame for developing 2D arcade style games. 

## Getting stated

## Animation
The animation class is used to load and execute animation and images.

Formats:
* image file. PNG files is a good choices.
* image file series. A collection of image files, that together forms an animation. All image files has the same names, with an index number added to it; like alien_1.png, aline_2.png, ...
* image file containing a sprite map. It's just a regular image file, but the image is a collection of smaller images, put together. All the small images, must have the same size, so that the program can split the image op, into frames.

![sprite map](https://st4.depositphotos.com/9251776/25154/v/1600/depositphotos_251545836-stock-illustration-walking-light-brown-hen-and.jpg) 


Class:

    Animate(file_name [, rectangle [,  frame rate [, loops [, sprite map rectangle ]]]] )

* file name: full path filename of an image file, or if the file name contains the text: "{index}" it is replaces with a number, starting from 0, and loaded as a collection of frame images.
* rectangle: defining animation size on screen. The program might also use the location as a starting point, in the game. Images will be descaled to fit. defaults to image size.
* frame rate: specify how many frames are shown, pr. second. defaults to running the whole collection in a second.
* loops: specify how many times the animation runs. 0 = using first image in the series as a still image. 1 = animating the series one time, and ends with the last image. -1 = loop forever. > 1 = number of loops performed, ending with the last image.
* sprite map rectangle: Specifies the size of each frame inside the sprite map image.frames are read from left to right, top, down. Each frame must have the same size.

   Animate.get_surface()

returns image surface, to blit to the directly to the screen. 
the get_surface function, takes care of frame rates and looping. 

    Animate.collection[]

is a list of descaled images, that can be used individually 

    Aminate.rect
