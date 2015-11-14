Are you sick of typing the same keyboard combinations or text over and over again?
You might find the solution here!

RapidCoding is a piece of hardware which allows you to speed up repeating tasks like typing "if()" and so on. Basically it is a FABI, configured to press your personal shortcuts.

The current hardware is a prototype, made of wood. If you prefer an acrylic glass housing, a suitable design file is available [here](https://github.com/asterics/FABI/blob/master/Case%20Designs/rapid_coding.cdr).

## Hardware

I had a piece of spruce wood at home, so I used this material for the first prototype. Unfortunately, I don't have very good tools for drilling 30mm holes (necessary for the buttons), so it doesn't look that professional.

How to built your own RapidCoding device:

* Grab a piece of wood
* Cut it to 370x100mm
* If you want a sophisticating device: engrave something (I engraved the hackaday logo). You can use
![Piece of wood as the RapidCoding housing, with the template for the hackaday logo, which is engraved](https://github.com/asterics/FABI/blob/master/img/1.jpg "Raw piece of wood, with the template of the hackaday logo to be engraved with the shown Dremel tool")
* Drill 6 holes for the buttons (diameter: 30mm). In my case, I used a 6mm drill. The result is not perfect, because the small bases broke (as seen in the picture).

![RapidCoding with mounted buttons and engraved hackaday logos](https://github.com/asterics/FABI/blob/master/img/2.jpg "RapidCoding with mounted buttons and engraved hackaday logos")

* Glue the microcontroller to the wood
* Solder all seven wires to the microcontroller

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



## Configuration

![Settings for an US keyboard, described in the text](https://github.com/asterics/FABI/blob/master/img/FabiGUI1.png "Settings for US keyboard layout")
![Settings for a German keyboard, described in the text](https://github.com/asterics/FABI/blob/master/img/FabiGUI2.png "Settings for German keyboard layout")

### Remarks on keyboard layouts

## Outlook



