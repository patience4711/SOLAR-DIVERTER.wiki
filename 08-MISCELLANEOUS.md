## SECURITY
Since this software is public, it might be easy to hack. This is why we have the option to configure a security value. This means that the access to configuration pages is prevented from outside our home network. Therefor the IP of the client is compared with that of the router. When there is a match (e.g. both have "192.168." (8 characters), the client is from inside.

The securitylevel variable ( configurable via the wifi config portal) is used to configure the length of the first part that should match.
example 1: With a router IP starting with "172.30.1" and a client with "172.30.0.25" we can set the security level 7. Only "172.30." (the first 7 characters) match.
Example 2: With a router IP starting with "192.168.0" and a client with "192.168.0.234 you can set the security level to 9.

This way you can figure out what number you should use, the higher the better. Now we can put it open to the world with more peace of mind. But use a strong password if you do.
Please note the default value is 6.

## SOFTWARE UPDATE:
The software on the ESP32-SOLAR DIVERTER can be renewed 'over the air' (OTA). This works as follows: Be sure you downloaded the firmwarefile on a known location on your pc/laptop. Click <span class='kleur'>'menu'</span> and <span class='kleur'>'fw update'</span>. At this page you can point to the softwareupdate.bin file and click 'update'.<br>
If the binary has been uploaded, you have to reboot the ESP. Go back to the menu page and click reboot.<br>After the reboot it sometimes happens that the blue led is on, showing that it couldn't connect to wifi. If you reboot by pressing the reset button on the board, this is solved.


## command and requests via http:
When you issue a link like ****http://ip_of_esp_solar diverter/get.Data, you get all data from the p1 meter in a json with the format: {"polled":"0","meterType":1,"timestamp":"notpolled","rm":0,"powerBalance":0,"power_l1":0,"power_l2":0,"power_l3":0,"cons_ch1":0,"cons_ch2":0,"load":0}<br>
The numeric values are float. 
Another link like ****http://ip_of_esp_ecu/api/v1/poll**** will poll the p1 meter. If you add '?debug' like ****http://ip_of_esp_ecu/api/v1/poll?debug**** all debug info is piped into a file, and you get a link to view it. 

**Pay attention:** Never use the debug option in production environment, this will most certainly cause crashes. When done with debugging it is always wise te reboot.