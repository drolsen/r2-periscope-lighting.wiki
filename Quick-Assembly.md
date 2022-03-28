This is the more expensive option cause the PCB manufacturer will be doing all the component surface mounting for x7 panelized designs across x5 boards. This leaves builders with only having to break out each housing sides (tops, bottom, back, front, left and right), mount pins, mount Arduino and solder sides together.

## Purchasing PCBs
Start by going to http://www.jlcpcb.com and make an account / be logged.

Next open source PCB file/editor by clicking here: [coming soon]

Once there, simply click the **fabrication -> One Click Order PCB/SMT** in the editor:

![](https://raw.githubusercontent.com/drolsen/r2-periscope-lighting/master/assets/fab-01.jpg)

This will prompt a dialog to click **"ok"** and proceed with generated files over to JLCPCB manufacturer for you automatically. 

![](https://raw.githubusercontent.com/drolsen/r2-periscope-lighting/master/assets/fab-02.jpg) 

Once on the JLCPCB quote start page we have a series of options we want to check off, please confirm your order looks like this:

![](https://raw.githubusercontent.com/drolsen/r2-periscope-lighting/master/assets/fab-03.jpg)

Near the bottom is a rollout section called **"SMT Assembly"**.
 
Leaving this rollout check on, and the options as follows:

![](https://raw.githubusercontent.com/drolsen/r2-periscope-lighting/master/assets/fab-04.jpg)

Proceed by clicking **confirm** now. 

The next page will show you that required SMT BOM and CPL files are found and ready to proceed with quote. 
Leave these settings as is and click **continue**:

![](https://raw.githubusercontent.com/drolsen/r2-periscope-lighting/master/assets/fab-05.jpg)

Next you will be shown a BOM list of the components you will be purchasing in bulk and the cost of each component. 
Leaving these options as they are, click **continue**:

![](https://raw.githubusercontent.com/drolsen/r2-periscope-lighting/master/assets/fab-06.jpg)

Last you will be shown a complete total of both PCB manufacturing cost and surface mount cost with an available "Send to card" button. As of 3/23/2022 you are looking at a cost of 125$ USD (plus shipping) to have X5 boards. Click "Send to cart" and proceed with checkout / payment.

![](https://raw.githubusercontent.com/drolsen/r2-periscope-lighting/master/assets/fab-07.jpg)

## Assembly (Please read entirely before assembly)

You will need the following for a single light kit:

- 11x - Standard 90deg pin headers
- 6x - Square 2mm x 7mm through hole RED LED
- 3x - Round 5mm flat top red LEDs
- 1x - Arduino pro-mini (comes with 90deg pins for programming)
- 1x - R-Series Periscope housing (https://www.thingiverse.com/thing:3580234)

Here is a BOM list of components: https://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=733D52BD54

RED round flat top LEDs found here: https://lighthouseleds.com/5mm-diffused-flat-top-led-red-ultra-bright.html

---

Start by breaking the PCBs at their perforated edges down into individual PCBs. Do a simple dry fit of all the PCBs ensuring that you have their orientations correct and the large pads where PCB faces meet can ultimately be soldered. If fitting seems tight, using a nail filer sand down the sides until fits snug.
[fab-06.jpg]

Once ready, begin by soldering in our 90 deg pins on the bottom and top boards and to our upload pins of arduino:
[fab-07.jpg] 
[fab-08.jpg] 

Great, now we are ready to mount the arduino to the top PCB, however we need to make sure the arduino is absolutly flush with the top PCB with no pin header plastic standoffs. To do this, we will first solder pins to the arduino, then remove these black standoffs and solder the arduino to the top PCB.

Start by breaking down our 17x standard straight pin headers into individual pins (not rows of two or more):
[fab-06.jpg]

Drop each pin header into the top PCB's Arduino pins and place the Arduino onto these pins:
[fab-07.jpg]

*DO NOT SOLDER ARDUINO HEADER PIN TO TOP PCB YET*

Solder each pin to the Arduino but not to the top PCB just yet.
[fab-08.jpg]

Once done and remove the Arduino from top PCB.
*DO NOT SOLDER ARDUINO HEADER PIN TO TOP PCB YET*

Now carefully pull the black plastic standoffs off each pin; once done put the Arduino back into the top PCB with it now sitting flush and finally solder the pins/arduino to the top PCB. Make sure to flip this top PCB over and trim away any pin legs for a clean finish.

Taking our square red through hole LEDS, and identify their cathode (-) / anode (+) pins; slot them into the front PCB's through holes forming the iconic 1 vertical, 3 horizontal, 2 vertical unique configuration. You might find it easier to keep them grouped together by using super glue on the faces that touch. Once happy solder them into place making sure they sit flush with the front PCB.

Last step is to identify all the touching edges of each PCB side where you will find large pads needing to be soldered.

## PCB Code Upload

Its important to keep code upload power and bottom PCB separate so we will first focus on uploading our code devoid of actually giving power to the bottom PCB's 5V/GND pins, but instead supply power to pro-mini alone as part of the code upload process. THESE TWO ARE DIFFERNT AND SHOULD NOT BE MIXED!

Reviewing the code, you have different options such as if sequences should be looped over, or retain a sequence until told to change, communication address etc. Make sure you read each option and are happy with your changes before we move onto uploading the code.

Here is how to upload code using a USB to Serial module (FTDI adapter) with the pro-mini:

https://www.youtube.com/watch?v=tKCiNepc6_4

Here is how to upload code using another Arduno Mega or Uno instead (my preferred method):

https://www.youtube.com/watch?v=YPW29i6IIh0

Both methods require you to hold down the reset button of the pro-mini prior to clicking upload to the code. Having clicked upload (while holding reset), you should see a message about code being compiled and then uploading; you want to release this reset button as soon as you see the code being uploaded, not while its being compiled.


## PCB Testing

Once you have successfully uploaded your code to the pro-mini its now a matter of simply running a 5V/GND through the bottom PCB hole(s) and into our 5V/GND pins.

You should now have a fully functional lighting PCB ready to be dropped into your periscope.
