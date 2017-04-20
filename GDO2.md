One of the goals of the project is to control two garage doors using just one Electric Imp device (since that's the most costly part&mdash;it and the April breakout board are the only components that cost more than $5. My total cost, everything considered, is considerably more than Aaron's "under $50", but if I had known what I was doing from the start, that cost constraint might have been met.

I figured it was possible to do this using two identically built boards, connecting the two with an Ethernet cable. There are 5 conductors needed: VCC, Gnd, Trigger, Echo, and Relay. A jumper plugged into the header intended for the April breakout board could redirect the signals going across the Ethernet cable.

More elaborations: I'd like to have a status database. Aaron initially used the Sparkfun database, free tier. I created a small server instance on my home server using the Turnkey Linux Node.js appliance and installed the "phant" database engine from Sparkfun on it. (See the page [Sparkfun Phant database](../Sparkfun---Phant-database) for more on this aspect of the project.)

### Trials and tribulations

So I built a second board. Constructing the first board took more than 4 hours, with my rusty soldering skills and too large a gauge of hookup wire. I learned a few things that sped up the construction of the second board, but it still took something like 2 hours:

* glue four headers, 12-pin, 8-pin, 4-pin and 3-pin
* 8 wires, several with multiple connections (now using #24 instead of #22)

Since I acquired a kit with plenty of headers and DuPont harness connectors, I worry a lot less about mis-soldering expensive components. The circuit board just organizes the connections and the components all plug in, some with a wire-harness, like the ultrasonic rangefinder.

But, when I finally get everything assembled, velcroed, screwed, etc and plugged in, it doesn't work. Diagnosing while standing on top of a ladder is a pain and just a bit dangerous. I tried a few things to bring the business down to ground level. I jury-rigged an ethernet cable breakout on a piece of cardboard. Got some alligator clips as easier targets for the test probes on my multimeter&mdash;but nothing is making much sense.

Days later (I'm not doing this continuously, it goes by fits and starts and some bouts I have to give up and in other instances something starts working again that wasn't working last time), I certainly don't know everything that went wrong, but I did come to a couple of conclusions:

1. When I soldered the header pins onto the April board, a couple of pins slipped so that I didn't get a snug seat. I clipped off the extra length on those two pins and now the board seats properly in the female header. Connectivity checked on all the pins as well. The RJ45 breakout board is not passing but the other two connectors are fine. This may explain the puzzling results I got trying to check the RJ45 connection.

2. On board 2, I must have melted the plastic or something in soldering the 12-position header. My little jumper header didn't seat right, but it wasn't until I tried the April board that I realized it was messed up. Between the RJ45 problems and the failed jumpers, it's no longer surprising that board 2 didn't work. I'm going to have to rebuild board 2 (I have plenty of parts on hand, don't have to wait for anything to arrive).

3. Along the way, I discovered that squirrel comparison operators did not work the way I expected. Apparently there's a difference between

  `if( data == 1)`

and

  `if( data == "1")`

contrary to what I thought I had read in the documentation, so my failing relay problem was not a problem with the relay at all, just a problem in the code that was not very obvious.

### Not much new to report

But I had a thought. The leads from the garage door opener are supplying 12VDC or something like that. Can I use that to power, if not the Electric Imp, perhaps the ESP8266 device? One of our opener's touchpads is fairly elaborate with a LCD display and motion sensor. Would need a DC level converter but that's not very different from the power supplies for breadboards (though the ones I have on hand want a 9V battery or 9V DC power supply). Will have to do some shopping....

### April Advances

This week I used my GDO2 branch to experiment and explore some possibilities.

##### Callback-based ultrasonic driver

First was to try to develop an alternative to the original ultrasonic driver that did not employ busy loops. 

I checked the timing for the trigger pulse and determined that there is no practical way to exercise closer control over the timing of the pulse. Other documents specify that the trigger pulse should be 10 microseconds, without discussing the tolerances. With three successive calls to the pin state writer, it looks like we may be putting out a pulse in the range of 16-20 microseconds.

Replacing the busy loops with callbacks also presented a problem. I set up the first callback before sending the trigger pulse. The timing of the echo pulse is short enough that it is not practical in the first callback for pulse start with a call to a different callback for pulse end. Using the same callback for both, with some internal logic, I was able to get fairly consistent echo pulse widths and entirely satisfactory discrimination between door "open" and door "closed" states.

The other difficulty presented using callbacks was that the caller function has end before the callbacks can be handled. I did a clumsy job of refactoring the callers so that they have a continuation function that gets called. This needs to be rewritten in a more object-oriented way so that the functional state can be held in the object rather than (as I now mostly have it) in global variables.

But this code approach is now tested and working. When it gets cleaned up, I may be able to submit it to the Electric Imp Squirrel library.

##### Free-running state monitor with exception reporting

The second exploration was to use wakeup calls to schedule a free-running status monitor. It took a while to figure out how to do this so that there is consistently just one wakeup outstanding for the door sensor and how to implement some rate limits so door pulses and sensing are not too close together. The door pulse routine now rejects any second or later calls occurring within 30 seconds of a previous door pulse request. I measured the door transit time at about 15 seconds and, if the closing door encounters an obstacle at the bottom and returns to open position, almost 30 seconds will elapse between the pulse and the final state.

So now, the door pulse handler schedules (in fact, reschedules) the free-running door sense callback so that it is 30 seconds after the door pulse. And the sensor handler now schedules itself to run again in 30 or 40 seconds.

The Imp isn't doing much, so it doesn't care about this busyness (I might care more if it were running on batteries, but it's not). I am concerned somwehat about traffic to the agent. Right now, there are a bunch of server.log calls tracking what's going on. These can probably be removed. The other thing that was happening was that the agent was reporting every sensor reading back to the Phant database instance. I had been provoking a sensor probe once per hour before making these changes, just to have things to see in the database. I've cut that back to once per day now that the free-running monitor seems to be working (I still worry that the wakeup chain might get broken, so the daily poke should get things running again if they happen to have stopped). And on the device side, the report back to the agent and database only happens if the state changes or if there has been a request. I decorated the status reports with the range value and a possible comment like "pulsed" or "startup" to make the database look more interesting and informative &ndash; these should properly be turned into new database fields when I get a chance. With a sample interval 30 to 40 seconds, I expect I will see most door state changes showing up in the database now, and not much else.

##### Where to go from here?

1. I want to add a noisemaker to the board that can give an audible signal before the Imp closes the door. There's one pin still open.

2. The device-side code needs to be rewritten for more object-orientedness (to reduce the dependence on globals).

3. A simplified version of the callback driver needs to be written for submission to the reference repo and for integration into the next version of the GDO1 branch tutorial code.

4. I still want to push the Phant database, the Let's Encrypt mechanism, and the fallback daily probe into one or more Docker containers. Along the way, I would like to get certs with Subject Alternate Names for the interior name of the server so browsers don't complain when at home.

5. The second board still needs to be built and tested, along with whatever code modifications are still required to drive two doors.

6. I want to examine the ESP8266 implementations that people have done to see what other ideas I can glean from them. Breadboarding up an ESP8266 version of my own would be interesting, particularly if I can figure out how to run it off of the 12V relay power. Do I need a battery or could I get away with a reasonably-sized capacitor?

7. It's time to start looking at the web-app side. What have other people done?