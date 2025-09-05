The principle of the solar diverter is an AC Power Controller (sort of dimmer) that can stepless regulate the energy flow into a Hot Water Cylinder  (HWC). It can be used in such way that all excess power produced by our solar installation flows into the HWC.

Why? Because most of the time, solar energy is not used at the same time that it is generated. The result is that it is delivered to the grid. But what if the grid doesn't want it and charges you for this delivery? We can throttle our inverters but then the energy is lost. A better way to prevent the delivery is to store this energy for use when it is needed. We can buy a solar battery but a much cheaper alternative is to convert the energy into heath and store it in a HWC. This system is in fact a cheap but very smart thermal solar battery. 

Cost per kW batterycapacity compared with a home battery: Home  battery 280 Euro, the HWC : 95, (3 times cheaper, see below).

So how does this work. The software can request data from a smart meter (p1 meter), nowadays every household has one installed. In this meter we can put a dongle (home wizzard or diy [look here](https://github.com/patience4711/ESP32-C3-READ-P1-METER)) that we can request for data via our wifi network. Let's assume the meter reports an excess of 200W. Now the program drives the AC Power Controller just enough open that 200W flows into the HWC. The result is that nothing is delivered to the grid.

This only works well if we have a hwc that is large enough to store all theoretical excess energy. And that it is small enough for your household to consume the hotwater. It seems that the hotwaterusage per person is about 30ltr (0,2 m3 gas) so for a household of 2 persons an 80 ltr hwc is big enough. When we save 0.4 m3 gas = 0.5 Euro. Assuming that we can fully load our hwc at half of the year our saving = 180 * 0.5 = 90 Euro so within 3 years we get our investment back.

Some calculations with a volume of 80 l, start 15 ∘𝐶 end 60 ∘𝐶:
𝑉 = 80l = 80kg
𝑇 initial = 15 ∘𝐶
𝑇 final = 60 ∘𝐶
𝑐 = 4.186 kJ/kg°C
The energy in kW = V * C * delta T /3600 = 80 * 4.186 * 45 = 15069.6J / 3600 = 4.18kW 

If we have a hwc of 80 liters and warm it to 60 degrees celcius this costs 4.2kW.  120 ltr = 6.3kW
This means that when you overproduce 4 kw on a bright sunny day you can do this with a 80 liter hwc. (kW/batterycapacity: 95 Euro)
The HWC has the option to raise the temperature to 70 degrees, so the price per kW/batterycapacity then is 80 Euro 

The cheapest 5kw battery on the market = 1300 Euro, this is 253 Euro per kW battery capacity. 
   
