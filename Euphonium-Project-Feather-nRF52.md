Adafruit Feather nRF52 

{The first version used the Feather 32u4 board with a PWM FeatherWing; this nRF52 board is better because it can do fast PWM}

https://learn.adafruit.com/bluefruit-nrf52-feather-learning-guide

*** Make sure you use a sync-and-charge micro USB cable! ***

(Some cheap micro USB cables are charge-only, which can cause much frustration.)

For the Euphonium project, Robin Amend wants to use an arcade joystick as the musician's user interface to control the system. It has 4 momentary mechanical switches.

System States


What states does the system need to have? To figure this out, let's put the input and output states into a table. 

The code is going to read the state (ON or OFF) of the four switches on a "joyswitch" (an arcade-style joystick that has 8 possible positions around a center all-OFF position). We're going to name the switches "North", "South", "East", and "West". Let's call the positions: N, NW, W, SW, S, SE, E, NE. 

Then, for outputs (valve solenoids), Robin has provided a "fingering" chart for the 3 valves.


Each of the valve combinations in the chart can be used to play more than one note, thanks to the amazing Physics of Brass instrument harmonics and skilled lip buzzing and lip placements ("embouchure"). 

https://www.northernbeachesbrass.com/fingering/

Harmonic+Series+-+Euphonium+inverted.pdf

We could use a bunch of if...then or switch...case statements to control the output states, but I don't like them. For future-proofing and re-use in other projects (might use capacitive touch or other types of switches where all 16 combinations of 4 switches are possible), I'd rather do it as a 2D action array. The array will have 16 rows, and 3 columns (for the 3 solenoids). The index into the array will be a number that we calculate from the 4 switch inputs (each switch can be 1 for ON or 0 for OFF):

index = (North*8)+(East*4)+(West*2)+(South)





NOTES
​joystick	​North
East
​West
​South
index​	​Solenoid 
1
​Solenoid 
2
​Solenoid 
3
Bb, F, Bb, D#, F, Ab, Bb
​center	​0	​0	​0	​0	​0	​0	​0	​0
Ab, Eb, Ab, C, Eb, F#, Ab
​N	​1	​0	​0	​0	​8	​1	0	0
​A#, E#, A#, Db, E#,G, A#
​NE	​1	​1	​0	​0	​12	​0	​1	​0
not used
​E	​0	​1	​0	​0	​4	x0	x0	​x0
F#, Db, F#, Bb, Db, E#, F#
​SE	​0	1	​0	​1	​5	0
​1	​1
​F, C, F, A#, C, Gb, F
​S	​0	​0	0
1
​1	​1	​0	​1
​E, B#, E, Ab, B, D, E
​SW	​0	​0	​1	​1	​3	​1	1	1
not used
​W	​0	​0	1
​0	​2	x0	​x0	​x0
​G, D#, G, B#, D#, F, G
​NW	​1	​0	​1	​0	​10	​1	1	​0
​NA
​	0​	​1	​1	​0	6​	​0	0	0
​NA
​	​0	​1	​1	​1	7​	0	0	​0
​NA
​	​1	​0	​0	​1	​9	​0	0	0
​NA	​	1​	​0	​1	1​	11​	​0	​0	​0
NA
​	​1	​1	0​	​1	​13	​0	​0	​0
​NA	​	​1	​1	​1	​0	​14	​0	​0	​0
​NA	​	​1	​1	​1	​1	​15	​0	​0	​0


So, after we get our indexes in order, the State Table array looks like this (unused input states default to all solenoids OFF):

boolean statetable[INPUTSTATES][VALVES] = {
    { 0, 0, 0 },
    { 1, 0, 1 },
    { 0, 0, 0 },
    { 1, 1, 1 },
    { 0, 0, 0 },
    { 0, 1, 1 },
    { 0, 0, 0 },
    { 0, 0, 0 },
    { 1, 0, 0 },
    { 0, 0, 0 },
    { 1, 1, 0 },
    { 0, 0, 0 },
    { 0, 1, 0 },
    { 0, 0, 0 },
    { 0, 0, 0 },
    { 0, 0, 0 }
   };



PWM frequency
https://github.com/adafruit/Adafruit_nRF52_Arduino

The Feather nRF52 can do fast hardware PWM on any of its GPIO pins. It has 2 timers: HwPWM0 and HwPWM1. Each timer can run up to 4 PWM outputs. 

https://github.com/adafruit/Adafruit_nRF52_Arduino/blob/master/libraries/Bluefruit52Lib/examples/Hardware/hwpwm/hwpwm.ino

We set the PWM frequency to 15.625 kHz by using:


HwPWM0.setResolution(10)

HwPWM0.setClockDiv(PWM_PRESCALER_PRESCALER_DIV_1); // freq = 16Mhz

This is high enough that the solenoids don't buzz.

I talked with Robin today! The euphonium is shipped and the student is using it. His mom is going to shoot a video and send it to us. Robin is going to get a euphonium or a trumpet to adapt - we want to try side-mounting the actuators with a lever to press the valve.



