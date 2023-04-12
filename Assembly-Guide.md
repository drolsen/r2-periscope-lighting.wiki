Once you have your PCB's in hand its time to start assembling a kit. 

**PLEASE READ THE WHOLE GUIDE BEFORE YOU START!**
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336650088_955661678923347_95887453174213963_n.jpg?raw=true)

## Components
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336858418_887466352534189_1731890954181260684_n.jpg)

You will need the following:
- 1x - R-Series Periscope housing
- 11x - [Standard 2.54mm pitch 90 degree pin headers](https://www.amazon.com/Uxcell-a15062500ux0349-Single-40-pin-Breadboard/dp/B01461DQ6S/+right+angle%2Cindustrial%2C138&sr=1-9)
- 22x - [smaller 2mm pitch 90 degree pin headers](https://www.amazon.com/dp/B099J6SGN7)
- 6x - [Square 2mm x 7mm leds](https://www.mouser.com/ProductDetail/749-R7HD)
- 3x - [Standard 5mm flat top red leds](https://lighthouseleds.com/5mm-diffused-flat-top-led-red-ultra-bright.html)
- 1x - [Arduino pro-mini](https://www.amazon.com/gp/product/B00E87VWQW)
- 3x - [Female to Female Black 2" Jumper Wires](https://www.digikey.com/en/products/detail/pololu-corporation/3830/10451000)
- 3x - [Female to Female Red 2" Jumper Wires](https://www.digikey.com/en/products/detail/pololu-corporation/3832/10451001)
- 3x - [M3 Rubber Damper](https://www.amazon.com/dp/B071RP443J)

## Tools
- Soldering Iron
- Thin/Small Solder (recommend 0.3mm)
- Wire snips
- Needled-nose plyers
- Jumper Wires
- Super Glue
- Metal File
- Nail Clippers


## Breaking out sides
The PCB sides come on a single board ready for you to break out each side (front, back, left, right).
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336583348_1359087688268393_5020265776512630754_n.jpg)

If you have not done so already, begin breaking out each side by pushing on the end of a side until it starts to twist and break away at the pre-designed perforated gaps.

Once you have broke out each side, its time to clear up the edges of each one. Using our metal file, go slow and file away the remains of our breakout perforated edges:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337326929_697354182076062_739278119979212391_n.jpg)

After you are done cleaning up all the edges we can proceed with the assembly.

## Back PCB
We will start by mounting our Arduino pro mini microcontroller to the back PCB.

Take the pins that came with your Arduino(s), and break up 17 individual pins. 

Then drop the 17 individually broken up pins into the back PCB through holes like so:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336646238_229451316157610_1500926734936999446_n.jpg)

Next, take our Arduino pro min and drop it on top the pins like so:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336654507_557893633128408_7048110893152010657_n.jpg)

**STOP!! DO NOT SOLDER THE PINS TO THE BACK PCB YET, ONLY SOLDER ARUINO ONTO PINS FOR NOW!!**

Great, now we will want to solder the Arduino pro mini to these pins it is resting on. 
We do NOT want to solder the pins to the back PCB just yet, so hang tight and only focus on soldering the pins to pro mini.

Ok, once you have soldered all the pins onto the pro mini, lift the pro mini and pins up off the back PCB like so:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336630692_2085747125148480_5399964535549881073_n.jpg)

Great, now using some needle-nose plyers, start carefully pulling off the black plastic standoffs under each newly soldered pin:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337509834_1648580835579013_2345284703102061359_n.jpg)

Once done removing plastic standoffs, grab 4x 2.5mm pitch 90 degree pin headers and solder on the programing pins for our arduino.
You want pins for RX, TX, GND, VCC pins here:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336953458_753239979686228_8079525611871128589_n.jpg)
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336648805_155341664117025_7592663786943222012_n.jpg)
(note pictures show 5 pins, but latest version of PCBs actually calls for only 4 pins)

Now that we have all the standoffs for each pin removed AND soldered on our programing pins, lets place the Arduino pro mini onto the back PCB again, but this time (without standoffs) it should slide all the way down leaving it much more flush with back PCB than before:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336629106_527774112630229_1906755230113006917_n.jpg)

Now turning over the back PCB, you will want to finally solder the pins and Arduino to this back PCB.
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336676215_763743515095781_526933514709805942_n.jpg)

## Side PCBs
Ok, next we will want to install our corner pin headers to our side PCBs.
Using 2mm pitch 90 degree pin headers, breakout two rows of 5 pins, and two rows of 6 pins and solder them respectively onto the side PCBs like so:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337131278_3404263986559335_6530123598595243677_n.jpg)
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337437426_1242780033338704_8607743882371158958_n.jpg)
Once done, give these pins a haircut as well.

**Its very important you pay very close attention to how I have the pins oriented in the picture above. One set has the longer sets going through the holes, while the other set has shorter legs. Please be mindful of this on both sides as it is very intentional and will mess alignment up when joining sides together if not done correctly!**

## Power/COM & LED Pins (Back PCB)
Only after you have attached the sides to the back, do we want to return to the back PCB and solder in the remaining pins for power, coms and back red leds.
 
Using more of the 2.5mm pitch 90 degree pin headers, we will solder in the remaining back PCB's pins found at the top (pins should be aiming down).
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337606039_520542230283870_7820957651189155970_n.jpg)
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336978709_178584938370956_5981600598084434066_n.jpg)

These pins are for back RED LEDs and our main power / communication once done.

And finally we give our back PCB a haircut (carefully as to not twist or bend pins while cutting):
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336802224_611826760356297_9049021178184410833_n.jpg)

## Front PCB
Using our square RED LEDs and our front PCB, we want to layout a pattern like so:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336656577_208245721811248_5027375010276381382_n.jpg)

Please make sure you are installing these LEDs polarity correctly before soldering. 
Typically the longer leg of the two is positive, while the shorter leg is negative. 

Once you have this pattern completed in the correct polarity for each LED, I would recommend using a small rubber band for hair to hold the LEDs together as a group while you solder them onto the front PCB. If it helps, superglue to hold the pattern down to the front PCB also works, however while solder it will release fumes that will make chopping onions feel like a walk in the park.. so be careful!

## Joining our PCB Sides
At this point we should now be ready to start building up the sides into our final "box" shape.
I like to start by soldering the side PCBs to the back PCB like so:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/330140581_1176772722986566_4878100854022843440_n.jpg)

Please note that I do use a few daps of super glue to hold the sides in place while soldering them to the back PCB. I would recommend you do this as well as it adds needed rigidity to the overall structure of the kit once completed.

Next, we soldering the front PCB on to the sides & back completing our final shape. 
I here as well used super glue to hold front in place while soldering add needed rigidity to the over all shape once completed:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336612819_212626751346607_8498144002809746139_n.jpg)
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336674563_130055486537326_960620624127797083_n.jpg)

Give our PCB a final haircut (again carefully making sure you don't twist or bend pins as you cut):
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/336974737_1384300059000098_4011215609476208007_n.jpg)

## Protecting PCB & Spacers
The front red square LEDs are much longer than the front hole they will be sticking through. If light PCB is push all the way forward when in housing, these red square LEDs will stick out too far. Further more, and most importantly the front PCB has exposed pins that if it makes contact with metal housing, will short out very quick. We can solve both issues easy:

### Spacers
To retain a flush front with the red LEDs like so:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/338622038_1027298345303575_6589060000439139115_n.jpg)

I recommend some simple 3M foam tape and creating a spacer with it:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337635398_736080121514694_4125993924179733837_n.jpg)

Simply cutting 4 little squares, make two stacks on either side like the above photo. 
Ensure that you make these squares cover up the solder points on the front as this will prevent any shorting out when applying power.

Once PCB is placed in the periscope housing you should have the needed spacing and no power shorts with the metal housing:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337102311_602154998597523_8643629842244105431_n.jpg)

## Back LEDS
Next lets prepare our flat round back LEDs for our housing and light kit.

### Trimming Brims
The back flat round RED LEDs come with a brim:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337684261_688680399613634_2446779014030799641_n.jpg)

This brim will need to be trimmed off using some nail clippers:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337607260_1281717002421008_2037735765306753811_n.jpg)

### Installing Damper Grommets
Next; using M3 Rubber Dampers start pushing each LED into the dampers like so:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337642645_714867343767022_3792772655546986690_n.jpg)
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/330237637_755844602558149_2887679224350733266_n.jpg)
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337076968_3467573620138446_7653698219763336375_n.jpg)
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337446692_172143675710304_596749577539224145_n.jpg)

### Trimming Legs & Wires
Next, trim the legs of the LEDs to each be shorter but still leave one leg longer than the other to help indicate polarity.

Once trimmed, connect one red and one black 2" jumper wire to each LED (please note mine are DIY, you should really consider ones in BOM above):
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337430665_1330191880890299_2164580880244630802_n.jpg)

### Installing
Push the whole thing into each of the three holes. I found that rocking up and down works the best here, and to never twist.
These dammpers are pretty thin rubber so its very important you have trimmed the brims off the LEDs prior to pushing these in or you will cut the rubber.
Likewise, twisting motion will also cut the rubber so only rock them into place:

![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337527989_3113629652270110_7860070083218704774_n.jpg)
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337577293_957165888985803_4228707793538416339_n.jpg)
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/338732983_586520080075125_6736982428985907376_n.jpg)

Once you have all three round flat top RED LEDs with dampers installed in the back we simply connect each LED's wires up two 5V/GND pins on the back of the PCB:
![](https://github.com/drolsen/r2-periscope-lighting/blob/master/assets/337053296_767745125006024_4273821033584691869_n.jpg)


## Done
[Now lets head over to the code guide and see this in action!](https://github.com/drolsen/r2-periscope-lighting/wiki/Code-and-Communication-Guide)