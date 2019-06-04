​https://www.amazon.com/Longruner-Printer-Controller-StepStick-Robotics/dp/B072B9PQDM

includes 5 A4988-based stepper motor drivers on breakout boards that are either Pololu or clones of Pololu

https://www.pololu.com/product/1182

https://www.allegromicro.com/en/Products/Motor-Driver-And-Interface-ICs/Bipolar-Stepper-Motor-Drivers/A4988.aspx



https://www.reprap.org/mediawiki/images/0/06/RAMPS_dossier.pdf

https://www.instructables.com/id/Wiring-3D-Printer-RAMPS-14/

17HS4401 Bipolar Stepping Motor

 



*** TODO: write a minimal 1-channel stepper test sketch

​



https://www.instructables.com/id/Configuring-Endstops-on-Ramps-14-with-Marlin-firmw/​


Marlin firmware 1.1x build for arduino mega 2560 errors:

Arduino: 1.8.8 (Windows Store 1.8.19.0) (Windows 10), Board: "Arduino/Genuino Mega or Mega 2560, ATmega2560 (Mega 2560)"

Build options changed, rebuilding all
C:\Users\TRUMAN~1\AppData\Local\Temp\ccUY8mAc.ltrans0.ltrans.o: In function `main':

C:\Program Files\WindowsApps\ArduinoLLC.ArduinoIDE_1.8.19.0_x86__mdqgnx93n4wtt\hardware\arduino\avr\cores\arduino/main.cpp:43: undefined reference to `setup'

C:\Program Files\WindowsApps\ArduinoLLC.ArduinoIDE_1.8.19.0_x86__mdqgnx93n4wtt\hardware\arduino\avr\cores\arduino/main.cpp:46: undefined reference to `loop'

collect2.exe: error: ld returned 1 exit status

exit status 1
Error compiling for board Arduino/Genuino Mega or Mega 2560.

This report would have more information with
"Show verbose output during compilation"
option enabled in File -> Preferences.

 

JG update:

I went here: 

http://marlinfw.org/

downloaded 1.1.x.zip

unzipped it to a folder named Marlin-1.1.x on my desktop

opened the Marlin-1.1.x\Marlin folder

started Marlin.ino in Arduino 1.8.8

and it verified OK​

​​For testing, I'm using the tutorial here:

https://www.instructables.com/id/Configuring-Endstops-on-Ramps-14-with-Marlin-firmw/​

​​​I followed the link to download the Windows executable 




