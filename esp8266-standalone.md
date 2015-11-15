ESP8266 as Arduino has great potential. I have evaluated multiple versions (ESP01, ESP03, ESP12, NodeMCUv0.9, NodeMCUv1.0) all with their own pros/cons. 

![](https://raw.githubusercontent.com/ellak-monades-aristeias/WeatherXM/master/D1-Evaluation/DSC_0149.JPG)

To enable deep sleep on ESP01 you need to solder a wire to a corner pin on the SMD chip. It's kind of tricky :-/

I decided to work on the ESP03 which does not even have any LEDs to measure (pure) power consumption.

![](https://raw.githubusercontent.com/ellak-monades-aristeias/WeatherXM/master/D1-Evaluation/DSC_0163.JPG)
Had to make it prototype friendly first. 
GPIO-0 ground for flash, pull-up for normal. (Using CH_PD to reset)
Arduino settings: generic, DIO, 40,serial.80,2M,115200
Then again I had to soldered reset pins to enable deep-sleep reset and these are the results I got:
* #1 @ 2.4V deep sleep 0.017mA, operation ~110mA 
* #2 @ 3.3V (with stepdown reg from bat) deep sleep 0.8mA, operation ~110mA 
* #3 @ 4V (battaries) deep sleep 1.3mA, operation ~110mA 

![](https://raw.githubusercontent.com/ellak-monades-aristeias/WeatherXM/master/D1-Evaluation/DSC_0020.JPG)

Left it for a month, working with 3xAA NiMh batteries and a 4V 0.5w Solar + diode, getting temperature from a DS18B20 submitting to thingspeak every 10min. There was a graduate voltage drop, so this approach is not suitable for the weather station, unless the solar increases in size. Also, ESP8266 was stressed as it was working above 3.3v when batteries where charged and sun was strong.

Here is the code:
https://github.com/ellak-monades-aristeias/WeatherXM/blob/master/D1-Evaluation/ESP8266_Thingspeak/ESP8266_Thingspeak.ino