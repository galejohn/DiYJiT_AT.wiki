Notes

https://learn.adafruit.com/adafruit-crickit-creative-robotic-interactive-construction-kit/overview

**  "If using with solenoids or relays, set the duty cycle to 0% or 100% only." is not completely accurate. Duty cycle can be reduced to a lower "hold" percentage while the solenoid is pulled in, to keep the solenoids and drivers cooler.

https://learn.adafruit.com/circuitpython-with-jupyter-notebooks

for CPX on Crickit, install the special 'seesaw' version of the CPX firmware

https://learn.adafruit.com/adafruit-crickit-creative-robotic-interactive-construction-kit/circuitpython-code

https://learn.adafruit.com/make-it-move-with-crickit

For controlling solenoids from a CPX on Crickit, we have 2 choices:

1) We could use the Servo outputs. Since we're not driving servos, we'll use the crickit.servo_{i}._pwm_out.duty_cycle to set the PWM to a custom value between 0 and 65535; or crickit.servo_{i}._pwm_out.fraction to a number between 0 and 1.0 (full power).

2) We could use the Drive outputs. The 'seesaw' library can handle 1000 Hz drive frequency, so this might be better than the typical 50 Hz servo drive frequency.

import time
from adafruit_crickit import crickit
 
print("4 Drive demo!")
 
drives = (crickit.drive_1, crickit.drive_2, crickit.drive_3, crickit.drive_4)
 
for drive in drives:
    drive.frequency = 1000
 
while True:
    for drive in drives:
        print("Drive #", drives.index(drive)+1)
        drive.fraction = 1.0  # all the way on
        time.sleep(0.25)
        drive.fraction = 0.0  # all the way off
        time.sleep(0.25)
        # and repeat!






