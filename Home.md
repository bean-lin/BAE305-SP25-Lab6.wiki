
# Lab Report 6: Sensing and Mobility

* Benjamin Lin
* Avis Chen

  03/12/2025

# Lab Summary

In this lab we familiarized ourselves with the wiring, coding, and operating conditions of sonic sensors and motors. Using Arduino IDE we constructed a program that drove two motors in a user-prompted direction (forwards, backwards, turning left, or turning right) and speed for a specified distance, halting if an object was detected within 10cm. While experimenting with the operating conditions of this program, we discovered that the sonic sensor failed to operate within 3cm of an object, the servo motors were inconsistent at a PWM duty cycle below 50 (out of 255, ~20%), and each motor became completely inoperable at different speeds between 25 and 50 (10-20% duty cycle). 

# Methods/Tests: 

_Objective: Familiarize yourself with the Arduino IDE and Red Board (Arduino UNO)._

This lab will require the following equipment:

*	A Computer running Arduino IDE
*	SparkFun Inventor’s kit
*	RedBoard
*	Ultrasonic sensor
*	Two servo motors
*	Motor Driver

## Part 1: 


### Step 1) 

Connect the ultrasonic sensor HC-SR04 as shown in Figure 1.

![](https://github.com/bean-lin/BAE305-SP25-Lab6/blob/main/SIK_Circuit_3B_Distance_Sensor_bb_Fritzing_Cropped.jpg)

_Figure 1. Wiring diagram for basic sonic sensor operation. Retrieved from [https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v41/circuit-3b-distance-sensor](https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v41/circuit-3b-distance-sensor)._

### Step 2)
 
Connect the RedBoard to the computer and start the Arduino IDE on the computer. 

### Step 3) 

Write code in Arduino IDE to operate the sonic sensor. The loop should project a sound out from the speaker, wait, and record the time it takes for the echo to be received by the sonic sensor. Use this time and the speed of sound (c = 343 m/s) to assess the distance between the sensor and the nearest object. Arduino has provided some [example code](https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1) on their website that may be helpful to reference, additionally embedded below for convenience. If the trig and echo pins are wired to pins 9 and 10 nothing will need to be altered and the code can be copied in its entirety.

``` c++
/*
 * HC-SR04 example sketch
 *
 * https://create.arduino.cc/projecthub/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-036380
 *
 * by Isaac100
 */

const int trigPin = 9;
const int echoPin = 10;

float duration, distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);
}

```
### Step 4) 

Use a ruler to test your algorithm. Take note of the resolution of the sensor (how many significant figures does it report and in what units) as well as how precise the sensor is at various distances (what is the smallest measurable change in distance). Does moving the object by 1 millimeter always output a change of 1 mm in the Arduino terminal?

## Part 2: 

### Step 1) 

Move the ultrasonic sensor connections on the RedBoard to pins 7 and 6. Connect the RedBoard, the Motor Driver, and the Motors as shown in Figure 2. The ultrasonic sensor will replace the switch that is shown in the diagram. 

![](https://github.com/bean-lin/BAE305-SP25-Lab6/blob/main/SIK_Circuit_5B_Remote-Controlled_Robot_bb_Fritzing.jpg)

_Figure 1. Wiring diagram for basic motor control and operation. Retrieved from [https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v41/circuit-5b-remote-controlled-robot](https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v41/circuit-5b-remote-controlled-robot)._

### Step 2)
 
Write a program to control the movement of both motors. You can use the code shown in https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot for guidance.

### Step 3)
 
Insert commands via serial port to move both motors at 3 different speeds (slow, medium, fast). Document all code.
Test progressively slower speeds until the motors fail to spin. Is this speed the same for both motors?

### Step 4) 

Test the program by making the motors move as if the robot were turning right, turning left, and going backward at any speed.

### Step 5) 

Include the code from the distance sensor to make the motors stop when the distance measured is less than 10cm. Demonstrate your code to the instructor.

# Results: 

## Section 1: 

### Part 1

a.	What is the resolution of this sensing system?

The program outputs a distance in centimeters with two decimals. Thus the resolution goes to values of 0.01cm or 0.1mm.

b.	Try to move your obstacle by a millimeter and determine qualitatively how precise it is.

While the returned values are displayed down to the 0.01cm value, the smallest minimum measurable distance was approximately 0.1cm, measured when the object was close (between 3 and 5 cm). Measurements within 3cm were unstable (bringing the object closer reported an increase in distance up to inf) and precision reduced as the object was moved further away. Beyond 10cm the precision of the sensor was reduced such that the measured value only changed in steps of ~0.7cm. 

# Discussion: 

## Discussion Question:

What is the minimum speed number for the motors to move forward?

From our tests, we were able to move both motors consistently until the speed (aka PWM duty cycle) was reduced below 50. From then on, we were only able to move one of the two motors. At a duty cycle of 25, neither motor was able to start or move. 

Later in the lab, after this testing, the right motor failed to start when turning left on the slowest setting even though it had done so properly earlier. This behavior resolved after tapping the offending motor on the lab bench, demonstrating the power of percussive maintenance and (arguably more importantly) the inherent unpredictability of our components. When moving forwards to our final project, it will be good practice to slightly oversize our components to tolerate slight variations in each part's performance.

# Conclusion: 
