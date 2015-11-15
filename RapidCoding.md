Are you sick of typing the same keyboard combinations or text over and over again?
You might find the solution here!

RapidCoding is a piece of hardware which allows you to speed up repeating tasks like typing "if()" and so on. Basically it is a FABI, configured to press your personal shortcuts.

The current hardware is a prototype, made of wood. If you prefer an acrylic glass housing, a suitable design file is available [here](https://github.com/asterics/FABI/blob/master/Case%20Designs/rapid_coding.cdr).

## Hardware

To built your own RapidCoding device, you need following parts:

* 1 compatible microcontroller board. FABI currently supports either a Teensy++ 2.0 or an "Arduino Pro Micro" (Arduino clone, [Aliexpres](http://www.aliexpress.com/item/Mini-Leonardo-Pro-Micro-ATmega32U4-5V-16MHz-Module-For-Arduino-Best-Quality/32284746884.html?spm=2114.01020208.3.2.HQbOPU&ws_ab_test=searchweb201556_7_79_78_77_91_80,searchweb201644_5,searchweb201560_9) )
* 6 buttons. You can use all buttons with a NO configuration (normally opened, [Aliexpress](http://www.aliexpress.com/item/10-PCS-lot-30mm-Round-Arcade-Push-Button-with-plastic-switch-Perfect-Replace-SANWA-OBSF-30/1487265927.html?spm=2114.01020208.3.40.eDHMww&ws_ab_test=searchweb201556_2_79_78_77_91_80,searchweb201644_5,searchweb201560_9))
* About 40cm of flat wire (at least 7 pins)
* Wood or acrylic glass for the housing. Spruce wood might be easy to work with, but it is very fragile.

All in all, the material costs are about 10-15$.

I had a piece of spruce wood at home, so I used this material for the first prototype. Unfortunately, I don't have very good tools for drilling 30mm holes (necessary for the buttons), so it doesn't look that professional.

How to built your own RapidCoding device:

* Grab a piece of wood
* Cut it to 370x100mm
* If you want a sophisticating device: engrave something (I engraved the hackaday logo). You can use
![Piece of wood as the RapidCoding housing, with the template for the hackaday logo, which is engraved](https://github.com/asterics/FABI/blob/master/img/1.jpg "Raw piece of wood, with the template of the hackaday logo to be engraved with the shown Dremel tool")
* Drill 6 holes for the buttons (diameter: 30mm). In my case, I used a 6mm drill. The result is not perfect, because the small bases broke (as seen in the picture).

![RapidCoding with mounted buttons and engraved hackaday logos](https://github.com/asterics/FABI/blob/master/img/2.jpg "RapidCoding with mounted buttons and engraved hackaday logos")

* Glue the microcontroller to the wood
* Solder all seven wires to the microcontroller. The button pins on the Arduino clone are pin 2 to 7.

![Closeup of the mounted microcontroller board, an Arduino compatible Pro Micro](https://github.com/asterics/FABI/blob/master/img/6.jpg "Arduino compatible Pro Micro with soldered flat cable")

* You might use Scotch tape to fix the wires until they are glued at the end
* Solder the wires to each button (one signal and one GND wire). If you don't want to split up the flat cable each button, tap the GND wire. Just use your solder iron to burn the isolation.


![Closeup of one button and the cables](https://github.com/asterics/FABI/blob/master/img/3.jpg "Mounted button with the flat cable")
![Closeup of the middle button with the GND tap](https://github.com/asterics/FABI/blob/master/img/4.jpg "Middle button with GND tap")

* Glue the wires to the wood
* **FINISHED:**

![Full picture of the RapidCoding bottom side](https://github.com/asterics/FABI/blob/master/img/5.jpg "Bottom side")
![Rapidcoding placed on my office desk](https://github.com/asterics/FABI/blob/master/img/9.jpg "RapidCoding on my desk")


## Software

The initial firmware upload is straight-forward. Open the Arduino Sketch (located [here](https://github.com/asterics/FABI/tree/master/FabiWare), set the correct board (the Arduino clone uses "Arduino/Genuino Micro") and press "Upload".

If you have further questions, consult the [manual](https://github.com/asterics/FABI/blob/master/FABI%20flexible%20assistive%20button%20interface.pdf).

## Configuration

The key configuration of the FABI firmware is done via the Settingsmanager. The executable is available [here](https://github.com/asterics/FABI/releases/download/v1.0/FabiGUI.exe).
The software is currently running on Windows only. A GTK version is planned.

The GUI allows you to set different functions for each of the six buttons. For RapidCoding, you need the options "Write Text" and "Press keys":

* **Write Text**:
If the corresponding button is pressed, this text is sent to the host. By now, it is not possible to use any escape characters (like \n), but we are working on that.

* **Press Keys**:
This option allows you to assign a complete key combination to a button. A possible variant: CTRL+ALT+DEL. In my case, I used this option for the brackets. The reason is the keyboard layout problem (described later).


Some example settings for the brackets only are shown in the following pictures. If you are lucky and you are used to an US layout, you can use the first setting. Other layout types might have different settings than the shown, these settings are for a German keyboard layout.

![Settings for an US keyboard, described in the text](https://github.com/asterics/FABI/blob/master/img/FabiGUI1.png "Settings for US keyboard layout")
![Settings for a German keyboard, described in the text](https://github.com/asterics/FABI/blob/master/img/FabiGUI2.png "Settings for German keyboard layout")

### Remarks on keyboard layouts



## Outlook

There are still some disadvantages/bugs of the GUI, these should be fixed.
Unfortunately, I can't change the problem with the keyboard layouts.

For the near future: I will manufacture one RapidCoding board made of acrylic glass. The pictures will be added here.

If you have anything to contribute (either a found bug, improvement ideas or anything else), please use the Github issue page!

**Hope you have fun!**