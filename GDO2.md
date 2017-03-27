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