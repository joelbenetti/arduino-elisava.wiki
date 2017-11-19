We think that we can do this with a very simple gadget. 

First of all we have to do a **simple pinhole camera** and then we make it works controlled by **arduino**.  **The obturator will be a servo** that with his position permits or no that the light comes inside, then **one LDR calculates the best exposition time** for the light of the environment and **another servo put the blue or red filter** in front of the pinhole. TAKE TE FIRST PICTURE!

Normaly on the analogic cameras we make one picture in one frame but, **we take proffit of the double exposure** to mix the two pictures making a analogic montage.

![doble exposure example](https://github.com/joelbenetti/arduino-elisava/blob/master/doble%20exposion.jpg)

Next, **for do the gap, one stepper** moves the camera 3-8 cm that is the distance between our eyes. then the filter is changed by a servo and the obturator actuates again with the same time of exposure. The 3D photo will be done and only have to revelate to get it. 

We think about one led (or other sistem) that indicates when the photo is done or when the camera is doing...