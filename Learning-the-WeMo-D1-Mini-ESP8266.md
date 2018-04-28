Following Aaron (secretsciencelab.com), I started out with the Electric Imp. He also turned me on to the ESP8266 wifi-enabled microcontroller.

http://secretsciencelab.com/how-to-start-using-nodemcu-for-wifi-projects-goodbye-arduino/

https://github.com/secretsciencelab/nodemcu-skeleton


### Sourcing

These little guys are pretty cheap. I used the aliexpress.com website to source a couple and the prices were around $4.00 and under, some with free shipping. Shipping time is rather slow, however, so it was over a month between ordering and having one show up in my PO box.

https://www.aliexpress.com/store/product/D1-mini-Mini-NodeMcu-4M-bytes-Lua-WIFI-Internet-of-Things-development-board-based-ESP8266/1331105_32529101036.html

Searching around, I found some that were clones and some somewhat larger evaluation boards. While I was browsing at AliExpress, I also acquired some other sensors, relays, and other bits, without having a particular project in mind, yet. One of the boards I ordered was this slightly more expensive version of the NodeMCU V3 which exposes a few more IO pins.

https://www.aliexpress.com/item/NodeMCU-V3-Lua-WIFI-module-integration-of-ESP8266-extra-memory-32M-flash-USB-serial-CH340G/32739832131.html?spm=2114.13010608.0.0.CPiCPQ

(Note: it talks about "extra memory" but this and the D1 mini both have the same amount: 32 megaBITS or 4 megabytes.)

I've also enlarged my electronics toolkit somewhat. Breadboards with power supplies; a kit of LEDs, resistors and capacitors; a few small 3-wire voltmeters; various gauges of hookup wire; Dupont harness pins and shells, plus a crimper and a new wire stripper (still trying to get to better-than-50% success rate on making connections).

I also saw the "Witty Cloud" version of the ESP8266 at

https://www.aliexpress.com/wholesale?SearchText=witty+cloud+esp8266

which includes a couple of integrated components and has a detachable programming shield.

### First contact attempted

I pulled out my trusty netbook with Windows 7 and went to https://www.wemos.cc/downloads and downloaded the CH340 usb-to-serial driver. Extracted the installer and ran it. Win7 wasn't completely happy with the driver install. Push on to see if it matters. How about the driver from www.arduino.eu/ch340g-converter-windows-7-driver-download/? This looks to be largely the same but the README.TXT file is in Chinese. Still, running the setup.exe file resulted in a successful install and Device Manager reports that the USB-Serial device is at COM7.

I then plugged a USB cable between the netbook and the D1 Mini. Got a brief blue LED flash, then nothing. Same blue flash if I depress the little "reset" button.

See if PuTTy can talk to it... Well, not exactly. I tried various speed settings and got no response. I then tried pushing the device's reset button and got some readable text on the screen, but it ends with garbage and I can't type in the AT\r\n command without it echoing back more garbage. So something's wrong and something's right about the speed selection, but I don't seem to be on the track to solve this.

Maybe one of the flashing tools will do better.

### Tooling up

Aaron recommends talking from Linux. I've taken one of my Chromebooks and am installing Crouton (Ubuntu Xenial) on it. I consider this my first portable Linux device (the Raspberry Pi was portable, in a sense, but not in a useful way).

First had to put the Chromebook in Developer mode, which caused it to lose not just its memory but also its ability to boot into anything but the Recovery mode screen. Had to find a non-SanDisk flash drive and build the recovery image corresponding to the original ChromeOS on the Chromebook and restore to that image first, before starting on the Crouton install. I've been somewhat interested in doing this for a while, so it was good to have this impetus to try it. Now I just need to have a few projects get to a completion phase rather than to push more projects onto the stack.

Excellent. Crouton seems to work just fine. I may add it to one of my other Chromebooks.

Still trying to assemble the toolchain for doing nodemcu....

I found this site to be particularly helpful:

http://www.cnx-software.com/2015/10/29/getting-started-with-nodemcu-board-powered-by-esp8266-wisoc/

### First Contact Achieved!

Alright, now we're finally getting somewhere.

Installed Python and friends with

     sudo apt-get install python-pip

Installed epstool with

     pip install esptool

(this is a per-user copy, not systemwide).

I downloaded the whole repo at Github nodemcu/nodemcu-firmware and found what may be the latest available firmware under the pre-build/0.9.6 directory

    sudo ~/.local/bin/esptool.py --port /dev/ttyUSB0 write_flash 0x00000 nodemcu_20150216.bin

which seems to have worked.

I've never used minicom before, but this command seems to have gotten me started:

     sudo minicom --device /dev/ttyUSB0

Set the com params for 9600 8N1

And executed my first line of code on the ESP8266:

    >print ("Hello world")
    Hello world

I followed the same path with the NodeMCU V3 board, so that appears to be working, too.

So now I'm off to figure out what to do next. Have to learn more eLua. There seem to be tons of examples around. One thing I'm curious about is whether it's actually possible to do HTTPS with these little guys. Some of the places I've looked are lamenting that it doesn't really work.

### Second contact

After installing/re-installing crouton, I tried some of the examples from the NodeMcu webpage

https://nodemcu.com/index_en.html

and got connected to my home wifi and received the webpage (just says "Hello from NodeMcu") from the simple HTTP server you can type in with 7 lines. The simple server doesn't close the connection when it's done, but you can see the entire text of the request posted in the minicom window.

## More implimentation notes

See my other project where I used the D1 Mini as the processor for a Weather Underground weatherstation:

https://github.com/jmcgnh/WeatherStation02