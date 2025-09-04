This involves the commissioning of the ESP32. 
## preparations
You should have the hardware ready with software installed ([see hardware]()). <br>
Now you can power up the ESP32. If your ESP32 already has wificredentials from a previous project you should wipe them first using the button. ([Look here]())

## connect to wifi network
If your device is powered the first time, the led lights up continuously. This means that it is not connected to a network and an accesspoint is opened. Open the network settings on a pc/laptop/smartphone and connect to a network 'ESP32-ECU'. When prompted for a passwd this is 123456789. When connected, open a webbrowser and go to '192.168.4.1
Now you'l get a form where you can fill-up your wifi credentials.<br>
**admin password:** This password is needed to access the webinterface of the ESP32-ECU. (default 0000).<br> 
**security level:** This value is used to set the security level. 7 will work in most cases.<br> 

Follow the on-line instructions, when done your ESP-ECU is connected and you'l know its ip. The led flashes 3 times at reboot, this means that there is a wifi connection. Now the esp is starting the zigbee coordinator which is accompanied by short flashes of the led. Now connect your pc/laptop/smartphone back to your wifi. You can browse to the address of the ESP32-ECU.<br>

## settings
For the timekeeping it is important to provide your geographical position (google) and fill this up in the page 'time config'. The offset to GMT is also needed, in Central Europe this is +60. When DST applies in your country, check that. Now click save. In the menu item 'settings' you should provide some data too, it is a.o. important that the electrical capacity of the load is entered correctly.
##data requests
In the ui settings you should provide the address of the dongle in your P1 meter.
## dimmer settings
We have to define what load we are feeding. We can choose 1 heating element or 2. The element power is the power of each element. When you have f.i. 2 elements of 1000W you fill up 1000. 
We can put the dimmer permanently off, normal dimming or permanently on. The nightly heating works independently of this setting.  
## testing the polling
If you filled up the api to your dongle and set autopolling, the power balance value (the difference betweeen delivery and consumption) should appear on the frontpage and on the oled if you have that. If not you can debug by
- set autopoll off<br>
- in your browser type http://ip_of_esp/api/v1/poll?debug<br>
Likely the address of the dongle is wrong.
## testing the hardware
It is wise to test the working of the controller before you mount the device to your HWC. You can use an incandescent bulb, electric kettle or another resistive load for this purpose. No motor, transformer or other inductive loads!!
Set the capacity and 1 heater. Now connect the bulb to channel 1 and see what's happening. When you set the "always on" option, the bulb should light-up.    