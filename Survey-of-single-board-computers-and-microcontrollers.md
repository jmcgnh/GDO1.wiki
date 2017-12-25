I was beginning to feel like I had reached closure on the single-board computer and micro-controller side. _Closure, ha! Then I started looking at the wide variety of microcontrollers available at Newark and discovered that I've mostly just scratched the surface. So this "survey" is just looking at the part of the market that is a) cheap and b) plentifully supported for hobbyists._ 

Full-blown Raspberry Pi 3 - $35 - runs Linux, reasonably fast, rather power hungry, adding memory card, mouse, keyboard, display gets you a functioning desktop computer but not very good on disk storage. Cheap little brother, the Zero is $5 and the Zero-W, with wifi, is $10.

Arduino - these seem to be slightly cheaper than Raspberry Pi, but generally much less capable. Only at the really low end, like the "nano" do they look like they might be something to spend time on, but even at $10-15, they don't really do better than the Raspberry Pi Zero. So I'm basically seeing the R Pi Zero W as the intermediate-level target. Even the nifty Google Home DIY kit that Mag Pi magazine put out can apparently run just fine with a Zero-W. The Zero is missing some built-in peripherals, but it can run more-or-less the same Linux stuff that runs on the 3, just has maybe half the memory. So I'm basically going to ignore Arduino itself until some pressing need gets me to look at it again.

ESP8266 - NodeMCU - I just ordered up a couple more of these. There's a new (to me, at least) called "Witty Cloud" that's like $4, about the same as the NodeMCU V3 boards. The slightly more expensive $6-7 ESP32 board includes BlueTooth as well as wifi, so it still undercuts, slightly, the Raspberry Pi Zero-W. And the D1 Mini is still available for under $3.

ATTiny - I keep on looking for smaller, cheaper bits of intelligence. The 8-pin ATTiny85 cost me about $2 apiece for 5 of them. It can just barely do RS232 communication, so it's scraping the bottom of the functionality ladder that I can think of. The 14-pin ATTiny84 can do a bit more, but finding it for less than the D1 Mini has evaded me. I've ordered up some stuff that should enable me to program the ATTiny85, physically, but it looks like the software development environment is the Arduino IDE and something called AVRdude.

So, in summary, I'm looking at my ladder this way:

Top: Raspberry Pi 3

High-to-Mid: Raspberry Pi Zero-W

Mid: ESP32 or NodeMCU V3 or maybe Witty Cloud

Low-to-Mid: D1 Mini or bare ESP8266

Bottom: ATTiny85

I wouldn't start a new project based on Electric Imp when it looks like the R Pi Zero-W covers its space for much less money.

Most of the microcontroller/robotics/bit-banging stuff on Raspberry Pi takes place in Python. I have some familiarity with Python, but definitely am not up to speed in it.

The NodeMCU programming environment is eLua, which I have not yet started to take a look at.

I'm still going to pursue the Squirrel code for my GDO1 project, but eventually I expect to redo it using the D1 Mini, which will require grappling harder with the security of IoT.

#### ATTiny85 - what might it be good for?

One thing I can imaging wanting to use outboard MCUs for is tighter hardware control. For instance, on the Electric Imp, using the ultrasonic rangefinder, I was finding that I could expect around 10-100 microsecond resolution on the echo timing, depending on whether it was using a busy loop or relying on callbacks. To tighten that up, I'd be interested in seeing if a dedicated '85 could consistently get that resolution down to the 1-10 microsecond range, perhaps reporting out via simulated UART. It would be a project.

### December 2017

Orange Pi Zero is sometimes a nice alternative to the Raspberry Pi Zero W.

I've now had a little experience using the Arduino IDE to program NodeMCU D1 Mini ESP8166 modules. See 

https://github.com/jmcgnh/WeatherStation02/wiki