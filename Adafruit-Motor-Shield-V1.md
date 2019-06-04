This motor shield V1 is really old. But it works,

It can run 2 bipolar steppers.

The 17HS4401 steppers are power hogs!

https://www.amazon.com/17HS4401-4-lead-Stepper-42BYGH-Plasma/dp/B01F6MZHMW

They are 1.7A/phase.

Measured coil resistance is 1.7Ω.

1.7A * 1.7Ω = 2.9V

And there is a 1.2V voltage drop across the H-bridge, so the supply voltage should be >4.1V

A 5V supply (like from ​a recycled desktop PC power supply) or a 6V battery should work.

In "Double" mode, both coils on the stepper are energized at once, so 3.4A per stepper, times 2 steppers, means we should have at least 6.8A available.

https://learn.adafruit.com/adafruit-motor-shield#

https://docs.google.com/document/d/1OdGS0QHKCdbrbAs_x62gmfSx_UdUPFPgZjwZnVDVHDg/preview

http://www.ladyada.net/library/procure/hobbyist.html

The L293D H-bridge ICs on the Adafruit Motor Shield V1 are only rated for 0.6A/phase, so we have to find a way to get more power from them without blowing them up. Here's a helpful tip from The Adafruit forum: "But be forewarned - if you are experimenting with surplus motors, you are bound to blow a chip and wish you had used sockets."

More tips:

https://forums.adafruit.com/viewtopic.php?f=31&t=26873

For now, let's try piggybacking 2 L293D ICs, adding heatsinks, using a fan, and hoping they survive.

Because I didn't use sockets, and don't have a bagful of L293D ICs.



Code


Using the standard Arduino IDE Stepper library, this is kludgy code to run 2 steppers. 

#include <AFMotor.h>

// 17HS4401 stepper is 1.8 degree/step (200 step/revolution)

AF_Stepper motor2(200, 2);
AF_Stepper motor1(200, 1);

void setup() {
  Serial.begin(9600);           // set up Serial library at 9600 bps
  Serial.println("Stepper test!");

  motor1.setSpeed(5);  // 5 rpm 
  motor2.setSpeed(5);  // 5 rpm  

  motor1.step(100, FORWARD, SINGLE); 
  motor1.release();
  motor2.step(100, FORWARD, SINGLE); 
  motor2.release();
  
  delay(1000);
}

void loop() {
  Serial.println("SINGLE");
  motor1.step(100, FORWARD, SINGLE); 
  motor2.step(100, FORWARD, SINGLE); 
  motor1.step(100, BACKWARD, SINGLE);
  motor2.step(100, BACKWARD, SINGLE); 
  
  Serial.println("DOUBLE");
  motor1.step(100, FORWARD, DOUBLE); 
  motor2.step(100, FORWARD, DOUBLE); 
  motor1.step(100, BACKWARD, DOUBLE);
  motor2.step(100, BACKWARD, DOUBLE);
  
  Serial.println("INTERLEAVE");
  motor1.step(100, FORWARD, INTERLEAVE); 
  motor2.step(100, FORWARD, INTERLEAVE); 
  motor1.step(100, BACKWARD, INTERLEAVE);
  motor2.step(100, BACKWARD, INTERLEAVE); 
  
  Serial.println("MICROSTEP");
  motor1.step(100, FORWARD, MICROSTEP); 
  motor2.step(100, FORWARD, MICROSTEP); 
  motor1.step(100, BACKWARD, MICROSTEP);
  motor2.step(100, BACKWARD, MICROSTEP);
   
}

Fortunately, the original Arduino AccelStepper library, that supports acceleration control and simultaneous steppers, still exists on the internet and in the Arduino 1.8.8 IDE.

http://www.airspayce.com/mikem/arduino/AccelStepper/index.html

Here is example code for 2 steppers on the AdafruitMotor Shield V1:

// 2 Steppers Simultaneously with Acceleration Control

// based on AFMotor_MultiStepper.pde example
// -*- mode: C++ -*-
//
// Control both Stepper motors at the same time with different speeds
// and accelerations. 
// Requires the AFMotor library (https://github.com/adafruit/Adafruit-Motor-Shield-library)
// Caution, does not work with Adafruit Motor Shield V2
// See https://github.com/adafruit/Adafruit_Motor_Shield_V2_Library 
// for examples that work with Adafruit Motor Shield V2.

#include <AccelStepper.h>
#include <AFMotor.h>

// 200 step/revolution stepper motors on ports 1 and 2
AF_Stepper motor1(200, 1);
AF_Stepper motor2(200, 2);

// you can set these to SINGLE or DOUBLE or INTERLEAVE or MICROSTEP wrappers
void forwardstep1() {  
  motor1.onestep(FORWARD, SINGLE);
}
void backwardstep1() {  
  motor1.onestep(BACKWARD, SINGLE);
}

void forwardstep2() {  
  motor2.onestep(FORWARD, SINGLE);
}
void backwardstep2() {  
  motor2.onestep(BACKWARD, SINGLE);
}

// Adafruit Motor Shield V1 has two motor ports, now we'll wrap them in an AccelStepper object
AccelStepper stepper1(forwardstep1, backwardstep1);
AccelStepper stepper2(forwardstep2, backwardstep2);

void setup()
{  
    
    Serial.begin(9600);
  
    stepper1.setMaxSpeed(50.0);
    stepper1.setAcceleration(10.0);
    stepper1.moveTo(50);
    
    stepper2.setMaxSpeed(200.0);
    stepper2.setAcceleration(25.0);
    stepper2.moveTo(400);
    
}

void loop()
{
    // flip direction when a stepper reaches the +/- moveTo positions
    
    if (stepper1.distanceToGo() == 0)
        stepper1.moveTo(-stepper1.currentPosition());
      
    if (stepper2.distanceToGo() == 0)
      stepper2.moveTo(-stepper2.currentPosition());
    
    stepper1.run();
    stepper2.run();
}