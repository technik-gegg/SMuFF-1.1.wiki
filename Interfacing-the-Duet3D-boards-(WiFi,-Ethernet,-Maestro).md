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
Here's now a set of macros used to change the filament. For a better overview, the SMuFF macros are stored in the SMuFF subfolder of the /macros folder.
The order follows the workflow the Duet3D macros are using.

### 0:/sys/tfree0.g
Gets called by the Duet3D when a tool change is pending in order to release the old tool first.

Please note: You have to add one macro for each tool defined (i.e. tfree1.g, tfree2.g, tfree3.g etc.) in the **/sys** folder.
Nevertheless, all marcos will contain this content:
```
M98 P"/sys/toolchange.g"
```

### 0:/sys/toolchange.g
This is the main macro called by all tfree*x*.g macros. It basically unloads the filament.
```
;***************************************************
; Called from within tfreeX.g
;
; Prepare tool change (always the same)
;***************************************************
M83			; set extruder to relative (a must!)
G1 E-5 F9000		; retract 5mm to avoid oozing
;***************************************************
; Move to tool change position
; (change X, Y and Z coordinates and retraction 
; speed 'F' as needed)
;***************************************************
G91			; switch to relative positioning
G1 Z15			; lift nozzle
G90			; switch to absolute positioning
M564 S0			; unlimit axes
G1 X-33 Y140 F8000	; go to change position
G1 Z35			; move Z down for purge
G1 E-70 F500		; retract slowly from nozzle
G4 S3			; pause
;***************************************************
; Unload filament from bowden
; (change length 'E' and speed 'F' as needed)
;***************************************************
G1 E-560 F5000		; unload filament from hotend
M400			; wait for movement to complete
;***************************************************
; Retract from Selector (always the same)
;***************************************************
G1 E-70 F1000		; retract out of selector (usually 70mm on the SMuFF)
M400			; wait for movement to complete
```
The main task of this macro is to retract the filament from the nozzle with building a pointy tip on the filament. You may have to play around with the retraction distances to get the best result.

### 0:/sys/tpre0.g
Gets called by the Duet3D to load the new tool. 
Please note: You have to add one macro for each tool defined (i.e. tpre1.g, tpre2.g, tpre3.g etc.) in the **/sys** folder.
```
;***************************************************
; Send an according command to the SMuFF
;***************************************************

;***************************************************
; Either via TWI/I2C...
;***************************************************
;M260 A"x58" B84:48:13:10	; send 'T0\r\n' to SMuFF via TWI

;***************************************************
; ... or via the Serial connection
;***************************************************
M118 P2 S"\sT0\n"		; send 'T0\n' command to SMuFF-Ifc

;***************************************************
; and then wait... 
;***************************************************
M98 P"/macros/SMuFF/WaitLoad"
```
The only difference of each macro is the tool number, which has to be set accordingly (T1, T2, T3, ...) in the call.
This depends on which interface you use (see [SMuFF-Ifc](https://github.com/technik-gegg/SMuFF-Ifc) for details).

### 0:/macros/SMuFF/WaitLoad
This macro is called after the tpre*x*.g macro and will wait for the trigger of the Selector coming from SMuFF.
```
;***************************************************
; Called from within tpreX.g
;
; Basically: Wait for the SMuFF to trigger "Selector ready"
;***************************************************
G4 S2			; wait 2 seconds (remove this if you're in a hurry)
M118 S"SMuFF: waiting for Selector..."

M577 E1 S0		; wait for SMuFF to pull the trigger

M118 S"SMuFF: Selector set..."
G4 S2			; wait another 2 seconds
;***************************************************
; Move on with loading in tpostX.g
;***************************************************
```
**Please notice: If something doesn't work as expected, the Duet3D will wait infinitely to get the E1 signal (M577). In this case, only a full reset will bring it back to normal operation.**

### 0:/sys/tpost0.g
Gets called by the Duet3D to finish up the loading of the new tool. 

*I'm starting a purge here, since I don't want to waste material on a purge tower. Feel free to remove the according section if you do work with a purge tower.*

Please note: You have to add one macro for each tool defined (i.e. tpost1.g, tpost2.g, tpost3.g etc.) in the **/sys** folder, although the content is always the same.
```
M98 P"/sys/toolpurge.g"
```

### 0:/sys/toolpurge.g
This is the main macro used for feeding the new filament and for purging.
```
;***************************************************
; Called from within tpostX.g
;
; Prepare tool change (always the same)
;***************************************************
M83			; set extruder to relative (a must!)
G1 E35 F300		; load filament slowly on SMuFF
G1 E35 F1000		; load filament a bit faster on SMuFF
M577 E0 S1		; wait for feeder endstop (optical = S1, mechanical = S0)
G4 P500			; pause a bit
;***************************************************
; Load filament into the bowden
; (change the length 'E' as needed)
;***************************************************
G1 E570 F5000		; extrude to hotend
M400			; wait for movements to complete
;***************************************************
; Heat up to the temperature needed and load filament
; into the hotend
; (change the length of the hotend 'E' as needed)
;***************************************************
M116 H1			; wait for extruder to reach temperature
G1 E70 F500		; extrude to nozzle
;***************************************************
; Purge filament
; (change length of the purged material 'E' as needed)
;***************************************************
G1 E200 F300		; purge out old filament
M400			; wait for move to finish
;***************************************************
; Clean the nozzle after purging
;***************************************************
G1 Z12.5		; lower Z axis and clean the nozzle by moving the bed
G1 Y30 F20000		; I'm not going to comment this
G1 Y100 
G1 Y30 
G1 Y100 
G1 Y30 
G1 X9 F5000
M564 S1			; limit axes again
;***************************************************
; Extrude a bit of the filament 
;***************************************************
G1 E0.5 F300
;***************************************************
; Print continues...
;***************************************************
```
Please don't forget to put in the right extraction distances in order to meet your machine configuration. 
The last **G1 E200** is actually the purge itself. With bright filaments this length might be a bit more , with darker filaments you may not need as much.
Also, from G1 Z12.5 on the Duet3D is supposed to clean the nozzle by pulling the nozzle over a brass brush a couple of times. Adopt those lines to the conditions of your printer/environment.
