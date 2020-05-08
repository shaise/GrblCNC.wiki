### Setup for configuration  
Before running the CNC, the the CNC driver must be configured. If it is still connected, disconnect the ST-Link programmer from the board. It will not be needed until a new firmware is available.  
As said, the driver is based on grblHal firmware, as the original grbl is rather limited.  
Connect the driver to the PC using a standard USB to USB micro cable. The driver need not be connected to the CNC machine at this stage. Let Windows recognize the device, if all is good, it will appear at the device driver as a new COM port device.

### Running the software
It time to lunch the software. Make sure you downloaded and extracted the [latest release of grblCNC](https://github.com/shaise/GrblCNC/releases). From the release folder run GrblCNC.exe. After the program is lunched, it will search for the grbl Driver, once found, the ![grbl icon](Media/GCB_Grbl.png) will become green, meaning a successful connection is made.  
This is what should be seen:  
![Main Screen](Media/GC_Main.jpg)  

