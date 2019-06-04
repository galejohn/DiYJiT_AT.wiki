Starting with NodeMCUv1.0, it uses the CP2102 serial chip, so it needs this driver for the port to be recognized by the Windows 10 computer:

Download and install the Silabs CP2104 USB to UART Bridge Virtual Com Port driver.​
https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers​



More information:

https://learn.adafruit.com/adafruit-io-basics-esp82​66-arduino/using-arduino-ide

http://www.nodemcu.com

https://github.com/nodemcu/nodemcu-firmware

https://www.instructables.com/id/Quick-Start-to-Nodemcu-ESP8266-on-Arduino-IDE/​

​
How to use with Arduino IDE:
1) Set up your Arduino IDE: Go to File->Preferences and copy/paste this URL to get the ESP board manager extensions: 
http://arduino.esp8266.com/stable/package_esp8266com_index.json ​
​You can add this URL to any other board manager extensions (like the Adafruit ones) that you might have.

2) Go to Tools > Board > Board Manager > find "esp8266" and install the "ESP8266 Community". 

3) Set up your board as:
Tools -> Board -> NodeMCU 1.0 (ESP-12E Module)
Tools -> Flash Size -> 4M (3M SPIFFS)
Tools -> CPU Frequency -> 80 Mhz
Tools -> Upload Speed -> 921600 (or maybe less... depending on how good your cable is)
Tools--> Port--> (whatever it is; if it's greyed out, you may need a real micro-USB sync cable, or you may need to install the CP210x port driver)

4) In Arduino IDE, go to FILE> EXAMPLES> ESP8266> BLINK. Load, compile and upload. Usually you can get the "pin #" of the onboard LED by using the constant "LED_BUILTIN". The boards that we get from Amazon have the​ onboard LED on "pin" 16.


The ESP8266 can be set up as a web server, and it can present a web page to allow a web browser to control the board. However, the iOS Safari, Chrome, and Firefox browser apps will not connect to the ESP8266 web server, even though the Windows 10 browsers, including Edge, do.


So we need a different approach, such as an IoT hub.

Blynk

www.geekstips.com/arduino-blynk-esp8266-iot-for-non-programmers/​
https://techtutorialsx.com/2017/04/02/esp8266-nodemcu-pin-mappings/​

The blue onboard LED is LED_BUILTIN which is 16

works!!



Adafruit IO

https://learn.adafruit.com/adafruit-io-basics-esp8266-arduino​

Install the Adafruit IO, Adafruit MQTT, and ArduinoHttpClient libraries.

https://learn.adafruit.com/adafruit-io-basics-esp8266-arduino/arduino-io-library​



https://learn.adafruit.com/adafruit-io-basics-digital-output​

​works!!









