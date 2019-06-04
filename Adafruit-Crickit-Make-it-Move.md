Adafruit Crickit (Creative Robotics & Interactive Construction Kit) is a very useful board for quick and easy prototyping

https://learn.adafruit.com/make-it-move-with-crickit/overview
Crickit comes in four types depending on the microcontroller/board you want to use:

Adafruit Circuit Playground Express (CPX) board

Adafruit Feather board

BBC micro:bit board

Raspberry Pi (40 pin, all modern Pis)

Adafruit's "Make it Move with Crickit" tutorial uses the Circuit Playground Express (CPX) version, and has MakeCode and CircuitPython code examples.

MakeCode

First, get the CPX and Crickit set up for MakeCode:

*** If the CPX board that you have is currently set up for CircuitPython, you may have to double-click RESET to get it into Bootloader mode.

https://learn.adafruit.com/makecode

Then, add the Crickit extensions to get some more blocks to use with Crickit.

*** 2019.02.24 MakeCode and/or Crickit Stepper Library for MakeCode has a bug that results in a BBRBRBBBBB neopixel code



CircuitPython

Crickit has a super-special Crickit-optimized CircuitPython version.

The first step is: get a CPX set up to use the latest version:

https://learn.adafruit.com/adafruit-crickit-creative-robotic-interactive-construction-kit/circuitpython-code



*** 2019.02.18 the Crickit stepper library for CircuitPython has a bug that won't let it run steppers. ***

https://forums.adafruit.com/viewtopic.php?f=58&t=146213&p=723271&hilit=circuitpython+stepper#p723271









Salvaged Steppers

Jason's webpage about reverse-engineering the wiring for unknown steppers seems to have disappeared, but this link describes the process:

https://reprap.org/wiki/Stepper_wiring

https://www.orientalmotor.com/stepper-motors/technology/unipolar-bipolar-connections.html



