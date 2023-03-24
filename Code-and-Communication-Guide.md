Its important to keep code upload and load power separate so we will first focus on uploading our code devoid of actually giving power to the bottom PCB's 5V/GND pins, but instead supply power to pro-mini alone as part of the code upload process. THESE TWO ARE DIFFERNT AND SHOULD NOT BE MIXED!

Reviewing the code, you have different options such as if sequences should be looped over, or retain a sequence until told to change, communication address etc. Make sure you read each option and are happy with your changes before we move onto uploading the code.

Here is how to upload code using a USB to Serial module (FTDI adapter) with the pro-mini:

https://www.youtube.com/watch?v=tKCiNepc6_4

Here is how to upload code using another Arduno Mega or Uno instead (my preferred method):

https://www.youtube.com/watch?v=YPW29i6IIh0

Both methods require you to hold down the reset button of the pro-mini prior to clicking upload to the code. Having clicked upload (while holding reset), you should see a message about code being compiled and then uploading; you want to release this reset button as soon as you see the code being uploaded, not while its being compiled.