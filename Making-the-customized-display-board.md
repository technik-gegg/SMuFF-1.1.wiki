## Customized display board for the SKR mini V1.1

To make this board, you'll need the folowing: 
* a [6 x 4 cm prototype board](https://www.roboter-bausatz.de/en/diy-electronics/diy-accessories/prototyping-boards/1067/double-sided-perforated-grid-circuit-board-4-x-6-cm)
* the 0,96" [OLED](https://www.roboter-bausatz.de/en/diy-electronics/extension-modules/modules/displays/1663/0.96-oled-display-weiss-i2c/iic/twi-128x64-pixel-fuer-arduino)
* a [rotary encoder](https://www.roboter-bausatz.de/en/diy-electronics/extension-modules/modules/input/36/drehencoder/drehgeber-ky-040-modul)
* a piezo buzzer
* two 10K resistors
* a 5x2 connector
* a micro switch (optional)
* a couple of wires.

## Layout of the board
Here's what the board looks like:

![PCB](https://github.com/technik-gegg/SMuFF-1.1/blob/master/images/LCD-top.png)
![PCB](https://github.com/technik-gegg/SMuFF-1.1/blob/master/images/LCD-back.png)
![PCB](https://github.com/technik-gegg/SMuFF-1.1/blob/master/images/LCD-front.png)

Place all parts exactly where they show up in the image. So they will fit perfectly when mounted to the case top.

All parts are soldered directly onto the prototype board. Before you place and solder the OLED, make sure you have placed, soldered and wired up the buzzer. Make sure the contacts of the buzzer don't interfere with the electronics on the back of the OLED. Some sort of isolation won't hurt.

## Schematics
In the [schematics](https://github.com/technik-gegg/SMuFF-1.1/blob/master/Schematics/SKR%20mini%20LCD%20board/SKR%20mini%20LCD%20board.pdf) you'll see how to wire this board up.
Since there are not much parts on this PCB, it's not very complicated. Just be careful not to exchange or short +5V and GND. Measure twice before you connect the display to the controller.


