The weather station is build on top of the [mysensors.org](http://mysensors.org) framework (Arduino - Wireless mesh network for IoT).

Inspired by these concepts:
- [radio connection](http://www.mysensors.org/build/connect_radio)
- [battery considerations](http://www.mysensors.org/build/battery)
- [solar charging](http://www.robotroom.com/Solar-Recharging-3.html)
- [ESP8266 as gateway](http://www.mysensors.org/build/esp8266_gatewayfritzing)

This is a first working version of the external uni, and the internal (in house gateway)
![](https://raw.githubusercontent.com/ellak-monades-aristeias/WeatherXM/master/D2-WeatherStation/DSC_0124b.jpg)

(detailed schematic will follow)

Parts/sensors used on EXT unit:
* Arduino Pro mini 3.3v 8Mhz
* Nordic nrf24l01 (wireless 2.4mhz)

* BMP180 - Temperature/Presure
* Si7021 - Temperature/Humidity
* MPU-6050 - 6DOF inertial sensor (wind)
* TTP223B - Touch/capacitive sensor (rain)

power managment:
* 1n5817 - zener diodes (x3)
* NiMh AA bat (x3)
* Solar cell 5v 0.5w
* 1MOhm resistance (x6) for voltage dividers

In-house gateway, INT unit:
* NodeMCU v1.0 (ESP8266 ESP12E)
* OLED 0.96"
* Dallas DS18S20 
* 4k7 resistor
* Nordic nrf24l01 (wireless 2.4mhz)

**Total cost for electronics ~20€ if purchased online from china** (without batteries & enclosure)

Working Arduino code here:
https://github.com/ellak-monades-aristeias/WeatherXM/tree/master/D2-WeatherStation

Ongoing discussing in mysensors.org forum regarding code improvements:
http://forum.mysensors.org/topic/1973/esp8266-as-wifi-gateway-controller-node