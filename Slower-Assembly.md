# Most amount of soldering assembly option
Most amount of soldering is the least expensive route cause you are requesting the PCB manfacturer to not surface mount anything for you. Instead (along with blank PCBs) you are given a metal stencile that is used in conjunction with low temp solder and heat gun to surface mount self purchased components. This all before even assembiling the sides together, mounting arduino and applying power.

## Purchasing PCBs
Start by going to this link to the open source PCB file/editor: [coming soon]

Once there, simply click the fabrication -> One Click Order PCB/SMT in the editor:
[fab-01.jpg]
This will prompt a dialog to click ok and proceed with generated files over to JLCPCB manufacturer for you automatically. 
[fab-02.jpg]
Once on the JLCPCB quote start page we have a series of options we want to check off, please confirm your order looks like this:
[fab-03.jpg]

Near the bottom is a rollout section called "SMT Assembly". Disable this option now by clicking the toggle button and finally add to order to your card / checkout.

## Assembly (Please read entirely before assembly)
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
