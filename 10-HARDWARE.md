## b.o.m.
- ESP32-c3 with oled display)
- 5v dc wall plug power supply
- a zero cross detector (optional)
- a thyristor or ssr

## thryristor
If we have a relative small load like a hwc with 2 1000W heating elements,  the current per channel is less than 6A.  We can by a dual channel thyristor module with 2 BTA16 thyristors that will do the job. In this case no zero cross detector is needed, This is already on the board. 

## heavy duty
When we have a HWC with one element of 2000W or even more, we have to deal with currents of about 9A or more, so now we need something more powerfull. We have the following options then:
- build a board with a zero detector and BTA32 or other heavy duty thyristor.
- build a small board with a zero detector and use a Solid State Relay (ssr) that can handle 16A or more. 

The last option looks the most attractive, the zcd can be soldered in 10 minutes and the SSR is not expensive.

## Zero cross detector 
This is essentially not much more than an opto-coupler (H11AA1) and 2 resistors. 
![zc_board](https://github.com/user-attachments/assets/a6869699-ab81-42f7-b25b-aa4976ac0e3a)

## Solid State Relay
There are several types on the market that will do the job. Really high currents are possible. The types that already have a heatsink look the most attractive, cheaper than the thyristor module. They are realy simmple to use, see the schematic below<br>

![diverter_2](https://github.com/user-attachments/assets/1caaddc6-ea4e-4476-9cce-9e5184fcac0c)

## bottom line
The most simple solution is a dual thyristor board, suitable if you have a hwc with 2 heating elements. When higher currents are needed, the SSR with heatsink is the simplest option.