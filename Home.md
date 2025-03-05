
# Lab Report 6: Sensing and Mobility

* Benjamin Lin
* Avis Chen

  03/12/2025

# Lab Summary



# Methods/Tests: 

_Objective: Familiarize yourself with the Arduino IDE and Red Board (Arduino UNO)._

This lab will require the following equipment:

*	A Computer running Arduino IDE
*	SparkFun Inventor’s kit
*	RedBoard
*	Ultrasonic sensor
*	Two motors
*	Motor Driver

## Part 1: 


### Step 1) 

Connect the ultrasonic sensor HC-SR04 as shown in Figure 2.

### Step 2)
 
Connect the RedBoard to the computer and start the Arduino IDE on the computer. 

### Step 3) 

Program an algorithm to read the distance from the sensor and send the value over serial communications. You can use the instructions in https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1 for guidance.

### Step 4) 

Use the ruler provided to test your algorithm.
a.	What is the resolution of this sensing system?
b.	Try to move your obstacle by a millimeter and determine qualitatively how precise it is.



## Part 2: 

### Step 1) 

Move the ultrasonic sensor connections on the RedBoard to pins 7 and 6. Connect the RedBoard, the Motor Driver, and the Motors as shown in Figure 3 (you do not need to include the sliding switch circuit). 

### Step 2)
 
Write a program to control the movement of both motors. You can use the code shown in https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot for guidance.

### Step 3)
 
Insert commands via serial port to move both motors at 3 different speeds (slow, medium, fast). Document all code.
Questions: What is the minimum speed number for the motors to move forward?

### Step 4) 

Test the program by making the motors move as if the robot were turning right, turning left, and going backward at any speed.

### Step 5) 

Include the code from the distance sensor to make the motors stop when the distance measured is less than 10cm. Demonstrate your code to the instructor.

# Results: 

## Section 1: 

### Resistor Values
_Table 1. Real Values of the Resistors as Measured with DMM_
| Resistor Nominal Value (Ω) | Measured Value (Ω) | In tolerance? (+-5%) |
| :-----: | :-----: | :-----: |
| 330 | 325.2 | Y |
| 10,000 | 10,050 | Y |

### Part 1

In the initial setup of the lab, we used the blink code from Arduino IDE listed in the methods section. Then, we adjusted the code manually to make less delay between blinks. We continued to lower this code until our delay value was 10ms. The shortest delay code edited is copied below.

```c++
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(10);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(10);                       // wait for a second
```

### Part 2

Added potentiometer

### Part 3

For this section, the minimum analog value that we measured was 258, and the maximum 930

Using this, we constructed an if-else statement to only turn on the LED when the light was below a certain point. We set this value to be 500 so it would reliably trigger the LED on when photoresistor is obscured from the lights, but turn off when ambient light is sensed. For context, this sensitivity value would reliably activate the LED when casting a shadow using cupped hands 1 foot above the sensor.

### Part 4

For this final section, we adapted a PWM to supply the LED with power and read the duty cycle and period with an oscilloscope. At a middle light, our period cycle was 1.02ms and our duty cycle was 40% with an "ON" time of 0.404ms or 404us.

# Discussion: 

## Discussion Question:

What is the minimum speed number for the motors to move forward?

# Conclusion: 

•	Include a schematic and/or diagram as built of any electronic circuit or mechanical system produced in the laboratory exercise.

•	Include a description of procedures and challenges in the implementation.

•	Include properly presented records of the data collected. This could include pictures, graphs, or tables.

•	Include a discussion of results.

