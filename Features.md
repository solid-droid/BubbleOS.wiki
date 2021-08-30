> ** - Not developed yet
## Time
* Sets system Time as current time
* Digital and Analog clocks
* _watch time update via webserver**_
* _calendar**_
* _watch face update via webserver**_

## Brightness
* update screen brightness by swiping top part of the screen ( works from any app)

## Power saving
* Inactivity monitor
*  tunable min inactive time before screen off
*  tunable min inactive time before deepsleep
* _deep sleep ON/OFF ** _

## Bluetooth
* only used for resetting WiFi SSID and password
* need to use the BLE Scanner android app

## WiFi
* creates WebServer on 192.168.1.11 (default)
* Webserver ON/OFF screen
* WiFi auto connect on wake up ON/OFF screen
* _Webserver is used to set Time and Date**_
* _Webserver is used to monitor sensor readings**_
* _Webserver is used to update watch faces**_
* _Webserver is used for adding ESP-NOW mac IDs**_
* _Webserver is used for advanced IOT control**_

## Battery
* Battery charge indication
* Battery remaining time
* _Battery parameter status screen**_

## ESP-NOW
* _connects to given mac IDs**_
* _establishes IOT network with watch as the master**_
* _Webserver -><- ESP-NOW -><- IOT devices(ESP32 / ESP8266)**_

## GPS
* _GPS ON/OFF screen**_
* _GPS location status**_
* _GPS data to webserver**_

