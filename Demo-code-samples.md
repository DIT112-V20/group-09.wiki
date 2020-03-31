## [Milestone](https://github.com/DIT112-V20/group-09/milestone/10)
2 to 3 code samples using the smartcar_shield library that demonstrate the usability of smartcar_emul
  
Functional requirements:  
_App_   
* The system shall scan for cars in the erea via bluetooth and LAN/Wifi
* The system shall allow the user to connect to a single real car
* The system shall allow the user to control the car  
* The system shall allow the user to terminate the connection at any time

_Car_   
*  The system shall allow for a bluetooth connection on start up
*  The system shall follow commands send over bluetooth
   *  The system will expose a common interface for control
   *  The system shall allow per wheel acceleration
*  The system shall handle disconnects gracefully

Non-functional requirements:  
_App_   
* Will follow android design patterns  
* Controlls will be "game" like and easy to use 
  
_Car_  
* Connection will be as low-latency as possible  
