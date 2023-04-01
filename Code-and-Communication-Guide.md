## Congratulations!
If you have made it to this point, you have successfully assembled a light kit are you are now ready to upload some code to it.
To start, [go to the code folder](https://github.com/drolsen/r2-periscope-lighting/tree/master/PeriscopeLightsCode) and download a copy of the Arduino `.ino` file.

Once you have the code file, its a matter of opening the code up in the Arduino IDE and ensuring you have installed the [Adafruit NeoPixel Library](https://github.com/adafruit/Adafruit_NeoPixel) to your local Arduino instance.

Great you are now ready to start uploading!

## POWER WARNING!
It is **VERY** important that you do not have power running to the 5V/GND pins next to ABC located on the back PCB, while also running power through the upload pins directly on the Arduino at the same time.

**Only one, or the other should ever be plugged in at any given time, never the same time!!**

For uploading code, we are only focused on the Arduino's uploading pins:
![](https://github.com/drolsen/r2-periscope-lighting/raw/master/assets/336648805_155341664117025_93847598374509q8374_n.jpg)

## Connecting & Uploading
There are two ways to upload code to the Arduino pro-mini. I personally prefer the second option simply cause I never can seem to find my FTDI adapter. But hey, OPTIONS right!?

### Connection Types
- [FTDI Adapter](https://www.youtube.com/watch?v=tKCiNepc6_4)
- [Using Arduino Mega or Uno as a uploader](https://www.youtube.com/watch?v=YPW29i6IIh0)

Both methods require you to make sure you have Pro-mini selected in Arduino IDE and correct port number.

### Uploading
Hold down the reset button of the Arduino pro-mini while the code is compiling; once you see it say "uploading" release the reset button and you should see code starting to upload. 

## Options
If you haven't already seen, at the top of the [`.ino` Arduino code file](https://github.com/drolsen/r2-periscope-lighting/tree/master/PeriscopeLightsCode) you downloaded, there are a bunch of options such as speeds, default mode, communication type, colors etc. 
Feel free to tweak the code to your liking and upload alterations till your hearts content.

Option | Type | Description | Values
--- | --- | --- | ---
`MODE` | Byte | Defines which of the 8 lighting sequences you would like the light kit to use by default when starting up. | 1 through 10
`COMTYPE` | Byte | Defines if you will be sending commands to the lights using legacy ABC pins, or RX/TX pins. | 0 for ABC, or 1 for RX/TX
`BRIGHTNESS` | Int | Defines how bright you want the RGB LEDs to be. | 0 through 255

#### MODE
* 1 = FullCycle 
* 2 = FullOff
* 3 = ObiWanLights
* 4 = YodaLights
* 5 = SithLights
* 6 = SearchLights
* 7 = DagobahLights
* 8 = SparkelLights
* 9 = FullOn
* 10 = COM Debug (Left, center and right sides will light up based on ABC pin grounding)

#### COMTYPE

Original IA periscope boards and newer uppity spinner boards use a ABC communication type that is a 8 bit binary solution where pulling down A, B or C pin down to ground requests one or another light sequence. 

Here is the pin grounding combinations if needed:

A | B | C | Sequence
--- | --- | --- | ---
1 | 1 | 1 | Full Cycle
1 | 1 | 0 | Full Off
1 | 0 | 1 | ObiWan Lights
1 | 0 | 0 | Yoda Lights
0 | 1 | 1 | Sith Lights
0 | 1 | 0 | Search Lights
0 | 0 | 1 | Dagobah Lights
0 | 0 | 0 | Sparkel Lights

Alternative communication is RX/TX communication which allows you to send commands to the lights. 
(Please note that when using RX/TX COMTYPE, the A and B pin on back PCB turns into RX & TX.) 

Here is a list of RX/TX commands:

Command | Sequence
--- | ---
:PL1 | Full Cycle
:PL2 | Full Off
:PL3 | ObiWan Lights
:PL4 | Yoda Lights
:PL5 | Sith Lights
:PL6 | Search Lights
:PL7 | Dagobah Lights
:PL8 | Sparkel Lights
:PL9 | Full On (Debug)

## Fixed Mode
If you happen to only want to run one or another light mode consistently, devoid of any communication to change the modes.
You will want to set `COMTYPE = 1` and keep it under RX/TX to avoid being subjected to the default state of ABC pin's `1, 1, 1` (aka full cycle mode) state while nothing is plugged in to them. 

Under RX/TX COMTYPE, simply set your `MODE` number in code and upload.

(Please note that this route means you will be responsible for creating your own custom solution around being able to turn on and off the lights via power upstream from the lights.)

## Done
Once ready and happy with code, I recommend you next move onto the [final guide about light diffusion](https://github.com/drolsen/r2-periscope-lighting/wiki/Light-Diffusion), directing & blocking while running in periscope housing.