This is a cheap (2$) Arduino Pro mini clone at 8mhz - 3.3v.

![](https://raw.githubusercontent.com/ellak-monades-aristeias/WeatherXM/master/D1-Evaluation/ArduinoPROmini3v3.JPG)
Atmega328p has an amazing voltage range, making it ideal for battery sensors. 
![](http://i.stack.imgur.com/qUoYK.png%5d)

At 8mhz & 3.3v combined with a nordic nrf24l01, power consumtion will be less than 1/10 of the ESP8266 standalone senario. However, I want the weather data on a cloud service, not another arduino with an LCD, therefore to use non-wifi wireless for weather station sensor data submission will probably lead to a complex system. 

[mysensors.org](http://mysensors.org) to the rescue!
Recently, ESP8266 was ported as a gateway to mysensors, so I made an attempt to see if I could use a mysensors node, sending to the cloud via an ESP8266, and yes, it works!

This is the original post I did on their forum:
http://forum.mysensors.org/topic/1973/esp8266-as-wifi-gateway-controller-node

So I decided to build further on this architecture for the weather station.
