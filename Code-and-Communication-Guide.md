## Congratulations!
If you have made it to this point, you have successfully assembled a light kit are you are now ready to upload some code to it.
To start, [go to the code folder](https://github.com/drolsen/r2-periscope-lighting/tree/master/PeriscopeLightsCode) and download a copy of the arduino `.ino` file.

Once you have the code file, its a matter of opening the code up in the Arduino IDE and ensuring you have installed the [Adafruit NeoPixel Library](https://github.com/adafruit/Adafruit_NeoPixel) to your local Arduino instance.

Great you are now ready to start uploading!

## Connecting
It is VERY important that you do not have power running to the 5V/GND pins next to ABC located on the back PCB, while also running power through the upload pins directly on the Arduino. Only one, or the other should be plugged in at any given time, never the same time.

There are two ways to upload code to the Arduino pro-mini.

- [FTDI Adapter](https://www.youtube.com/watch?v=tKCiNepc6_4)
- [Using Arduino Mega or Uno as a uploader](https://www.youtube.com/watch?v=YPW29i6IIh0)

Both methods require you to make sure you have Pro-mini selected in Arduino IDE and correct port number.

## Uploading
Hold down the reset button of the Arduino pro-mini while the code is compiling; once you see it say "uploading" release the reset button and you should see code starting to upload. 

## Options
If you haven't already seen, at the top of the `.ino` Arduino code file you downloaded, there are a bunch of options such as speeds, default mode, communication type, colors etec. Feel free to tweak the code to your liking and upload alterations till your hearts content.

### Brightness
Defines how bright you want the RGB leds to be. A max of 255 is full bright, 0 is off.

### COMTYPE
Defines if you will be sending commands to the lights using legacy ABC pins, or RX/TX pins.
Note: If you are going to be using RX/TX communication, the light kit is anticipating a simple 1 - 9 number to change sequences. If you are using ABC pins, its expected a larger system for the lifter will be maintaining the grounding of these pins to change sequences.

### MODE
Defines which of the 8 lighting sequences you would like the light kit to use by default when starting up.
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

