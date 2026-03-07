## Sprint 1
### Target 
1) Submit the Project Overview
2) Setup the Yocto Repo
### Status
**Completed**
### Actions
1) I used the main repo (https://github.com/cu-ecen-aeld/final-project-karimsharabash) for the whole project development
2) I can use it now to build a full image for raspberry-pi now
3) I created two script for building and flashing
## Sprint 2
### Target 
1) Add Humidity Sensor Interface to the image
2) Add Pump Interface to the image
### Status
**Completed**
### Actions
1) I found that the Raspberry-pi doesn't have a ADC, so I used MCP3008 as an external ADC and communicating to it using SPI
2) I used SPIDEV driver module to send and receive SPI packages
3) I used LIBGPIO to control the MOSFET that controls the PUMP
## Sprint 3
### Target 
1) Integrating and Testing
2) Documentation and delivery
### Status
**Completed**
