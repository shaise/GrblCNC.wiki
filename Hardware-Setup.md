### Introduction
In order for a Gcode App to send commands to a CNC machine, some sort of hardware driver is needed in order to convert the GCode language into electric pulses that drives the CNC motors. There are two levels for this hardware. The interpreter that translates text GCode to electric pulses, and the power semiconductors that actually drive the motors. Most Chinese hobby CNC machines comes with the power drivers and relies on PCs with parallel ports to do the GCode interpretation. Software like LinuxCNC do exactly that. 
Since most PCs and certainly laptops no longer have parallel ports, other ways must be used to do this work.  
This can now be done using cheap, small micro-controller boards (much like Arduino)
The [BluePill](https://stm32duinoforum.com/forum/wiki_subdomain/index_title_Blue_Pill.html) was selected for its relative high performance (32bit arm based), its built in USB connection, and its very low price.
An adapter PCB was also designed so the controller can be plugged directly to the CNC's parallel port input.  
Although this was design to be used on a generic Chinese CNC3040, It can be used on any CNC with parallel port input.  
For other DIY CNC machines, the controller board can be connected directly using wires.  
### Here are the pin connections
![Pin Diagram](Media/pindiag.png)