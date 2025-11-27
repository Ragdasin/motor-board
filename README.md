Motors:

https://www.adafruit.com/product/169?srsltid=AfmBOorKeTAhw0PpxcOakyHwVnVPxI0g5rTIckWc11uscG4DQCIcz22O

https://www.adafruit.com/product/324

https://www.adafruit.com/product/1512

https://www.adafruit.com/product/412

https://www.adafruit.com/product/711
https://www.adafruit.com/product/3777

https://www.adafruit.com/product/154

https://www.adafruit.com/product/2305

 

 

 

 

Other things:

https://www.adafruit.com/product/6121

 

1x 5v powersupply connected to: servo 180, continuous servo, dc motor, geard dcmotor

1x 12v powersupply connected to: lock style solenoid, push pull solenoid, steppermotor

 

 

 

 

 

 

 

My guide translated with ai from Danish to English (but written without ai)

Servo 180°
Key feature:
Can be set to specific angles such as 30° or 80°. This lets it point at specific locations. It can also push, open, lock, or be used for robots. A very versatile and cheap motor. Search online to see what others have used it for.
 
The downside is that it only has a range of motion of 180°, and it cannot go beyond 180° without breaking.
 
5V
Can work without external power, but if more than one is connected, you need an external power supply.
3 wires: red to 5V power, black to GND, white to signal, e.g., “A1”.
(If you use an external power supply, it’s important that the motor’s black wire goes to BOTH external GND and board GND.)
 
Continuous Servo
Key feature:
Works somewhat like a 180° servo and makes just as much noise, but it cannot be set to angles, so it’s less precise. You control it with time + direction, e.g., “turn right for 2 seconds.” The advantage is that it can spin infinitely.
 
Not as versatile, but easy to use and can rotate 360 degrees.
 
5V
Can work without external power, but if more than one is connected, you need an external power supply.
3 wires: red to 5V, black to GND, white to signal (e.g., “A1”).
(If using external power, the motor’s black wire must go to BOTH external GND and board GND.)
 
Simple DC Motor
Key feature:
Very fast-spinning, very weak motor. Good for things like a fan. Quiet. Only 2 wires: one goes to GND and the other to signal. You can just turn it on/off, but if you want speed control you can use PWM (pulse width modulation).
 
5V
Use a MOSFET driver: adafru.it/5648
Insert the motor’s two wires into it.
The driver has 3 wires:
– White goes to board signal, e.g., A1
– Red goes to external power IN
– Black goes to BOTH external power GND and board GND
 
Geared DC Motor
Key feature:
Basically the same type of motor as the simple DC motor, but with a gearbox with a 1:48 ratio. The output rotation is 48 times slower but has 48 times more torque (power). Useful for things like a small RC car or driving a belt.
 
Use a MOSFET driver: adafru.it/5648
 
Insert the motor’s wires into it.
The driver has 3 wires:
– White to board signal (A1)
– Red to external power IN
– Black to BOTH external power GND and board GND
 
Large Solenoid
Key feature:
Push/pull solenoid. When powered, it pushes forward 2–3 cm with solid force. When power stops, it returns to its resting position. You need to be a bit creative to find uses for it. For example: mount a solenoid over each bar on a xylophone and write code that makes it play songs automatically. For more serious projects, we have a solenoid placed inside a water pipe that can open/close water flow, or a lock-style solenoid for doors and drawers so they stay locked until activated.
 
12V – be careful.
12V external power is enough to fry sensors and boards if wired incorrectly. Mistakes happen, but better to ask one time too many than one time too few. 😄
 
Use a MOSFET driver: adafru.it/5648
 
Insert the motor’s two wires into it.
The driver has 3 wires:
– White to board signal (A1)
– Red to external power IN
– Black to BOTH external GND and board GND
 
Vibration Motor
Key feature:
Perfect for adding haptic feedback to a project. Has over 100 different vibration patterns. Very easy to use.
 
Uses this driver: adafruit.com/product/2305
Just plug it into the board with a Stemma QT cable and write some code. Super easy.
 
Stepper Motor
Key feature:
The most precise, versatile, strong, and fast motor we have. But also the most expensive and hardest to use. It only makes sense if you actually need its abilities. Otherwise a 180° servo costs 100x less and is 20x easier to set up.
 
This is the kind of motor found in CNC machines like laser cutters and 3D printers, driving the X–Y–Z axes — that’s the level of precision we’re talking about! The stepper motors we have now are NEMA17 models we pulled out of our old 3D printers.
 
What you need:
– Stepper motor driver
– Solder 4 wires from the motor to the driver
– External 12V power supply
– Solder the power supply to the correct places on the driver board
– Connect the board to the driver, and also solder a wire between the board and the driver’s “EN” (enable) pin, since it’s important to control when the motor is on or off; otherwise it heats up like the sun’s core and cooks your project
– Use this wiring guide:
learn.adafruit.com/adafruit-tmc2209-stepper-motor-driver-breakout-board/circuitpython-and-python
 
Linear Actuator
Key feature:
There’s one in the secret drawer under the desk. It’s the only one we have, since they’re very old and fragile and haven’t been in demand for MANY years. But if you need one, tell us — we might buy new ones.
 
It’s very important not to just connect the motor’s power in/out wires, because the motor can’t stop itself. If you try to pull the arm in when it’s already in, it will break. That’s why it has a built-in potentiometer that can be connected to the board so you can detect whether the motor is extended or retracted.
 
We’ll write a more precise guide if we get more of them.
 