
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

### Part 1

a.	What is the resolution of this sensing system?

The system outputs distance in centimeter units to the second decimal point. Thus the resolution is to the 0.01cm or 0.1mm value.

b.	Try to move your obstacle by a millimeter and determine qualitatively how precise it is.

While the returned values are down to the 0.01cm value, the minimum measurable distance is ~0.1cm. This depends on how far away the object of focus is. We were unable to measure under 2.5cm and the precision scales with distance.

# Discussion: 

## Discussion Question:

What is the minimum speed number for the motors to move forward?

From our tests, we were able to move both motors until speed < 50. Then, we were only able to move one of the two motors. We continued to be able to use this motor until speed < 25.

# Conclusion: 
