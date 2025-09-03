The principle of the solar diverter is an AC Power Controller (sort of dimmer) that can regulate the energy flow into a HWC. It can be used in such way that all excess power produced by our solar installation flows into the HWC.

Why? Because most of the time, solar energy is not used at the time when it is generated. The result is that it is deliverd to the grid. But what if the grid doesn't want it and charges you for this delivery? Than we need prevent the delivery and store this energy for use when it is needed. We can use a solar battery but in this case, we convert the energy into heath and store it in a HWC. This system is in fact a cheap but very smart thermal solar battery. 

So how does this work. The software can request data from a smart meter (p1 meter), nowadays every household has one installed. In this meter we can put a dongle (home wizzard or diy [look here](https://github.com/patience4711/ESP32-C3-READ-P1-METER)) that we can request for data via our wifi network. Let's assume the meter reports an excess of 200W. Now the program drives the AC Power Controller just enough open that 200W flows into the HWC. The result is that nothing is delivered to the grid.

This only works well if we have a hwc that is large enough to store all theoretical excess energy. And that it is small enough for your household to consume the hotwater.
Some calculations:
Lets assume the cold water temperature in our house is 15 degrees C.<br>  
If we have a hwc of 80 liters and warm it to 60 degrees celcius this costs 4.2kW.  120 ltr = 6.3kW
This means that when you overproduce 4 kw on a bright sunny day you can do this with a 80 liter hwc.   
