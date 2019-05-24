## Interfacing the Duet3D boards (WiFi, Ethernet, Maestro)

The Duet3D are powerful and versatile controller boards for 3D printers. They feature a lot of functions out-of-the-box.
One unique feature is, that you can program these using GCode macro files located on the SD-Card. 

Though, one important thing is missing: Connectivity!

As of now, the Duet3D controllers do not enable you to establish a bidirectional connection to other devices via a standard serial interface. Even though there are serial ports available (i.e. if you're not using a LC display) these cannot be controlled via the GCode macros mentioned above.

The only way to send/read data from within a GCode macro is to utilize the I2C a.k.a TWI (Two Wire Interface), using the **M260** GCode (as explained here: [M260 Gcode](https://duet3d.dozuki.com/Wiki/Gcode#Section_M260_i2c_Send_and_or_request_Data)).
So, instead of forking the publicly available firmware code and adding such features, I've decided to take the other route and to communicate over the I2C.

Therefore we'd need an simple I2C to UART converter, which is available on the market in various packages. Though I've decided to make it a bit more versatile by using an ESP microcontroller as the converter.
That's because the microcontroller is easier to modify in case one needs some special features and mostly cheaper than a proprietary converter PCB solution.

### Update
**In the world of interfaces, microcontrollers as well as the mind of developers things can change quickly. Hence, the interface has now got it's own Git repository for quite some reasons.
Please head over to [the SMuFF-Ifc repositiory](https://github.com/technik-gegg/SMuFF-Ifc) for further details.**


## Configuration 
My Duet3D is configured in that way, that the **E1 stepper** motor is the main extruder. To combine both devices in the best possible way, I've connected the extruder stepper driver (E1 terminal) to the Feeder stepper motor of the SMuFF. The E1 endstop of the Duet3D connects directly with the [SMuFF-Ifc](https://github.com/technik-gegg/SMuFF-Ifc) board.
The SMuFF is responsible for the filament selection, whereas the Duet still handles the loading/unloading and feeding of the filament during the print.

At the time of writing this instruction, the Duet3D firmware version is **2.02** with the 2.03 in the making. The developers announced that version 2.04 will have the option of conditionals, loops etc. which will ease the handling and programming of macros a ton (so we all hope :o). In this sense ... stay tuned for things to come.


## Duet3D macros
Here you will find a [ZIP file](https://github.com/technik-gegg/SMuFF-Ifc/tree/master/scripts%20Duet3D) containing a set of macros used for tool changing.
For a better understanding which script does what, I've added this graph of the script workflow.


![Scripts workflow](https://github.com/technik-gegg/SMuFF-1.1/blob/master/images/Scripts%20Workflow.png)

Please don't forget to put in the right extraction distances in toolload.g / toolunload.g in order to meet your machine configuration (length of bowden-tube etc.). 
