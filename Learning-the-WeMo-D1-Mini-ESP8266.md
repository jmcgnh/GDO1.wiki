Following Aaron (secretsciencelab.com), I started out with the Electric Imp. He also turned me on to the ESP8266 wifi-enabled microcontroller.

### Sourcing

These little guys are pretty cheap. I used the aliexpress.com website to source a couple and the prices were around $4.00 and under, some with free shipping. Shipping time is rather slow, however, so it was over a month between ordering and having one show up in my PO box.

https://www.aliexpress.com/store/product/D1-mini-Mini-NodeMcu-4M-bytes-Lua-WIFI-Internet-of-Things-development-board-based-ESP8266/1331105_32529101036.html

Searching around, I found some that were clones and some somewhat larger evaluation boards. While I was browsing at AliExpress, I also acquired some other sensors, relays, and other bits, without having a particular project in mind, yet.

I've also enlarged my electonics toolkit somewhat. Breadboards with power supplies; a kit of LEDs, resistors and capacitors; a few small 3-wire voltmeters; various gauges of hookup wire; Dupont harness pins and shells, plus a crimper and a new wire stripper (still trying to get to better-than-50% success rate on making connections).

### First contact

I pulled out my trusty netbook with Windows 7 and went to https://www.wemos.cc/downloads and downloaded the CH340 usb-to-serial driver. Extracted the installer and ran it. Win7 wasn't completely happy with the driver install. Push on to see if it matters. How about the driver from www.arduino.eu/ch340g-converter-windows-7-driver-download/? This looks to be largely the same but the README.TXT file is in Chinese. Still, running the setup.exe file resulted in a successful install and Device Manager reports that the USB-Serial device is at COM7.

I then plugged a USB cable between the netbook and the D1 Mini. Got a brief blue LED flash, then nothing. Same blue flash if I depress the little "reset" button.

See if PuTTy can talk to it... Well, not exactly. I tried various speed settings and got no response. I then tried pushing the device's reset button and got some readable text on the screen, but it ends with garbage and I can't type in the AT\r\n command without it echoing back more garbage. So something's wrong and something's right about the speed selection, but I don't seem to be on the track to solve this.

Maybe one of the flashing tools will do better.



