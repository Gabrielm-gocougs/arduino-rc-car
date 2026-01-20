# Arduino-Controlled RC Car

This project converts a standard RC car into an Arduino-controlled platform. An Arduino drives the motors and steering through a motor driver and buck converter.

## Features

- Arduino-based control of throttle and steering
- PWM control of motor speed
- Motor driver between Arduino and DC motors
- Buck converter to step battery voltage down for logic

## Hardware

- RC car chassis (original toy)
- Arduino [Uno/Nano/etc.]
- DC motor driver: [H-bridge module / driver name]
- Buck converter: [adjustable module used]
- Battery: [voltage / type]
- Misc: wires, connectors, solder

## Firmware

The firmware is written in Arduino C/C++ and:

- Sets PWM outputs for throttle
- Controls steering via [servo / DC motor + driver]
- Can be extended for sensors or more advanced control

## How to Run

1. Wire the Arduino, motor driver, buck converter, and motors as in your build.
2. Open the sketch in the Arduino IDE.
3. Select the correct board and port.
4. Upload and test.

## Future Ideas

- Add sensors (e.g., encoder, distance sensor) for closed-loop control
- Log speed/position data for analysis in Python or MATLAB
- Design a custom PCB for the motor driver and power distribution
