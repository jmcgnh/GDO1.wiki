## This is where it started

[DIY Electric Imp WiFi Garage Opener + Sensor For Under $50 (Weekend Project) [secretsciencelab.com]](http://secretsciencelab.com/diy-electric-imp-wifi-garage-opener-sensor-for-under-50-weekend-project/)

#### NodeMCU ESP8266

Aaron from SecretScienceLab also pointed to [his introduction](http://secretsciencelab.com/how-to-start-using-nodemcu-for-wifi-projects-goodbye-arduino/) to the D1 Mini and as I learned more, I found these additional links on hackster.io.

[Echo Garage (D1 Mini) [hackster.io]](https://www.hackster.io/szormpas/echogarage-b712f8?ref=part&ref_id=22133&offset=0)

[ESP8266 Garage Door Monitor [hackster.io]](https://www.hackster.io/jason-cox/esp8266-garage-door-monitor-bd6f06?ref=similar&ref_id=27919&offset=3)

### Sources for parts

DuPont harness&mdash;that's one name for a system of crimping connectors onto wires and sheathing them in a plastic shell. I got my start with this kit from Amazon:

[Connector assortment [Amazon.com]](https://www.amazon.com/gp/product/B01M7V1X88/)

[Crimping tool [Amazon.com]](https://www.amazon.com/gp/product/B002AVVO7U/)

### Semaphores, non-reentrant, queues etc

In learning more about Squirrel and the Electric Imp, I've been looking into the issues around semaphores, non-reentrant code, queues, debouncing or rate limits. This curiosity is perhaps misplaced, but as I consider having to merge incoming requests from the agent with a free-running loop to watch for state changes, on two separate sensors, I found I could not readily answer all of the questions I was raising.

At the Electric Imp forum, these comment threads appear to address the issue of debouncing or rate limits:

<https://forums.electricimp.com/discussion/comment/24522/#Comment_24522>
<https://forums.electricimp.com/discussion/comment/20027/#Comment_20027>

This comment thread summarizes some top-level aspects of Squirrel on server and agent and their intercommunication:

<https://forums.electricimp.com/discussion/4523/agent-device-communications-sequencing-deadlocks/p1>

and, in particular, points to the [Bullwinkle package](https://electricimp.com/docs/libraries/utilities/bullwinkle/) as providing an enhanced framework.

This comment thread also mentions Bullwinkle, but goes into more detail regarding work queues:

<https://forums.electricimp.com/discussion/comment/23057/#Comment_23057>

I was also reading about off-line operation, the _nv_ table, and this thread summarized some of the same concerns:

<https://forums.electricimp.com/discussion/4238/does-imp001-hardware-logs-time-can-it-store-readings-with-timestamp-if-loss-of-internet-occurs/p1>

<!-- I should go through and replace comment URLs with discussion URLs when appropriate. -->
So my tentative conclusion is that incoming _pulseDoor_ requests should start a dead time during which no additional requests will be honored. The _senseDoorState_ can be suppressed or delayed for this dead time interval so that the reported door state during door transitions (between open and closed) is not too misleading. (Just measured the door cycle time: about 15s up or down. In the event that door encounters an obstacle and fails to close, we would not see the final state until about 30 seconds after the button push.) At the expiration of the dead time interval, we would want to generate an automatic report of the final door state [not having to be asked and because the state may not be changed from the previous report]. The other wrinkle is that we share the trigger pin between two ultrasonic sensors, and can't reliably monitor the two echo pins simultaneously [or can we?]. This need for mutual exclusion may argue against having separate, independent garage door objects.)  
_[this section should get moved to the page on Squirrel details]_

### Data logger/databases/dashboards

Sparkfun/Phant - already covered elsewhere in this wiki  
Thinger.io - no Electric Imp support - https://github.com/thinger-io  
Nimbits - another possibility, including installing private server instance - https://github.com/nimbits-admin/nimbits-io  
Freeboard - free public dashboards - https://freeboard.io/  
Thingspeak - https://thingspeak.com/ - recommended by Aaron  
FluentD - http://www.fluentd.org/architecture - don't know pricing on "Treasure Data" repository. but it has a free tier  
The Thing System - http://thethingsystem.com/index.html  
SensorCloud - http://www.sensorcloud.com/ - has a free tier  
Adafruit.io - not clear if there's a way to talk to it from Electric Imp, has a free tier  
Node-RED - http://nodered.org/ - web-based  

### Other OSes, Other Boards

Contiki - http://www.contiki-os.org/ - looks interesting, but not sure it can be used for this project  
RIOT - http://riot-os.org/  
FreeRTOS - http://www.freertos.org/  
Pinoccio - https://www.crowdsupply.com/pinoccio/mesh-sensor-network - higher price point than Imp, but has some very attractive features  
TinyOS - http://www.tinyos.net/  
Flutter - http://flutterwireless.com/ - looks interesting, but not accepting orders at this time  
Microduino - https://www.microduino.cc/ - very cute and stackable!   
