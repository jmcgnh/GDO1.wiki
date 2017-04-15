##### Disclaimer

I'm new to Squirrel, but not to programming, so I sat down with Aaron's code, as sometimes simplified or commented by me, specifically from the [V0.5.0](https://github.com/jmcgnh/GDO1/tree/V0.5.0) release point, and made some observations. I cannot claim that they are those of an expert Squirrel or Electric Imp programmer, as I consider myself a newbie on those fronts.

## Device-side code

Ok, I think I found the original code for the ultrasonic sensor at

https://github.com/electricimp/reference/blob/master/hardware/HC-SR04/HCSR04.device.nut

#### pulseDoor stop/start

Currently these functions look alright but (for GDO2) they'll need to be changed into member functions of some future garageDoor class so there can be more than one instance, which will also require fixing up the way the callback works.

#### getDoorState

This could be changed into a member function of the garageDoor class, or it could be a top-level function that iterates over the array of garageDoor objects and obtains the state of each one. I would also like to refactor things so that the report back to the server could include a distance value in addition to the bare state value. Finally, the discriminator value between open and closed states needs to be brought out as a named constant. I don't see any reason that it would need to be a different value for each garageDoor object.

#### doorStateAsString

Another member function of the garageDoor class. Perhaps augment with a doorStateReport function that would return a string containing the most recent distance value.

#### class Ultrasonic

I think I see the following conventions being used. 1) constants are all caps 2) private members of the class, whether variables or functions, have names beginning with an underscore. Squirrel doesn't enforce these conventions in any way that I'm aware of.

In other discussions of the ultrasonic sensor that I've seen, such as for Arduino, there's an explicit attempt at creating a trigger pulse that's 10 microseconds wide. This code makes no such effort, instead relying on some notion of how long it takes for the hardware function to reach down and change the state of the pin and return to application level. Since it seems to work, I can't exactly fault this code. I'd like to try some experiments to see how long these calls take by sandwiching zero, one, two, and possibly more of them in between calls to read the microsecond clock, just to quantify the assumption being made. I suspect I'll find that there's too much overhead to allow for doing a busy-wait loop to count down the 10 microseconds.

Similarly, I've seen Arduino code use a pulseIn() call when working with ultrasonic sensors and there does not seem to be an exact equivalent for Squirrel. There is some code on offer at

https://gist.github.com/cat-haines/5492082

that looks like it may work. Meanwhile, I submitted an issue https://github.com/electricimp/reference/issues/46 to question the use of a 500ms timeout. It seems to be that this violates recommendations for good Imp coding, since it yields a busy loop extending up to half a second when the pulse from the sensor is not detected. My calculations indicate that a timeout of 25ms would be good enough for the purpose, but still might be too long for good practices. I'd like to do some timing experiments to see what sort of difference in accuracy there is for the two methods. I've seen evidence from Arduino that polling can obtain response times in the range of 10 microseconds while relying on interrupts gives response times in the range of 200-300 microseconds. Now 300 microseconds corresponds to about 5 cm, which would probably be good enough for my project, but not for everyone.

I'd also like to point to the constructor for this class, which uses the bindenv call to create "closures" as shortcuts for calling some hardware-level functions, or, as the code calls them, "aliased" methods. This is a sophisticated programming feature that may be unfamiliar to even advanced beginners. The feature is more commonly used to set up callback functions. And, as is proper for Squirrel, all of the members instantiated in the constructor must have previously been declared with _null_ as their initial value.

There is also potential for confusion from using variables _trig_ and _echo_ as virtual parameters for the constructor and, later, outside the class declaration, as global variables. In this code, the problem of confusion is pretty low, since the only call uses the same-named global variables as the actual parameters.

##### Experimental results

I ran some timing experiments <!--- at Builds #124 and #125 --> to measure how long the various calls take:

Two successive calls to the _hu routine are separated by 23 to 24 microseconds. This has been consistent over several measurements.

Surrounding the 3 calls to set the pin value with _hu calls yields a duration 70 to 71 microseconds. Adding a fourth call to set the pin value raises this to 87 microseconds. From this, I conclude that the IO pin writes take about 16-17 microseconds.

So the conclusion here is that there's no way with this interface to do an exact 10 microsecond pulse. The programmer's original choice &mdash; to use successive calls to write 0, then 1, then 0 &mdash; appears to be justified.

According to what I read at <https://forums.electricimp.com/discussion/4332/minimum-gpio-pulse-width>, it might be possible to gain more precise control over the output. To get a 10 microsecond pulse, do SPI.configure with SIMPLEX_TX + NO_SCLK and clock rate of 100 kHz then write a byte with just one bit set. I don't have a way to measure this, so I'll just have to leave it as a possibility.

#### root scope

At the end of the file there are several declarations of global variables. The convention in Squirrel is one I've not encountered before, where the declarations are unscoped "new slot" operations (using <- instead of =). That's a little too subtle for me to be entirely comfortable with it.

## Agent-side code

##### _TBS_