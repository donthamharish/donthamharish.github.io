# Multi-Function Arduino Robot

## Project Overview
This project is a multifunctional robotic vehicle developed using Arduino UNO. It supports three operating modes: obstacle avoidance, Bluetooth control, and voice control.

The robot can move autonomously by detecting obstacles or be controlled remotely using a smartphone.

## Project Features

### 1. Obstacle Avoidance
- Uses an ultrasonic sensor to detect nearby objects.
- A servo motor rotates the sensor to scan different directions.
- Automatically changes direction to avoid obstacles.

### 2. Bluetooth Control
- Uses a Bluetooth module to communicate with a smartphone.
- Receives movement commands wirelessly.
- Supports forward, backward, left, right and stop operations.

### 3. Voice Control
- Receives voice commands through a smartphone application.
- Converts commands into movement instructions.
- Controls the robot wirelessly.

## Hardware Components
- Arduino UNO
- L293D Motor Driver Shield
- HC-05 Bluetooth Module
- Ultrasonic Sensor (HC-SR04)
- Servo Motor (SG90)
- Four DC Gear Motors
- Four Robot Wheels
- Li-ion Batteries and Battery Holder
- Jumper Wires
- Robot Chassis

## Software and Technologies
- Arduino IDE
- Embedded C/C++
- Arduino Servo Library
- AFMotor Library
- Bluetooth Communication
- Ultrasonic Distance Measurement

## Working Principle
The Arduino UNO acts as the main controller of the robot.

The ultrasonic sensor measures the distance between the robot and nearby obstacles. The servo motor helps scan the surroundings.

The motor driver shield controls the four DC motors according to commands received from the Arduino.

In Bluetooth and voice control modes, the robot receives commands from a smartphone through the Bluetooth module.

## Project Files
- Arduino source code
- Circuit diagram
- Hardware photographs
- Testing results

## Applications
- Robotics and automation
- Educational robotics
- Wireless robotic vehicle control
- Autonomous navigation

## My Contribution
Add your actual work here: hardware assembly, circuit connections, Arduino programming, testing and troubleshooting.
